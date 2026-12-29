# VGA_pingpong_ball

## 技術文件

### 架構圖

```mermaid
flowchart LR
    CLK[clk 100 MHz] --> DIV[p_pixel_div]
    DIV -->|pixel_ce 25 MHz| H[p_h_count]
    DIV --> V[p_v_count]
    H --> V
    H -->|h_count| SYNC[VGA 同步與 frame_ce]
    V -->|v_count| SYNC
    BTN[四個玩家按鍵] --> META[p_btn_meta]
    META --> BTN_SYNC[p_btn_sync]
    BTN_SYNC --> PAD[p_p1_y / p_p2_y]
    SYNC -->|frame_ce| PAD
    PAD --> BALL[p_ball_next]
    BALL --> REG[球的位置與方向暫存器]
    REG --> BALL
    SYNC -->|frame_ce| REG
    BALL --> SCORE[p_score1 / p_score2]
    SYNC -->|frame_ce| SCORE
    PAD --> RGB[p_render]
    REG --> RGB
    SCORE --> RGB
    H --> RGB
    V --> RGB
    RGB -->|R / G / B 各 4 bits| VGA[VGA 螢幕]
    SYNC -->|HSYNC / VSYNC| VGA
```

### breakdown

以下為單一 entity vga_pingpong 內部 process 與功能方塊，並非獨立 entity。

```mermaid
flowchart TD
    A[vga_pingpong] --> B[時脈與 VGA 掃描]
    B --> B1[p_pixel_div]
    B --> B2[p_h_count]
    B --> B3[p_v_count]
    A --> C[按鍵同步]
    C --> C1[p_btn_meta]
    C --> C2[p_btn_sync]
    A --> D[球拍控制]
    D --> D1[p_p1_y]
    D --> D2[p_p2_y]
    A --> E[球與碰撞]
    E --> E1[p_ball_next]
    E --> E2[p_ball_x / p_ball_y]
    E --> E3[p_ball_dx / p_ball_dy]
    A --> F[分數]
    F --> F1[p_score1]
    F --> F2[p_score2]
    A --> G[p_render]
```

### FSM

原始 VHDL 沒有宣告 FSM state；以下以球的位置與方向更新、反彈及得分條件表示等效控制流程。

```mermaid
stateDiagram-v2
    [*] --> WAIT_FRAME: Reset 後置中
    WAIT_FRAME --> UPDATE: frame_ce = 1
    UPDATE --> BOUNCE: 撞到上下邊界或球拍且未出界
    UPDATE --> SCORE_P1: 右側出界
    UPDATE --> SCORE_P2: 左側出界
    UPDATE --> WAIT_FRAME: 正常移動
    BOUNCE --> WAIT_FRAME: 更新位置與方向
    SCORE_P1 --> WAIT_FRAME: 左方加分，球回中心
    SCORE_P2 --> WAIT_FRAME: 右方加分，球回中心
```

### AOV

```mermaid
flowchart TD
    A([一次影格更新開始]) --> B[讀取同步後按鍵]
    B --> C[計算球拍下一位置]
    B --> D[計算球下一位置]
    D --> E[判斷上下邊界]
    E --> F[判斷球拍碰撞]
    F --> G[判斷左右出界]
    G --> H[更新分數及球位置與方向]
    C --> I[影格狀態暫存]
    H --> I
    I --> J[依掃描座標輸出 RGB]
    J --> K([一次影格更新結束])
```

### tcpes

100 MHz 系統時脈每 4 cycles 產生一次 pixel_ce，等效像素更新速率為 25 MHz。

```text
clk cycle   0 1 2 3 4 5 6 7 8 9 10 11
pix_div     0 1 2 3 0 1 2 3 0 1  2  3
pixel_ce    0 0 0 1 0 0 0 1 0 0  0  1
h_count     N N N N N+1   N+1   N+2
```

VGA 掃描時序示意（依程式推導，非實測波形）：

```text
水平 h_count  0       640 656      752 800
              | Active |FP| HSYNC   |BP|
HSYNC         ----------+__________+----  (低有效)

垂直 v_count  0       480 490 492      525
              | Active |FP|VS|   BP    |
VSYNC         ----------+__+-----------  (低有效)
frame_ce                 ↑ (h_count=0, v_count=480)
```

| 時序 | Visible | Front porch | Sync pulse | Back porch | Total |
| --- | ---: | ---: | ---: | ---: | ---: |
| 水平（pixels） | 640 | 16 | 96 | 48 | 800 |
| 垂直（lines） | 480 | 10 | 2 | 33 | 525 |

一個影格約 16.8 ms（59.52 Hz），遊戲位置及分數在垂直消隱期間更新一次，顯示有效區為 640 × 480。

### vga_pingpong

```vhdl
library IEEE;
use IEEE.STD_LOGIC_1164.ALL;

entity vga_pingpong is
    port (
        clk         : in  std_logic;
        rst         : in  std_logic;

        btn_p1_up   : in  std_logic;
        btn_p1_down : in  std_logic;
        btn_p2_up   : in  std_logic;
        btn_p2_down : in  std_logic;

        vga_hsync   : out std_logic;
        vga_vsync   : out std_logic;
        vga_r       : out std_logic_vector(3 downto 0);
        vga_g       : out std_logic_vector(3 downto 0);
        vga_b       : out std_logic_vector(3 downto 0)
    );
end entity;

architecture RTL of vga_pingpong is
    constant H_VISIBLE : integer := 640;
    constant V_VISIBLE : integer := 480;
    constant H_TOTAL   : integer := 800;
    constant V_TOTAL   : integer := 525;

    constant P1_X      : integer := 20;
    constant P2_X      : integer := 610;
    constant PADDLE_W  : integer := 10;
    constant PADDLE_H  : integer := 60;
    constant BALL_SIZE : integer := 8;

    constant PADDLE_CENTER : integer := (V_VISIBLE - PADDLE_H) / 2;
    constant BALL_CENTER_X : integer := (H_VISIBLE - BALL_SIZE) / 2;
    constant BALL_CENTER_Y : integer := (V_VISIBLE - BALL_SIZE) / 2;

    subtype paddle_y_t is integer range 0 to V_VISIBLE - PADDLE_H;
    subtype ball_x_t is integer range 0 to H_VISIBLE - BALL_SIZE;
    subtype ball_y_t is integer range 0 to V_VISIBLE - BALL_SIZE;
    subtype velocity_t is integer range -2 to 2;
    subtype score_t is integer range 0 to 99;
    subtype rgb_t is std_logic_vector(11 downto 0);

    type ball_next_t is record
        x        : ball_x_t;
        y        : ball_y_t;
        dx       : velocity_t;
        dy       : velocity_t;
        p1_point : std_logic;
        p2_point : std_logic;
    end record;

    signal pix_div  : integer range 0 to 3 := 0;
    signal pixel_ce : std_logic;
    signal frame_ce : std_logic;
    signal h_count  : integer range 0 to H_TOTAL - 1 := 0;
    signal v_count  : integer range 0 to V_TOTAL - 1 := 0;

    signal btn_meta : std_logic_vector(3 downto 0) := "0000";
    signal btn_sync : std_logic_vector(3 downto 0) := "0000";

    signal p1_y   : paddle_y_t := PADDLE_CENTER;
    signal p2_y   : paddle_y_t := PADDLE_CENTER;
    signal ball_x : ball_x_t := BALL_CENTER_X;
    signal ball_y : ball_y_t := BALL_CENTER_Y;
    signal dx     : velocity_t := 2;
    signal dy     : velocity_t := 2;
    signal score1 : score_t := 0;
    signal score2 : score_t := 0;
    signal ball_next : ball_next_t;

    signal rgb : rgb_t;

    function move_paddle(
        pos      : paddle_y_t;
        up_btn   : std_logic;
        down_btn : std_logic
    ) return paddle_y_t is
    begin
        if up_btn = '1' and pos >= 10 then
            return pos - 4;
        elsif down_btn = '1' and pos + PADDLE_H <= V_VISIBLE - 10 then
            return pos + 4;
        end if;
        return pos;
    end function;

    function digit_mask(n : integer) return std_logic_vector is
    begin
        case n is
            when 0 => return "1111110";
            when 1 => return "0110000";
            when 2 => return "1101101";
            when 3 => return "1111001";
            when 4 => return "0110011";
            when 5 => return "1011011";
            when 6 => return "1011111";
            when 7 => return "1110000";
            when 8 => return "1111111";
            when 9 => return "1111011";
            when others => return "0000000";
        end case;
    end function;

    function digit_on(n, x, y : integer) return boolean is
        variable d : std_logic_vector(6 downto 0);
    begin
        if x < 0 or x >= 24 or y < 0 or y >= 40 then
            return false;
        end if;

        d := digit_mask(n);
        return
            (d(6) = '1' and x >= 4  and x < 20 and y < 4) or
            (d(5) = '1' and x >= 20 and y >= 4  and y < 18) or
            (d(4) = '1' and x >= 20 and y >= 22 and y < 36) or
            (d(3) = '1' and x >= 4  and x < 20 and y >= 36) or
            (d(2) = '1' and x < 4   and y >= 22 and y < 36) or
            (d(1) = '1' and x < 4   and y >= 4  and y < 18) or
            (d(0) = '1' and x >= 4  and x < 20 and y >= 18 and y < 22);
    end function;

begin
    -- VGA timing uses a clock enable on the 100 MHz clock.
    pixel_ce <= '1' when pix_div = 3 else '0';
    frame_ce <= '1' when pixel_ce = '1' and
                         h_count = 0 and v_count = V_VISIBLE else '0';

    p_pixel_div : process(clk, rst)
    begin
        if rst = '1' then
            pix_div <= 0;
        elsif rising_edge(clk) then
            if pix_div = 3 then
                pix_div <= 0;
            else
                pix_div <= pix_div + 1;
            end if;
        end if;
    end process;

    p_h_count : process(clk, rst)
    begin
        if rst = '1' then
            h_count <= 0;
        elsif rising_edge(clk) then
            if pixel_ce = '1' then
                if h_count = H_TOTAL - 1 then
                    h_count <= 0;
                else
                    h_count <= h_count + 1;
                end if;
            end if;
        end if;
    end process;

    p_v_count : process(clk, rst)
    begin
        if rst = '1' then
            v_count <= 0;
        elsif rising_edge(clk) then
            if pixel_ce = '1' and h_count = H_TOTAL - 1 then
                if v_count = V_TOTAL - 1 then
                    v_count <= 0;
                else
                    v_count <= v_count + 1;
                end if;
            end if;
        end if;
    end process;

    vga_hsync <= '0' when h_count >= 656 and h_count < 752 else '1';
    vga_vsync <= '0' when v_count >= 490 and v_count < 492 else '1';

    p_btn_meta : process(clk, rst)
    begin
        if rst = '1' then
            btn_meta <= "0000";
        elsif rising_edge(clk) then
            btn_meta <= btn_p1_up & btn_p1_down & btn_p2_up & btn_p2_down;
        end if;
    end process;

    p_btn_sync : process(clk, rst)
    begin
        if rst = '1' then
            btn_sync <= "0000";
        elsif rising_edge(clk) then
            btn_sync <= btn_meta;
        end if;
    end process;

    -- The game updates once per frame, during vertical blanking.
    p_p1_y : process(clk, rst)
    begin
        if rst = '1' then
            p1_y <= PADDLE_CENTER;
        elsif rising_edge(clk) then
            if frame_ce = '1' then
                p1_y <= move_paddle(p1_y, btn_sync(3), btn_sync(2));
            end if;
        end if;
    end process;

    p_p2_y : process(clk, rst)
    begin
        if rst = '1' then
            p2_y <= PADDLE_CENTER;
        elsif rising_edge(clk) then
            if frame_ce = '1' then
                p2_y <= move_paddle(p2_y, btn_sync(1), btn_sync(0));
            end if;
        end if;
    end process;

    p_ball_next : process(ball_x, ball_y, dx, dy, p1_y, p2_y)
        variable nx, ny : integer;
        variable vx, vy : velocity_t;
        variable point1, point2 : std_logic;
    begin
        nx := ball_x + dx;
        ny := ball_y + dy;
        vx := dx;
        vy := dy;
        point1 := '0';
        point2 := '0';

        if ny <= 0 and dy < 0 then
            ny := 0;
            vy := 2;
        elsif ny + BALL_SIZE >= V_VISIBLE and dy > 0 then
            ny := V_VISIBLE - BALL_SIZE;
            vy := -2;
        end if;

        if dx > 0 and ball_x + BALL_SIZE <= P2_X and
           nx + BALL_SIZE >= P2_X and
           ny + BALL_SIZE > p2_y and ny < p2_y + PADDLE_H then
            nx := P2_X - BALL_SIZE;
            vx := -2;
        elsif dx < 0 and ball_x >= P1_X + PADDLE_W and
              nx <= P1_X + PADDLE_W and
              ny + BALL_SIZE > p1_y and ny < p1_y + PADDLE_H then
            nx := P1_X + PADDLE_W;
            vx := 2;
        end if;

        if nx + BALL_SIZE > H_VISIBLE then
            point1 := '1';
            nx := BALL_CENTER_X;
            ny := BALL_CENTER_Y;
            vx := 2;
            vy := 2;
        elsif nx < 0 then
            point2 := '1';
            nx := BALL_CENTER_X;
            ny := BALL_CENTER_Y;
            vx := -2;
            vy := 2;
        end if;

        ball_next <= (x => nx, y => ny, dx => vx, dy => vy,
                      p1_point => point1, p2_point => point2);
    end process;

    p_ball_x : process(clk, rst)
    begin
        if rst = '1' then
            ball_x <= BALL_CENTER_X;
        elsif rising_edge(clk) then
            if frame_ce = '1' then
                ball_x <= ball_next.x;
            end if;
        end if;
    end process;

    p_ball_y : process(clk, rst)
    begin
        if rst = '1' then
            ball_y <= BALL_CENTER_Y;
        elsif rising_edge(clk) then
            if frame_ce = '1' then
                ball_y <= ball_next.y;
            end if;
        end if;
    end process;

    p_ball_dx : process(clk, rst)
    begin
        if rst = '1' then
            dx <= 2;
        elsif rising_edge(clk) then
            if frame_ce = '1' then
                dx <= ball_next.dx;
            end if;
        end if;
    end process;

    p_ball_dy : process(clk, rst)
    begin
        if rst = '1' then
            dy <= 2;
        elsif rising_edge(clk) then
            if frame_ce = '1' then
                dy <= ball_next.dy;
            end if;
        end if;
    end process;

    p_score1 : process(clk, rst)
    begin
        if rst = '1' then
            score1 <= 0;
        elsif rising_edge(clk) then
            if frame_ce = '1' and ball_next.p1_point = '1' then
                if score1 = 99 then
                    score1 <= 0;
                else
                    score1 <= score1 + 1;
                end if;
            end if;
        end if;
    end process;

    p_score2 : process(clk, rst)
    begin
        if rst = '1' then
            score2 <= 0;
        elsif rising_edge(clk) then
            if frame_ce = '1' and ball_next.p2_point = '1' then
                if score2 = 99 then
                    score2 <= 0;
                else
                    score2 <= score2 + 1;
                end if;
            end if;
        end if;
    end process;

    p_render : process(rst, h_count, v_count, p1_y, p2_y,
                       ball_x, ball_y, score1, score2)
        variable color : rgb_t;
    begin
        color := x"000";

        if rst = '0' and h_count < H_VISIBLE and v_count < V_VISIBLE then
            if digit_on(score1 / 10, h_count - 258, v_count - 12) or
               digit_on(score1 mod 10, h_count - 286, v_count - 12) then
                color := x"F00";
            elsif h_count >= 317 and h_count < 323 and
                  ((v_count >= 23 and v_count < 29) or
                   (v_count >= 35 and v_count < 41)) then
                color := x"FFF";
            elsif digit_on(score2 / 10, h_count - 330, v_count - 12) or
                  digit_on(score2 mod 10, h_count - 358, v_count - 12) then
                color := x"00F";
            elsif h_count >= P1_X and h_count < P1_X + PADDLE_W and
                  v_count >= p1_y and v_count < p1_y + PADDLE_H then
                color := x"FF0";
            elsif h_count >= P2_X and h_count < P2_X + PADDLE_W and
                  v_count >= p2_y and v_count < p2_y + PADDLE_H then
                color := x"FF0";
            elsif h_count >= ball_x and h_count < ball_x + BALL_SIZE and
                  v_count >= ball_y and v_count < ball_y + BALL_SIZE then
                color := x"FFF";
            end if;
        end if;

        rgb <= color;
    end process;

    vga_r <= rgb(11 downto 8);
    vga_g <= rgb(7 downto 4);
    vga_b <= rgb(3 downto 0);
end architecture;
```

## FPGA板

實機展示影片待補。
