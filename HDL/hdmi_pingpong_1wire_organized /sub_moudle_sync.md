``` Vhdl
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
    p_h_count : process(clk_25MHz, rst)
    begin
        if rst = '1' then
            h_count <= 0;
        elsif rising_edge(clk_25MHz) then
            if h_count = 799 then
                h_count <= 0;
            else
                h_count <= h_count + 1;
            end if;
        end if;
    end process;

    p_v_count : process(clk_25MHz, rst)
    begin
        if rst = '1' then
            v_count <= 0;
        elsif rising_edge(clk_25MHz) then
            if h_count = 799 then
                if v_count = 524 then
                    v_count <= 0;
                else
                    v_count <= v_count + 1;
                end if;
            end if;
        end if;
    end process;

    hsync <= '0' when h_count >= 656 and h_count < 752 else '1';
    vsync <= '0' when v_count >= 490 and v_count < 492 else '1';
    disp_en_internal <= '1' when h_count < 640 and v_count < 480
                                 and rst = '0' else '0';

    pixel_x <= h_count;
    pixel_y <= v_count;
end architecture;
```
