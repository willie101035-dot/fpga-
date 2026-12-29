# 雙板單線通訊VGA+PingPong
## 技術文件

### 架構圖

```mermaid
flowchart LR
    CLK[100 MHz clk] --> MMCM[MMCM / BUFG<br/>25.2 MHz]
    CLK --> I2C[adv7511_init]
    BTN[btn_up / btn_down / role_sel] --> TOP[top_module]
    MMCM --> SYNC[sub_moudle_sync]
    MMCM --> TOP
    SYNC -->|pixel_x / pixel_y / DE| GAME[sub_moudle_game]
    TOP -->|local_btn / remote_btn / remote_state| GAME
    GAME -->|game_state 51 bits| TOP
    TOP -->|tx_data 56 bits| LINK[link_serial]
    LINK -->|rx_data / rx_valid| TOP
    LINK <--> UART[uart_packet]
    LINK <-->|link_io 單線半雙工| PEER[另一塊 FPGA]
    GAME -->|RGB 12 bits| HDMI[YCbCr 4:2:2 輸出]
    SYNC -->|HSYNC / VSYNC| HDMI
    HDMI --> ADV[ADV7511]
    I2C -->|SCL / SDA| ADV
    ADV --> MON[HDMI 螢幕]
```

### breakdown

```mermaid
flowchart TD
    A[top_module] --> B[時脈與重置]
    B --> B1[u_mmcm / u_fb / u_pix]
    B --> B2[reset_meta / reset_sync]
    A --> C[sub_moudle_sync]
    C --> C1[h_count / v_count]
    C --> C2[hsync / vsync]
    C --> C3[disp_en_internal / pixel_x / pixel_y]
    A --> D[sub_moudle_game]
    D --> D1[按鍵同步]
    D1 --> D11[btn_meta / btn_sync]
    D --> D2[球拍控制]
    D2 --> D21[p1_y / p2_y]
    D --> D3[球與碰撞]
    D3 --> D31[ball_x / ball_y]
    D3 --> D32[ball_dx / ball_dy]
    D --> D4[分數]
    D4 --> D41[score1 / score2]
    D --> D5[畫面渲染]
    D5 --> D51[digit_mask / digit_on]
    D5 --> D52[rgb]
    D --> D6[game_state / remote_state]
    A --> E[link_serial]
    E --> E1[Master / Slave 傳送控制]
    E1 --> E11[send / wait_reply]
    E --> E2[單線 Open-drain]
    E2 --> E21[link_io]
    E --> F[uart_packet]
    F --> F1[UART TX]
    F1 --> F11[tx_shift / tx_active / tx_div / tx_bit]
    F --> F2[UART RX]
    F2 --> F21[rx_state / rx_bit / rx_byte]
    F --> F3[封包編碼與驗證]
    F3 --> F31[encode_packet / checksum / rx_buffer]
    A --> G[adv7511_init]
    G --> G1[時脈分頻與上電等待]
    G1 --> G11[divider / power_wait]
    G --> G2[暫存器 ROM]
    G2 --> G21[regs / idx]
    G --> G3[I2C FSM]
    G3 --> G31[state / byte_idx / bit_idx]
    G3 --> G32[scl_low / sda_low / failed]
    A --> H[角色與封包控制]
    H --> H1[role_meta / role_slave]
    H --> H2[local_btn / remote_btn]
    H --> H3[tx_data / rx_data]
    H --> H4[age / link_ok]
    A --> I[HDMI 輸出]
    I --> I1[u_hdmi_clk / ODDR]
    I --> I2[RGB to YCbCr]
    I --> I3[hdmi_d / hdmi_hsync / hdmi_vsync]
```

### FSM

#### uart_packet（接收）

```mermaid
stateDiagram-v2
    [*] --> IDLE
    IDLE --> START_BIT: 偵測下降緣
    START_BIT --> IDLE: 起始位元無效
    START_BIT --> DATA_BITS: 起始位元為 0
    DATA_BITS --> DATA_BITS: 未收完 8 bits
    DATA_BITS --> STOP_BIT: 收完 8 bits
    STOP_BIT --> IDLE: 取樣停止位元並處理 byte
```

#### adv7511_init

```mermaid
stateDiagram-v2
    [*] --> WAIT_POWER
    WAIT_POWER --> START_A: 等待完成
    START_A --> START_B
    START_B --> BIT_LOW
    BIT_LOW --> BIT_RISE
    BIT_RISE --> BIT_HIGH
    BIT_HIGH --> BIT_HIGH: SCL 尚未為高
    BIT_HIGH --> BIT_FALL: SCL 為高
    BIT_FALL --> BIT_LOW: 尚有資料位元
    BIT_FALL --> ACK_LOW: 8 bits 完成
    ACK_LOW --> ACK_RISE
    ACK_RISE --> ACK_HIGH
    ACK_HIGH --> ACK_HIGH: SCL 尚未為高
    ACK_HIGH --> ACK_FALL: 取樣 ACK
    ACK_FALL --> BIT_LOW: 成功且尚有 byte
    ACK_FALL --> STOP_LOW: 失敗或 3 bytes 完成
    STOP_LOW --> STOP_RISE
    STOP_RISE --> STOP_HIGH
    STOP_HIGH --> STOP_HIGH: SCL 尚未為高
    STOP_HIGH --> NEXT_REG: SCL 為高
    NEXT_REG --> WAIT_POWER: NACK 重試
    NEXT_REG --> START_A: 下一暫存器
    NEXT_REG --> FINISH: 完成全部設定
    FINISH --> FINISH
```

### AOV

```mermaid
flowchart TD
    A([一個影格開始]) --> B[Master 讀取本地與前次遠端按鍵]
    B --> C[更新球拍與球的位置]
    C --> D[判斷碰撞及計分]
    D --> E[組合 56-bit payload]
    E --> F[Master 傳送封包]
    F --> G[Slave 驗證封包並儲存遊戲狀態]
    G --> H[等待 12 個 bit 時間]
    H --> I[Slave 回傳本地按鍵與狀態]
    I --> J[Master 驗證並儲存遠端按鍵]
    J --> K([本次通訊完成])
```

### tcpes

![Single-wire UART and I2C timing waveforms](./tcpes.svg)

UART 為 50 kbaud、8N1；每個 bit 為 20 us，每包 90 bits，約 1.8 ms。Slave 接收有效封包後等待 12 個 bit 時間（約 240 us）再回覆。

波形依 RTL 推導，非實機量測。

| 訊號 | 說明 |
| --- | --- |
| tx_start | Master 在 (x=8, y=480) 發出傳送要求 |
| tx_data[55:0] | role_slave (1) + local_btn (2) + game_state (51) + 00 (2) |
| link_io | Open-drain：只拉低或高阻抗，需上拉 |
| rx_valid | 封包通過 UART checksum、角色及保留位元檢查後有效 |
| link_ok | age < 8 時有效；斷線後停止更新遊戲狀態 |

### adv7511_init
``` vhdl
library IEEE;
use IEEE.STD_LOGIC_1164.ALL;

entity adv7511_init is
    port (
        clk, rst : in std_logic; -- 100 MHz
        scl, sda : inout std_logic;
        init_done : out std_logic
    );
end entity;

architecture Behavioral of adv7511_init is
    type rom_t is array(natural range <>) of std_logic_vector(15 downto 0);
    -- YCbCr 4:2:2, 8 bits/component, style 1, right-justified.
    -- ADV7511 D[23:16] = alternating Cb/Cr, D[15:8] = Y.
    -- Convert to full-range RGB 4:4:4 internally (BT.601, Table 42).
    -- 640x480: H lead to DE lead = 144 pixels; V lead to DE lead = 35 lines.
    -- DE generator: H delay minus one=143, width=640, height=480.
    constant regs : rom_t := (
        x"D6C0", x"4110",
        x"9803", x"9902", x"9AE0", x"9C30", x"9D61",
        x"A2A4", x"A3A4", x"A544", x"AB40", x"DE9C",
        x"E0D0", x"F900",
        x"1501", x"1678", x"4808", x"1866",
        x"1969", x"1A04", x"1BAC", x"1C00", x"1D00", x"1E1C", x"1F81",
        x"201C", x"21BC", x"2204", x"23AD", x"241E", x"256E", x"2602", x"2720",
        x"281F", x"29FE", x"2A04", x"2BAD", x"2C08", x"2D1A", x"2E1B", x"2FA9",
        x"18E6",
        x"1701", x"3523", x"36E3", x"3705",
        x"3800", x"391E", x"3A00", x"FB00",
        x"4C04", x"5500", x"5708", x"AF06"
    );
    type state_t is (WAIT_POWER, START_A, START_B, BIT_LOW, BIT_RISE,
                     BIT_HIGH, BIT_FALL, ACK_LOW, ACK_RISE, ACK_HIGH,
                     ACK_FALL, STOP_LOW, STOP_RISE, STOP_HIGH, NEXT_REG, FINISH);
    signal state : state_t := WAIT_POWER;
    signal divider : integer range 0 to 249 := 0;
    signal power_wait : integer range 0 to 3999 := 0;
    signal idx : integer range 0 to regs'high := 0;
    signal byte_idx : integer range 0 to 2 := 0;
    signal bit_idx : integer range 0 to 7 := 7;
    signal data_byte : std_logic_vector(7 downto 0) := x"72";
    signal addr : std_logic_vector(7 downto 0) := x"72";
    signal scl_low, sda_low, failed : std_logic := '0';
begin
    -- Open drain: never drive logic 1.
    scl <= '0' when scl_low='1' else 'Z';
    sda <= '0' when sda_low='1' else 'Z';
    init_done <= '1' when state=FINISH else '0';
    process(clk, rst)
    begin
        if rst='1' then
            state<=WAIT_POWER; divider<=0; power_wait<=0;
            idx<=0; byte_idx<=0; bit_idx<=7; data_byte<=x"72";
            addr<=x"72"; scl_low<='0'; sda_low<='0'; failed<='0';
        elsif rising_edge(clk) then
            if divider=249 then
                divider<=0;
                case state is
                    when WAIT_POWER =>
                        scl_low<='0'; sda_low<='0';
                        if power_wait=3999 then
                            power_wait<=0; state<=START_A;
                        else power_wait<=power_wait+1;
                        end if;
                    when START_A =>
                        scl_low<='0'; sda_low<='0';
                        byte_idx<=0; bit_idx<=7; data_byte<=addr;
                        failed<='0'; state<=START_B;
                    when START_B =>
                        sda_low<='1'; state<=BIT_LOW;
                    when BIT_LOW =>
                        scl_low<='1'; sda_low<=not data_byte(bit_idx);
                        state<=BIT_RISE;
                    when BIT_RISE =>
                        scl_low<='0'; state<=BIT_HIGH;
                    when BIT_HIGH =>
                        -- Keep data stable for the high pulse.
                        if to_X01(scl)='1' then state<=BIT_FALL; end if;
                    when BIT_FALL =>
                        scl_low<='1';
                        if bit_idx=0 then state<=ACK_LOW;
                        else bit_idx<=bit_idx-1; state<=BIT_LOW;
                        end if;
                    when ACK_LOW =>
                        scl_low<='1'; sda_low<='0'; state<=ACK_RISE;
                    when ACK_RISE =>
                        scl_low<='0'; state<=ACK_HIGH;
                    when ACK_HIGH =>
                        if to_X01(scl)='1' then
                            if to_X01(sda)/='0' then failed<='1'; end if;
                            state<=ACK_FALL;
                        end if;
                    when ACK_FALL =>
                        scl_low<='1';
                        if failed='1' or byte_idx=2 then
                            state<=STOP_LOW;
                        else
                            if byte_idx=0 then data_byte<=regs(idx)(15 downto 8);
                            else data_byte<=regs(idx)(7 downto 0);
                            end if;
                            byte_idx<=byte_idx+1; bit_idx<=7; state<=BIT_LOW;
                        end if;
                    when STOP_LOW =>
                        scl_low<='1'; sda_low<='1'; state<=STOP_RISE;
                    when STOP_RISE =>
                        scl_low<='0'; state<=STOP_HIGH;
                    when STOP_HIGH =>
                        if to_X01(scl)='1' then sda_low<='0'; state<=NEXT_REG; end if;
                    when NEXT_REG =>
                        if failed='1' then
                            -- ADV7511 address strap may select 0x39 or 0x3D.
                            if byte_idx=0 then
                                if addr=x"72" then addr<=x"7A"; else addr<=x"72"; end if;
                            end if;
                            idx<=0; power_wait<=0; state<=WAIT_POWER;
                        elsif idx=regs'high then state<=FINISH;
                        else idx<=idx+1; state<=START_A;
                        end if;
                    when FINISH =>
                        scl_low<='0'; sda_low<='0';
                end case;
            else divider<=divider+1;
            end if;
        end if;
    end process;
end architecture;

```
### link_serial
``` vhdl
library IEEE;
use IEEE.STD_LOGIC_1164.ALL;
use IEEE.NUMERIC_STD.ALL;

-- Internal UART, 8N1, 50 kbaud at 25.2 MHz when CLKS_PER_BIT=504.
-- Packet: A5 + seven payload bytes (LSB byte first) + XOR checksum.
entity uart_packet is
    generic (CLKS_PER_BIT : positive := 504);
    port (
        clk, rst : in std_logic;
        tx_start : in std_logic;
        tx_payload : in std_logic_vector(55 downto 0);
        tx_pin : out std_logic;
        tx_busy : out std_logic;
        rx_pin : in std_logic;
        rx_payload : out std_logic_vector(55 downto 0);
        rx_valid : out std_logic
    );
end entity;

architecture RTL of uart_packet is
    function checksum(p : std_logic_vector(55 downto 0)) return std_logic_vector is
        variable c : std_logic_vector(7 downto 0) := x"A5";
    begin
        for i in 0 to 6 loop
            c := c xor p(i*8+7 downto i*8);
        end loop;
        return c;
    end function;
    function encode_packet(p : std_logic_vector(55 downto 0)) return std_logic_vector is
        variable packet : std_logic_vector(71 downto 0);
        variable serial : std_logic_vector(89 downto 0);
    begin
        packet := checksum(p) & p & x"A5";
        for i in 0 to 8 loop
            serial(i*10+9 downto i*10) := '1' & packet(i*8+7 downto i*8) & '0';
        end loop;
        return serial;
    end function;
    signal tx_shift : std_logic_vector(89 downto 0) := (others=>'1');
    signal tx_active : std_logic := '0';
    signal tx_div : integer range 0 to CLKS_PER_BIT-1 := 0;
    signal tx_bit : integer range 0 to 89 := 0;

    type rx_state_t is (IDLE, START_BIT, DATA_BITS, STOP_BIT);
    signal rx_state : rx_state_t := IDLE;
    signal rx_meta, rx_sync, rx_prev : std_logic := '1';
    signal rx_div : integer range 0 to CLKS_PER_BIT-1 := 0;
    signal rx_bit : integer range 0 to 7 := 0;
    signal rx_byte : std_logic_vector(7 downto 0) := (others=>'0');
    signal rx_count : integer range 0 to 8 := 0;
    signal rx_buffer : std_logic_vector(55 downto 0) := (others=>'0');
    signal gap : integer range 0 to 30*CLKS_PER_BIT := 30*CLKS_PER_BIT;
begin
    tx_pin <= tx_shift(0) when tx_active='1' else '1';
    tx_busy <= tx_active;
    process(clk, rst)
    begin
        if rst='1' then
            tx_shift<=(others=>'1'); tx_active<='0'; tx_div<=0; tx_bit<=0;
        elsif rising_edge(clk) then
            if tx_active='0' then
                if tx_start='1' then
                    tx_shift<=encode_packet(tx_payload); tx_active<='1'; tx_div<=0; tx_bit<=0;
                end if;
            elsif tx_div=CLKS_PER_BIT-1 then
                tx_div<=0;
                tx_shift<='1' & tx_shift(89 downto 1);
                if tx_bit=89 then tx_active<='0';
                else tx_bit<=tx_bit+1;
                end if;
            else tx_div<=tx_div+1;
            end if;
        end if;
    end process;

    process(clk, rst)
    begin
        if rst='1' then
            rx_meta<='1'; rx_sync<='1'; rx_prev<='1';
            rx_state<=IDLE; rx_div<=0; rx_bit<=0; rx_count<=0;
            rx_buffer<=(others=>'0'); rx_byte<=(others=>'0');
            rx_payload<=(others=>'0'); rx_valid<='0';
            gap<=30*CLKS_PER_BIT;
        elsif rising_edge(clk) then
            rx_meta<=to_X01(rx_pin); rx_sync<=rx_meta; rx_prev<=rx_sync;
            rx_valid<='0';
            if gap<30*CLKS_PER_BIT then gap<=gap+1;
            else rx_count<=0; -- packet resynchronizes after the inter-frame gap
            end if;
            case rx_state is
                when IDLE =>
                    if rx_prev='1' and rx_sync='0' then
                        rx_div<=CLKS_PER_BIT/2-1;
                        rx_state<=START_BIT;
                    end if;
                when START_BIT =>
                    if rx_div=0 then
                        if rx_sync='0' then
                            rx_div<=CLKS_PER_BIT-1; rx_bit<=0; rx_state<=DATA_BITS;
                        else rx_state<=IDLE;
                        end if;
                    else rx_div<=rx_div-1;
                    end if;
                when DATA_BITS =>
                    if rx_div=0 then
                        rx_byte(rx_bit)<=rx_sync; rx_div<=CLKS_PER_BIT-1;
                        if rx_bit=7 then rx_state<=STOP_BIT;
                        else rx_bit<=rx_bit+1;
                        end if;
                    else rx_div<=rx_div-1;
                    end if;
                when STOP_BIT =>
                    if rx_div=0 then
                        rx_state<=IDLE;
                        if rx_sync='1' then
                            gap<=0;
                            if rx_count=0 then
                                if rx_byte=x"A5" then rx_count<=1; end if;
                            elsif rx_count<=7 then
                                rx_buffer((rx_count-1)*8+7 downto (rx_count-1)*8)<=rx_byte;
                                rx_count<=rx_count+1;
                            else
                                if checksum(rx_buffer)=rx_byte then
                                    rx_payload<=rx_buffer; rx_valid<='1';
                                end if;
                                rx_count<=0;
                            end if;
                        else rx_count<=0;
                        end if;
                    else rx_div<=rx_div-1;
                    end if;
            end case;
        end if;
    end process;
end architecture;

library IEEE;
use IEEE.STD_LOGIC_1164.ALL;

-- Same bitstream on both boards: master initiates, slave responds.
-- Open drain: each board can only pull low or release the bus. Never drive high.
entity link_serial is
    generic (CLKS_PER_BIT : positive := 504);
    port (
        clk, rst, role_slave, frame_start : in std_logic;
        tx_payload : in std_logic_vector(55 downto 0);
        link_io : inout std_logic;
        rx_payload : out std_logic_vector(55 downto 0);
        rx_valid : out std_logic
    );
end entity;

architecture Half_Duplex of link_serial is
    constant REPLY_GUARD : positive := 12*CLKS_PER_BIT;
    signal uart_tx, busy, send, received : std_logic := '0';
    signal peer_data : std_logic_vector(55 downto 0);
    signal wait_reply : integer range 0 to REPLY_GUARD := 0;
    signal previous_role : std_logic := '0';
begin
    -- Synthesis creates a bidirectional IOBUF at the top-level GPIO pin.
    link_io <= '0' when busy='1' and uart_tx='0' and rst='0' else 'Z';
    u_uart : entity work.uart_packet
        generic map(CLKS_PER_BIT=>CLKS_PER_BIT)
        port map(clk=>clk,rst=>rst,tx_start=>send,tx_payload=>tx_payload,
                 tx_pin=>uart_tx,tx_busy=>busy,rx_pin=>link_io,
                 rx_payload=>peer_data,rx_valid=>received);

    process(clk, rst)
    begin
        if rst='1' then
            send<='0'; wait_reply<=0; previous_role<='0';
            rx_valid<='0'; rx_payload<=(others=>'0');
        elsif rising_edge(clk) then
            previous_role<=role_slave;
            send<='0'; rx_valid<='0';
            if previous_role/=role_slave then
                wait_reply<=0;
            else
                -- Ignore packets echoed from this board and reject wrong role.
                if received='1' and busy='0' and peer_data(55)/=role_slave and
                   peer_data(1 downto 0)="00" then
                    rx_payload<=peer_data; rx_valid<='1';
                    if role_slave='1' then
                        wait_reply<=REPLY_GUARD;
                    end if;
                elsif wait_reply>0 then
                    wait_reply<=wait_reply-1;
                    if wait_reply=1 and role_slave='1' and busy='0' and
                       to_X01(link_io)='1' then
                        send<='1';
                    end if;
                end if;
                -- Only master can initiate. Slave never transmits unsolicited.
                if role_slave='0' and frame_start='1' and busy='0' and
                   to_X01(link_io)='1' then
                    send<='1';
                end if;
            end if;
        end if;
    end process;
end architecture;
```
### sub_moudle_game
```vhdl
library IEEE;
use IEEE.STD_LOGIC_1164.ALL;
use IEEE.NUMERIC_STD.ALL;

entity sub_moudle_game is
    port (
        clk_25MHz, rst, disp_en_internal : in std_logic;
        pixel_x : in integer range 0 to 799;
        pixel_y : in integer range 0 to 524;
        btn_p1_up, btn_p1_down, btn_p2_up, btn_p2_down : in std_logic;
        role_slave, link_ok : in std_logic;
        remote_state : in std_logic_vector(50 downto 0);
        game_state : out std_logic_vector(50 downto 0);
        rgb : out std_logic_vector(11 downto 0);
        score_p1, score_p2 : out integer range 0 to 99
    );
end entity;

architecture Behavioral of sub_moudle_game is
    constant MAX_X : integer := 640;
    constant MAX_Y : integer := 480;
    constant PADDLE_W : integer := 10;
    constant PADDLE_H : integer := 60;
    constant BALL_SIZE : integer := 8;
    constant P1_X : integer := 20;
    constant P2_X : integer := 610;
    signal p1_y, p2_y : integer range 0 to 420 := 210;
    signal ball_x : integer range 0 to 632 := 316;
    signal ball_y : integer range 0 to 472 := 236;
    signal ball_dx, ball_dy : integer range -2 to 2 := 2;
    signal score1, score2 : integer range 0 to 99 := 0;
    signal btn_meta, btn_sync : std_logic_vector(3 downto 0) := (others => '0');
    -- Seven-segment font: A, B, C, D, E, F, G.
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
    -- Each digit occupies 24 x 40 pixels; local top-left = (0,0).
    function digit_on(n, x, y : integer) return boolean is
        variable d : std_logic_vector(6 downto 0);
    begin
        if x < 0 or x >= 24 or y < 0 or y >= 40 then
            return false;
        end if;
        d := digit_mask(n);
        return
           (d(6)='1' and x>=4 and x<20 and y<4) or
           (d(5)='1' and x>=20 and y>=4 and y<18) or
           (d(4)='1' and x>=20 and y>=22 and y<36) or
           (d(3)='1' and x>=4 and x<20 and y>=36) or
           (d(2)='1' and x<4 and y>=22 and y<36) or
           (d(1)='1' and x<4 and y>=4 and y<18) or
           (d(0)='1' and x>=4 and x<20 and y>=18 and y<22);
    end function;
begin
    score_p1 <= score1;
    score_p2 <= score2;
    game_state <= std_logic_vector(to_unsigned(p1_y,9)) &
                  std_logic_vector(to_unsigned(p2_y,9)) &
                  std_logic_vector(to_unsigned(ball_x,10)) &
                  std_logic_vector(to_unsigned(ball_y,9)) &
                  std_logic_vector(to_unsigned(score1,7)) &
                  std_logic_vector(to_unsigned(score2,7));

    process(clk_25MHz, rst)
        variable nx, ny, dx, dy : integer;
    begin
        if rst='1' then
            p1_y <= 210; p2_y <= 210;
            ball_x <= 316; ball_y <= 236;
            ball_dx <= 2; ball_dy <= 2;
            score1 <= 0; score2 <= 0;
            btn_meta <= (others => '0');
            btn_sync <= (others => '0');
        elsif rising_edge(clk_25MHz) then
            btn_meta <= btn_p1_up & btn_p1_down & btn_p2_up & btn_p2_down;
            btn_sync <= btn_meta;
            -- Update once per frame, during vertical blanking.
            if pixel_x=0 and pixel_y=480 then
              if role_slave='1' then
                -- Slave only copies master state; never calculates collisions.
                if link_ok='1' then
                    p1_y <= to_integer(unsigned(remote_state(50 downto 42)));
                    p2_y <= to_integer(unsigned(remote_state(41 downto 33)));
                    ball_x <= to_integer(unsigned(remote_state(32 downto 23)));
                    ball_y <= to_integer(unsigned(remote_state(22 downto 14)));
                    score1 <= to_integer(unsigned(remote_state(13 downto 7)));
                    score2 <= to_integer(unsigned(remote_state(6 downto 0)));
                end if;
              elsif link_ok='1' then
                if btn_sync(3)='1' and p1_y>=10 then p1_y <= p1_y-4;
                elsif btn_sync(2)='1' and p1_y+PADDLE_H<=MAX_Y-10 then p1_y <= p1_y+4;
                end if;
                if btn_sync(1)='1' and p2_y>=10 then p2_y <= p2_y-4;
                elsif btn_sync(0)='1' and p2_y+PADDLE_H<=MAX_Y-10 then p2_y <= p2_y+4;
                end if;

                dx := ball_dx; dy := ball_dy;
                nx := ball_x + dx; ny := ball_y + dy;
                if ny<=0 and dy<0 then ny:=0; dy:=2;
                elsif ny+BALL_SIZE>=MAX_Y and dy>0 then ny:=MAX_Y-BALL_SIZE; dy:=-2;
                end if;
                if dx>0 and ball_x+BALL_SIZE<=P2_X and nx+BALL_SIZE>=P2_X
                   and ny+BALL_SIZE>p2_y and ny<p2_y+PADDLE_H then
                    nx:=P2_X-BALL_SIZE; dx:=-2;
                elsif dx<0 and ball_x>=P1_X+PADDLE_W and nx<=P1_X+PADDLE_W
                   and ny+BALL_SIZE>p1_y and ny<p1_y+PADDLE_H then
                    nx:=P1_X+PADDLE_W; dx:=2;
                end if;
                -- Right miss => player 1 scores. Left miss => player 2 scores.
                if nx+BALL_SIZE>MAX_X then
                    if score1=99 then score1<=0; else score1<=score1+1; end if;
                    nx:=316; ny:=236; dx:=2; dy:=2;
                elsif nx<0 then
                    if score2=99 then score2<=0; else score2<=score2+1; end if;
                    nx:=316; ny:=236; dx:=-2; dy:=2;
                end if;
                ball_x<=nx; ball_y<=ny;
                ball_dx<=dx; ball_dy<=dy;
              end if;
            end if;
        end if;
    end process;

    -- Top-center scoreboard: two red digits, white colon, two blue digits.
    -- Overall area x=258..381, y=12..51; center = x=320.
    process(disp_en_internal, pixel_x, pixel_y, p1_y, p2_y, ball_x, ball_y, score1, score2)
    begin
        rgb <= x"000";
        if disp_en_internal='1' then
            if digit_on(score1/10,pixel_x-258,pixel_y-12) or
               digit_on(score1 mod 10,pixel_x-286,pixel_y-12) then
                rgb<=x"F00";
            elsif pixel_x>=317 and pixel_x<323 and
                  ((pixel_y>=23 and pixel_y<29) or (pixel_y>=35 and pixel_y<41)) then
                rgb<=x"FFF";
            elsif digit_on(score2/10,pixel_x-330,pixel_y-12) or
                  digit_on(score2 mod 10,pixel_x-358,pixel_y-12) then
                rgb<=x"00F";
            elsif pixel_x>=P1_X and pixel_x<P1_X+PADDLE_W and pixel_y>=p1_y and pixel_y<p1_y+PADDLE_H then
                rgb<=x"FF0";
            elsif pixel_x>=P2_X and pixel_x<P2_X+PADDLE_W and pixel_y>=p2_y and pixel_y<p2_y+PADDLE_H then
                rgb<=x"FF0";
            elsif pixel_x>=ball_x and pixel_x<ball_x+BALL_SIZE and pixel_y>=ball_y and pixel_y<ball_y+BALL_SIZE then
                rgb<=x"FFF";
            end if;
        end if;
    end process;
end architecture;
```
### sub_moudle_sync
```vhdl
library IEEE;
use IEEE.STD_LOGIC_1164.ALL;

entity sub_moudle_sync is
    port (
        clk_25MHz, rst : in std_logic;
        hsync, vsync, disp_en_internal : out std_logic;
        pixel_x : out integer range 0 to 799;
        pixel_y : out integer range 0 to 524
    );
end entity;

architecture Behavioral of sub_moudle_sync is
    signal h_count : integer range 0 to 799 := 0;
    signal v_count : integer range 0 to 524 := 0;
begin
    process(clk_25MHz, rst)
    begin
        if rst = '1' then
            h_count <= 0;
            v_count <= 0;
        elsif rising_edge(clk_25MHz) then
            if h_count = 799 then
                h_count <= 0;
                if v_count = 524 then v_count <= 0;
                else v_count <= v_count + 1;
                end if;
            else h_count <= h_count + 1;
            end if;
        end if;
    end process;

    -- Active-low 640 x 480 sync, RGB and sync use the same counters.
    hsync <= '0' when h_count >= 656 and h_count < 752 else '1';
    vsync <= '0' when v_count >= 490 and v_count < 492 else '1';
    disp_en_internal <= '1' when h_count < 640 and v_count < 480 and rst = '0' else '0';
    pixel_x <= h_count;
    pixel_y <= v_count;
end architecture;
```
### top_module
```vhdl
library IEEE;
use IEEE.STD_LOGIC_1164.ALL;
use IEEE.NUMERIC_STD.ALL;
library UNISIM;
use UNISIM.VComponents.ALL;

entity top_module is
    port (
        clk, rst : in std_logic;
        btn_up, btn_down, role_sel : in std_logic;
        link_io : inout std_logic;
        link_led : out std_logic;
        hdmi_clk, hdmi_hsync, hdmi_vsync : out std_logic;
        hdmi_d : out std_logic_vector(23 downto 0);
        hdmi_scl, hdmi_sda : inout std_logic;
        hdmi_ready : out std_logic
    );
end entity;

architecture Structural of top_module is
    signal clk_pix, clk_pix_raw, fb_raw, fb, locked : std_logic;
    signal video_rst, reset_meta, reset_sync : std_logic := '1';
    signal hs, vs, de : std_logic;
    signal x : integer range 0 to 799;
    signal y : integer range 0 to 524;
    signal rgb : std_logic_vector(11 downto 0);
    signal role_meta, role_slave, role_prev : std_logic := '0';
    signal local_meta, local_btn, remote_btn : std_logic_vector(1 downto 0) := "00";
    signal local_state, remote_state : std_logic_vector(50 downto 0) := (others=>'0');
    signal tx_data, rx_data : std_logic_vector(55 downto 0);
    signal tx_start, rx_valid, link_ok : std_logic;
    signal age : integer range 0 to 8 := 8;
    function valid_state(s : std_logic_vector(50 downto 0)) return boolean is
    begin
        return unsigned(s(50 downto 42))<=420 and unsigned(s(41 downto 33))<=420 and
               unsigned(s(32 downto 23))<=632 and unsigned(s(22 downto 14))<=472 and
               unsigned(s(13 downto 7))<=99 and unsigned(s(6 downto 0))<=99;
    end function;
begin
    -- 100 MHz * 31.5 / 5 / 25 = 25.2 MHz (800*525*60).
    u_mmcm : MMCME2_BASE
        generic map(CLKIN1_PERIOD=>10.0, DIVCLK_DIVIDE=>5,
                    CLKFBOUT_MULT_F=>31.5, CLKOUT0_DIVIDE_F=>25.0)
        port map(CLKIN1=>clk, CLKFBIN=>fb, CLKFBOUT=>fb_raw,
                 CLKOUT0=>clk_pix_raw, LOCKED=>locked, PWRDWN=>'0', RST=>rst,
                 CLKFBOUTB=>open, CLKOUT0B=>open, CLKOUT1=>open, CLKOUT1B=>open,
                 CLKOUT2=>open, CLKOUT2B=>open, CLKOUT3=>open, CLKOUT3B=>open,
                 CLKOUT4=>open, CLKOUT5=>open, CLKOUT6=>open);
    u_fb : BUFG port map(I=>fb_raw,O=>fb);
    u_pix : BUFG port map(I=>clk_pix_raw,O=>clk_pix);
    video_rst <= rst or not locked;
    process(clk_pix, video_rst)
    begin
        if video_rst='1' then reset_meta<='1'; reset_sync<='1';
        elsif rising_edge(clk_pix) then reset_meta<='0'; reset_sync<=reset_meta;
        end if;
    end process;

    u_sync : entity work.sub_moudle_sync
        port map(clk_25MHz=>clk_pix,rst=>reset_sync,hsync=>hs,vsync=>vs,
                 disp_en_internal=>de,pixel_x=>x,pixel_y=>y);
    u_game : entity work.sub_moudle_game
        port map(clk_25MHz=>clk_pix,rst=>reset_sync,disp_en_internal=>de,
                 pixel_x=>x,pixel_y=>y,btn_p1_up=>local_btn(1),btn_p1_down=>local_btn(0),
                 btn_p2_up=>remote_btn(1),btn_p2_down=>remote_btn(0),rgb=>rgb,
                 role_slave=>role_slave,link_ok=>link_ok,remote_state=>remote_state,game_state=>local_state,
                 score_p1=>open,score_p2=>open);
    -- Master requests a transfer once per frame. Slave replies on the same wire.
    tx_start <= '1' when x=8 and y=480 and reset_sync='0' else '0';
    tx_data <= role_slave & local_btn & local_state & "00";
    link_ok <= '1' when age<8 else '0';
    link_led <= link_ok;
    u_link : entity work.link_serial
        generic map(CLKS_PER_BIT=>504)
        port map(clk=>clk_pix,rst=>reset_sync,role_slave=>role_slave,
                 frame_start=>tx_start,tx_payload=>tx_data,
                 link_io=>link_io,rx_payload=>rx_data,rx_valid=>rx_valid);
    process(clk_pix, reset_sync)
    begin
        if reset_sync='1' then
            role_meta<='0'; role_slave<='0'; role_prev<='0';
            local_meta<="00"; local_btn<="00"; remote_btn<="00";
            remote_state<=(others=>'0'); age<=8;
        elsif rising_edge(clk_pix) then
            role_meta<=role_sel; role_slave<=role_meta; role_prev<=role_slave;
            local_meta<=btn_up & btn_down; local_btn<=local_meta;
            if role_slave/=role_prev then
                age<=8; remote_btn<="00";
            elsif rx_valid='1' and rx_data(55)/=role_slave and rx_data(1 downto 0)="00" then
                if role_slave='0' then
                    remote_btn<=rx_data(54 downto 53); age<=0;
                elsif valid_state(rx_data(52 downto 2)) then
                    remote_state<=rx_data(52 downto 2); age<=0;
                end if;
            elsif x=0 and y=480 then
                if age<8 then age<=age+1; end if;
                if age>=7 then remote_btn<="00"; end if;
            end if;
        end if;
    end process;
    u_init : entity work.adv7511_init
        port map(clk=>clk,rst=>rst,scl=>hdmi_scl,sda=>hdmi_sda,init_done=>hdmi_ready);

    -- Forward actual pixel clock. Data is changed on falling edge
    -- so ADV7511 can capture stable data on the rising edge.
    u_hdmi_clk : ODDR
        generic map(DDR_CLK_EDGE=>"SAME_EDGE")
        port map(C=>clk_pix,CE=>'1',D1=>'1',D2=>'0',Q=>hdmi_clk,R=>'0',S=>'0');
    process(clk_pix)
        variable ycbcr : std_logic_vector(23 downto 0);
    begin
        if falling_edge(clk_pix) then
            hdmi_hsync<=hs; hdmi_vsync<=vs;
            -- Fixed game palette: packed Y, Cb, Cr (8-bit BT.601).
            -- Black requires Y=16 and neutral Cb=Cr=128, not zero chroma.
            case rgb is
                when x"F00" => ycbcr := x"515AF0"; -- red
                when x"00F" => ycbcr := x"29F06E"; -- blue
                when x"FF0" => ycbcr := x"D21092"; -- yellow
                when x"FFF" => ycbcr := x"EB8080"; -- white
                when others => ycbcr := x"108080"; -- black
            end case;
            -- Table 18, style 1: ADV D[15:8]=Y, D[23:16]=Cb/Cr.
            -- The EGO-XZ7 schematic swaps byte positions relative to ADV.
            hdmi_d(7 downto 0)<=ycbcr(23 downto 16);
            if (x mod 2)=0 then
                hdmi_d(15 downto 8)<=ycbcr(15 downto 8); -- even pixel: Cb
            else
                hdmi_d(15 downto 8)<=ycbcr(7 downto 0);  -- odd pixel: Cr
            end if;
            hdmi_d(23 downto 16)<=(others=>'0'); -- unused ADV D[7:0]
        end if;
    end process;
end architecture;
```

## FPGA板

實機展示影片待補。
