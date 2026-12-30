# VGA_pingpong_ball

## 需求

- 使用 EGO-XZ7 FPGA 開發板實現雙人乒乓球遊戲。
- 使用 VGA 輸出 640 × 480 影像。
- 使用四個按鍵分別控制左右球拍上下移動。
- 球碰到上下邊界或球拍時反彈。
- 球超出左右邊界時，對方分數增加。
- 畫面上方顯示雙方分數。
- 使用黑色背景、黃色球拍及白色球。
- 按下 Reset 時，將遊戲恢復至初始狀態。

## 分析

- 系統時脈：100 MHz。
- 像素時脈：25 MHz。
- 水平解析度：640 pixels。
- 垂直解析度：480 pixels。
- 水平計數：0～799。
- 垂直計數：0～524。
- 畫面更新頻率：約 60 Hz。
- 球拍大小：10 × 60 pixels。
- 球拍移動速度：4 pixels/frame。
- 球大小：8 × 8 pixels。
- 球移動速度：2 pixels/frame。
- 分數範圍：00～99。
- RGB 色彩訊號：12 bits。
- 使用雙級暫存器同步按鍵輸入。
- 每次畫面更新時進行球的位置更新、碰撞判斷及分數計算。

## 使用腳位

### Input

| Signal | Pin | Bits | Description |
|---|---|---:|---|
| clk | Y9 | 1 | 100 MHz 系統時脈 |
| rst | P16 | 1 | 系統重置 |
| btn_p1_up | T18 | 1 | 左球拍向上 |
| btn_p1_down | R16 | 1 | 左球拍向下 |
| btn_p2_up | N15 | 1 | 右球拍向上 |
| btn_p2_down | R18 | 1 | 右球拍向下 |

### Output

| Signal | Bits | Description |
|---|---:|---|
| vga_hsync | 1 | 水平同步訊號 |
| vga_vsync | 1 | 垂直同步訊號 |
| vga_r[3:0] | 4 | 紅色色彩訊號 |
| vga_g[3:0] | 4 | 綠色色彩訊號 |
| vga_b[3:0] | 4 | 藍色色彩訊號 |

## 使用腳位

### Input

| Signal | FPGA Pin | Description |
|---|---|---|
| clk | Y9 | 100 MHz 系統時脈 |
| rst | P16 | 系統重置 |
| btn_p1_up | T18 | 左球拍向上 |
| btn_p1_down | R16 | 左球拍向下 |
| btn_p2_up | N15 | 右球拍向上 |
| btn_p2_down | R18 | 右球拍向下 |

### Output

| Signal | FPGA Pin | JA2 Pin | Description |
|---|---|---|---|
| vga_hsync | AA11 | 8 | 水平同步訊號 |
| vga_vsync | AB11 | 10 | 垂直同步訊號 |
| vga_r[0] | AB10 | 11 | 紅色色彩 Bit 0 |
| vga_r[1] | AB9 | 13 | 紅色色彩 Bit 1 |
| vga_r[2] | AA6 | 15 | 紅色色彩 Bit 2 |
| vga_r[3] | Y11 | 19 | 紅色色彩 Bit 3 |
| vga_g[0] | Y10 | 21 | 綠色色彩 Bit 0 |
| vga_g[1] | AB6 | 23 | 綠色色彩 Bit 1 |
| vga_g[2] | Y4 | 29 | 綠色色彩 Bit 2 |
| vga_g[3] | AA4 | 31 | 綠色色彩 Bit 3 |
| vga_b[0] | R6 | 33 | 藍色色彩 Bit 0 |
| vga_b[1] | T6 | 35 | 藍色色彩 Bit 1 |
| vga_b[2] | U4 | 37 | 藍色色彩 Bit 2 |
| vga_b[3] | AA7 | 12 | 藍色色彩 Bit 3 |

### I/O Summary

| Type | Pins |
|---|---:|
| Input | 6 |
| Output | 14 |
| Total | 20 |

- FPGA Board：EGO-XZ7
- I/O Standard：LVCMOS33
- System Clock：100 MHz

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

![VGA timing waveforms](./tcpes.svg)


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


