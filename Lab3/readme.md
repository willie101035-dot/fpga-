# PWM 呼吸燈

## 需求

- 使用 PWM 控制 LED 亮度，實現呼吸燈效果。
- 亮度由 0% 逐步增加至 100%，再逐步降低至 0%。
- 每 4 個 PWM 週期調整一次亮度，每次調整 1%。
- rst 為高準位時，LED 熄滅並重置計數器。

## 分析

- 系統時脈為 100 MHz，PWM 頻率約為 120 Hz。
- FSM 包含 LED_ON、LED_OFF 兩個狀態，分別控制 LED 亮與暗的時間。
- on_counter、off_counter 計算 PWM 高、低準位的持續時間。
- hold_counter 計數 0～3，每完成 4 個 PWM 週期更新 duty_level。
- direction 控制亮度增加或減少；到達 0% 或 100% 時反轉方向。
- pwm_top 呼叫 pwm_fsm，對外輸出 pwm_out。

## 使用腳位

| Signal | FPGA Pin | Description |
|---|---|---|
| clk | Y9 | 100 MHz 系統時脈 |
| rst | F22 | 系統重置 |
| pwm_out | T22 | PWM LED 輸出 |

腳位參考既有 PWM 專案 XDC；實際使用以本 Lab 的約束檔為準。

## 技術文件

### 架構圖
<img width="1774" height="887" alt="PWM 呼吸燈 VHDL 架構圖" src="https://github.com/user-attachments/assets/a9caa078-3d35-442f-b276-ef1c96e1e34a" />

### breakdown
<img width="1167" height="176" alt="image" src="https://github.com/user-attachments/assets/db39e38b-862e-4334-8e58-6f0d87506931" />

### FSM

``` mermaid
stateDiagram-v2
    [*] --> LED_OFF : rst = 1

    LED_OFF --> LED_OFF : OFF 計數未完成
    LED_OFF --> LED_OFF : 下一週期亮度為 0%
    LED_OFF --> LED_ON : OFF 計數完成且下一週期亮度大於 0%

    LED_ON --> LED_ON : ON 計數未完成
    LED_ON --> LED_ON : 100% 週期完成
    LED_ON --> LED_OFF : ON 計數完成且 OFF Time 大於 0
```
### AOV
```mermaid
flowchart LR
    A(["開始"]) --> B["初始化亮度為 0%"]
    B --> C["產生 PWM 訊號"]
    C --> D["每 4 個 PWM 週期<br/>亮度增加 1%"]
    D --> E["亮度到達 100%"]
    E --> F["反轉亮度增減方向"]
    F --> G["每 4 個 PWM 週期<br/>亮度減少 1%"]
    G --> H["亮度回到 0%"]
    H --> I(["循環結束"])
```
### tcpes
<img width="2760" height="286" alt="wavedrom" src="https://github.com/user-attachments/assets/db444011-b6ae-44b1-9109-b4a88be627bc" />

### pwm_top
```vhdl
library ieee;
use ieee.std_logic_1164.all;
use ieee.numeric_std.all;

entity pwm_top is
    port (
        clk     : in  std_logic;
        rst     : in  std_logic;
        pwm_out : out std_logic
    );
end entity pwm_top;

architecture rtl of pwm_top is

begin

    uut : entity work.pwm_fsm
        generic map (
            CLK_FREQ    => 100000000,
            DUTY_STEPS  => 100,
            HOLD_CYCLES => 4
        )
        port map (
            clk              => clk,
            rst              => rst,
            pwm_out          => pwm_out,
            on_counter_out   => open,
            off_counter_out  => open,
            hold_counter_out => open,
            duty_level_out   => open
        );

end architecture rtl;
```

### pwm_fsm
```vhdl
library ieee;
use ieee.std_logic_1164.all;
use ieee.numeric_std.all;

entity pwm_fsm is
    generic (
        CLK_FREQ    : positive := 100000000;
        DUTY_STEPS  : positive := 100;
        HOLD_CYCLES : positive := 4
    );
    port (
        clk              : in  std_logic;
        rst              : in  std_logic;
        pwm_out          : out std_logic;
        on_counter_out   : out natural;
        off_counter_out  : out natural;
        hold_counter_out : out natural range 0 to HOLD_CYCLES - 1;
        duty_level_out   : out natural range 0 to DUTY_STEPS
    );
end entity pwm_fsm;

architecture rtl of pwm_fsm is

    type state_type is (LED_ON, LED_OFF);

    constant PWM_PERIOD : positive :=
        CLK_FREQ / (30 * HOLD_CYCLES);

    signal state : state_type := LED_OFF;

    signal on_counter  : natural range 0 to PWM_PERIOD := 0;
    signal off_counter : natural range 0 to PWM_PERIOD := 0;

    signal hold_counter : natural range 0 to HOLD_CYCLES - 1 := 0;
    signal duty_level   : natural range 0 to DUTY_STEPS := 0;

    signal direction : std_logic := '1';

    signal on_time  : natural range 0 to PWM_PERIOD;
    signal off_time : natural range 0 to PWM_PERIOD;

    signal pwm_done : std_logic;

    signal next_duty_level : natural range 0 to DUTY_STEPS;

begin

    assert DUTY_STEPS >= 2 and PWM_PERIOD >= DUTY_STEPS
        report "Invalid generic values"
        severity failure;

    process(duty_level)
    begin
        on_time <= (PWM_PERIOD / DUTY_STEPS) * duty_level
                   + ((PWM_PERIOD mod DUTY_STEPS) * duty_level)
                   / DUTY_STEPS;
    end process;


    process(on_time)
    begin
        off_time <= PWM_PERIOD - on_time;
    end process;


    process(duty_level, direction)
    begin
        if direction = '1' then
            if duty_level < DUTY_STEPS then
                next_duty_level <= duty_level + 1;
            else
                next_duty_level <= duty_level - 1;
            end if;
        else
            if duty_level > 0 then
                next_duty_level <= duty_level - 1;
            else
                next_duty_level <= duty_level + 1;
            end if;
        end if;
    end process;


    process(state, on_time, off_time,
            on_counter, off_counter)
    begin
        pwm_done <= '0';

        case state is

            when LED_ON =>
                if off_time = 0 and on_time > 0 then
                    if on_counter = on_time - 1 then
                        pwm_done <= '1';
                    end if;
                end if;

            when LED_OFF =>
                if off_time > 0 then
                    if off_counter = off_time - 1 then
                        pwm_done <= '1';
                    end if;
                end if;

        end case;
    end process;


    process(clk, rst)
    begin
        if rst = '1' then
            state <= LED_OFF;

        elsif rising_edge(clk) then

            case state is

                when LED_ON =>

                    if on_time = 0 then
                        state <= LED_OFF;

                    elsif on_counter = on_time - 1 then

                        if off_time > 0 then
                            state <= LED_OFF;

                        else

                            if hold_counter = HOLD_CYCLES - 1 then

                                if next_duty_level = 0 then
                                    state <= LED_OFF;
                                else
                                    state <= LED_ON;
                                end if;

                            else
                                state <= LED_ON;
                            end if;

                        end if;

                    end if;

                when LED_OFF =>

                    if off_time = 0 then
                        state <= LED_ON;

                    elsif off_counter = off_time - 1 then

                        if hold_counter = HOLD_CYCLES - 1 then

                            if next_duty_level = 0 then
                                state <= LED_OFF;
                            else
                                state <= LED_ON;
                            end if;

                        else

                            if duty_level = 0 then
                                state <= LED_OFF;
                            else
                                state <= LED_ON;
                            end if;

                        end if;

                    end if;

            end case;

        end if;
    end process;


    process(clk, rst)
    begin
        if rst = '1' then
            on_counter <= 0;

        elsif rising_edge(clk) then

            if state = LED_ON and on_time > 0 then

                if on_counter = on_time - 1 then
                    on_counter <= 0;
                else
                    on_counter <= on_counter + 1;
                end if;

            else
                on_counter <= 0;
            end if;

        end if;
    end process;


    process(clk, rst)
    begin
        if rst = '1' then
            off_counter <= 0;

        elsif rising_edge(clk) then

            if state = LED_OFF and off_time > 0 then

                if off_counter = off_time - 1 then
                    off_counter <= 0;
                else
                    off_counter <= off_counter + 1;
                end if;

            else
                off_counter <= 0;
            end if;

        end if;
    end process;


    process(clk, rst)
    begin
        if rst = '1' then
            hold_counter <= 0;

        elsif rising_edge(clk) then

            if pwm_done = '1' then

                if hold_counter = HOLD_CYCLES - 1 then
                    hold_counter <= 0;
                else
                    hold_counter <= hold_counter + 1;
                end if;

            end if;

        end if;
    end process;


    process(clk, rst)
    begin
        if rst = '1' then
            duty_level <= 0;

        elsif rising_edge(clk) then

            if pwm_done = '1' and
               hold_counter = HOLD_CYCLES - 1 then

                duty_level <= next_duty_level;

            end if;

        end if;
    end process;


    process(clk, rst)
    begin
        if rst = '1' then
            direction <= '1';

        elsif rising_edge(clk) then

            if pwm_done = '1' and
               hold_counter = HOLD_CYCLES - 1 then

                if duty_level = DUTY_STEPS then
                    direction <= '0';

                elsif duty_level = 0 then
                    direction <= '1';

                end if;

            end if;

        end if;
    end process;


    process(rst, state, on_time)
    begin
        if rst = '1' then
            pwm_out <= '0';

        elsif state = LED_ON and on_time > 0 then
            pwm_out <= '1';

        else
            pwm_out <= '0';
        end if;
    end process;


    process(on_counter)
    begin
        on_counter_out <= on_counter;
    end process;


    process(off_counter)
    begin
        off_counter_out <= off_counter;
    end process;


    process(hold_counter)
    begin
        hold_counter_out <= hold_counter;
    end process;


    process(duty_level)
    begin
        duty_level_out <= duty_level;
    end process;

end architecture rtl;
```
## FPGA板
https://github.com/user-attachments/assets/a7b5c4d1-14c0-4275-a67d-6474dd74c113
