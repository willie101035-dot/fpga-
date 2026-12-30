# BALL

## 需求

- 使用 8 顆 LED 顯示乒乓球移動的位置。
- 使用 btn_l、btn_r 分別控制左右玩家擊球。
- 球到達對方邊界時，玩家須在指定位置擊球，否則對方得分。
- 一方得分後，透過 LED 顯示雙方分數，再返回等待發球狀態。
- rst 為高準位時，重置遊戲及分數。

## 分析

- div_counter 計數 0～1,999,999，slow_clk 產生單週期更新脈衝（100 MHz 時約 50 Hz）。
- FSM 包含 WAIT_SERVE、PLAYING、SHOW_SCORE 三個狀態。
- ball_reg 為 10-bit 球位置暫存器，其中 8 bits 用於 LED 顯示。
- dir 控制球的移動方向；score_l、score_r 分別記錄 4-bit 分數。
- delay_cnt 控制分數顯示時間，顯示結束後返回 WAIT_SERVE。
- led_out 依狀態顯示球位置或雙方分數。

## 使用腳位

| Signal | FPGA Pin | Description |
|---|---|---|
| clk | Y9 | 100 MHz 系統時脈 |
| rst | F22 | 系統重置 |
| btn_l | T18 | 左玩家擊球 |
| btn_r | R16 | 右玩家擊球 |
| led_out[0] | T22 | LED0 |
| led_out[1] | T21 | LED1 |
| led_out[2] | U22 | LED2 |
| led_out[3] | U21 | LED3 |
| led_out[4] | V22 | LED4 |
| led_out[5] | W22 | LED5 |
| led_out[6] | U19 | LED6 |
| led_out[7] | U14 | LED7 |

腳位參考既有 pingpong_top 專案 XDC；實際使用以本 Lab 的約束檔為準。

## 技術文件

### 架構圖

<img width="1889" height="723" alt="image" src="https://github.com/user-attachments/assets/bd7b520b-0939-4306-b193-4220ec21c444" />

### breakdown

<img width="1077" height="276" alt="image" src="https://github.com/user-attachments/assets/8a10929f-516f-440f-ac25-5443e35d7827" />

### FSM

<img width="819" height="427" alt="image" src="https://github.com/user-attachments/assets/7e63a01d-e490-44bc-8fc1-5dc2b5b669e6" />

### AOV

<img width="1012" height="163" alt="image" src="https://github.com/user-attachments/assets/bbf6824a-b685-40ef-ba40-6bbcd5a596d6" />

### MSC

<img width="1111" height="238" alt="image" src="https://github.com/user-attachments/assets/f162541f-6974-4b17-8dbb-6d0d4bd4cbfb" />

### 波形圖

<img width="1545" height="788" alt="image" src="https://github.com/user-attachments/assets/83a89cea-28c7-4899-952e-d9aa6dc83e39" />

### pingpong_top

```vhdl
library IEEE;
use IEEE.STD_LOGIC_1164.ALL;
use IEEE.NUMERIC_STD.ALL;

entity pingpong_top is
    port(
        clk          : in  std_logic;
        rst          : in  std_logic;
        btn_l        : in  std_logic;
        btn_r        : in  std_logic;
        led_out      : out std_logic_vector(7 downto 0)
    );
end pingpong_top;

architecture Behavioral of pingpong_top is
    constant DIV_CNT     : integer := 2000000; 
    
    signal div_counter   : integer range 0 to DIV_CNT - 1 := 0;
    signal slow_clk      : std_logic := '0';
    
    signal ball_reg      : std_logic_vector(9 downto 0);
    signal dir           : std_logic;
    signal score_l       : unsigned(3 downto 0);
    signal score_r       : unsigned(3 downto 0);
    
    type state_type is (WAIT_SERVE, PLAYING, SHOW_SCORE);
    signal current_state : state_type;
    signal delay_cnt     : integer range 0 to 10;
begin

    process(clk, rst)
    begin
        if rst = '1' then
            div_counter <= 0;
        elsif rising_edge(clk) then
            if div_counter = DIV_CNT - 1 then
                div_counter <= 0;
            else
                div_counter <= div_counter + 1;
            end if;
        end if;
    end process;

    process(clk, rst)
    begin
        if rst = '1' then
            slow_clk <= '0';
        elsif rising_edge(clk) then
            if div_counter = DIV_CNT - 1 then
                slow_clk <= '1'; 
            else
                slow_clk <= '0'; 
            end if;
        end if;
    end process;

    process(clk, rst)
    begin
        if rst = '1' then
            current_state <= WAIT_SERVE;
        elsif rising_edge(clk) then
            if slow_clk = '1' then
                case current_state is
                    when WAIT_SERVE =>
                        if (ball_reg(8) = '1' and btn_l = '1') or (ball_reg(1) = '1' and btn_r = '1') then
                            current_state <= PLAYING;
                        end if;
                    when PLAYING =>
                        if dir = '0' and (ball_reg(1) = '1' or ball_reg(0) = '1') and btn_r = '1' then
                            current_state <= PLAYING;
                        elsif dir = '1' and (ball_reg(9) = '1' or ball_reg(8) = '1') and btn_l = '1' then
                            current_state <= PLAYING;
                        elsif (dir = '0' and ball_reg(0) = '1') or (dir = '0' and ball_reg(1) = '0' and ball_reg(0) = '0' and btn_r = '1') then
                            current_state <= SHOW_SCORE;
                        elsif (dir = '1' and ball_reg(9) = '1') or (dir = '1' and ball_reg(9) = '0' and ball_reg(8) = '0' and btn_l = '1') then
                            current_state <= SHOW_SCORE;
                        end if;
                    when SHOW_SCORE =>
                        if delay_cnt = 10 then
                            current_state <= WAIT_SERVE;
                        end if;
                end case;
            end if;
        end if;
    end process;
    
    process(clk, rst)
    begin
        if rst = '1' then
            ball_reg <= "0100000000";
        elsif rising_edge(clk) then
            if slow_clk = '1' then
                if current_state = SHOW_SCORE and delay_cnt = 10 then
                    if score_l > score_r then
                        ball_reg <= "0100000000";
                    else
                        ball_reg <= "0000000010";
                    end if;
                elsif current_state = PLAYING then
                    if dir = '0' and (ball_reg(1) = '1' or ball_reg(0) = '1') and btn_r = '1' then
                        ball_reg <= ball_reg(8 downto 0) & '0';
                    elsif dir = '1' and (ball_reg(9) = '1' or ball_reg(8) = '1') and btn_l = '1' then
                        ball_reg <= '0' & ball_reg(9 downto 1);
                    elsif (dir = '0' and ball_reg(0) = '1') or (dir = '0' and ball_reg(1) = '0' and ball_reg(0) = '0' and btn_r = '1') then
                        ball_reg <= "0000000010"; 
                    elsif (dir = '1' and ball_reg(9) = '1') or (dir = '1' and ball_reg(9) = '0' and ball_reg(8) = '0' and btn_l = '1') then
                        ball_reg <= "0100000000";
                    elsif dir = '0' then
                        ball_reg <= '0' & ball_reg(9 downto 1);
                    else
                        ball_reg <= ball_reg(8 downto 0) & '0';
                    end if;
                end if;
            end if;
        end if;
    end process;

    process(clk, rst)
    begin
        if rst = '1' then
            dir <= '0';
        elsif rising_edge(clk) then
            if slow_clk = '1' then
                if current_state = WAIT_SERVE then
                    if ball_reg(8) = '1' and btn_l = '1' then 
                        dir <= '0';
                    elsif ball_reg(1) = '1' and btn_r = '1' then 
                        dir <= '1';
                    end if;
                elsif current_state = PLAYING then
                    if dir = '0' and (ball_reg(1) = '1' or ball_reg(0) = '1') and btn_r = '1' then 
                        dir <= '1';
                    elsif dir = '1' and (ball_reg(9) = '1' or ball_reg(8) = '1') and btn_l = '1' then 
                        dir <= '0';
                    end if;
                end if;
            end if;
        end if;
    end process;

    process(clk, rst)
    begin
        if rst = '1' then
            score_l <= (others => '0');
        elsif rising_edge(clk) then
            if slow_clk = '1' then
                if current_state = PLAYING then
                    if dir = '0' and (ball_reg(1) = '1' or ball_reg(0) = '1') and btn_r = '1' then
                        score_l <= score_l;
                    elsif (dir = '0' and ball_reg(0) = '1') or (dir = '0' and ball_reg(1) = '0' and ball_reg(0) = '0' and btn_r = '1') then
                        score_l <= score_l + 1;
                    end if;
                end if;
            end if;
        end if;
    end process;

    process(clk, rst)
    begin
        if rst = '1' then
            score_r <= (others => '0');
        elsif rising_edge(clk) then
            if slow_clk = '1' then
                if current_state = PLAYING then
                    if dir = '1' and (ball_reg(9) = '1' or ball_reg(8) = '1') and btn_l = '1' then
                        score_r <= score_r;
                    elsif (dir = '1' and ball_reg(9) = '1') or (dir = '1' and ball_reg(9) = '0' and ball_reg(8) = '0' and btn_l = '1') then
                        score_r <= score_r + 1;
                    end if;
                end if;
            end if;
        end if;
    end process;

    process(clk, rst)
    begin
        if rst = '1' then
            delay_cnt <= 0;
        elsif rising_edge(clk) then
            if slow_clk = '1' then
                if current_state = SHOW_SCORE then
                    if delay_cnt < 10 then
                        delay_cnt <= delay_cnt + 1;
                    else
                        delay_cnt <= 0;
                    end if;
                else
                    delay_cnt <= 0;
                end if;
            end if;
        end if;
    end process;

    process(clk, rst)
    begin
        if rst = '1' then
            led_out <= (others => '0');
        elsif rising_edge(clk) then
            if current_state = SHOW_SCORE then
                led_out <= std_logic_vector(score_l) & std_logic_vector(score_r);
            else
                led_out <= ball_reg(8 downto 1);
            end if;
        end if;
    end process;

end Behavioral;
```

## FPGA板

https://github.com/user-attachments/assets/afa30fea-e095-4231-be9e-871f9e086881
