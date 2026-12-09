``` Vhdl
library IEEE;
use IEEE.STD_LOGIC_1164.ALL;

entity adv7511_init is
    port (
        clk, rst : in std_logic;
        scl, sda : inout std_logic;
        init_done : out std_logic
    );
end entity;

architecture Behavioral of adv7511_init is
    type rom_t is array(natural range <>) of std_logic_vector(15 downto 0);

    constant REGS : rom_t := (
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

    type state_t is (
        WAIT_POWER, START_A, START_B,
        BIT_LOW, BIT_RISE, BIT_HIGH, BIT_FALL,
        ACK_LOW, ACK_RISE, ACK_HIGH, ACK_FALL,
        STOP_LOW, STOP_RISE, STOP_HIGH, NEXT_REG, FINISH
    );

    type i2c_values_t is record
        state      : state_t;
        power_wait : integer range 0 to 3999;
        idx        : integer range 0 to REGS'high;
        byte_idx   : integer range 0 to 2;
        bit_idx    : integer range 0 to 7;
        data_byte  : std_logic_vector(7 downto 0);
        addr       : std_logic_vector(7 downto 0);
        scl_low    : std_logic;
        sda_low    : std_logic;
        failed     : std_logic;
    end record;

    signal state : state_t := WAIT_POWER;
    signal divider : integer range 0 to 249 := 0;
    signal power_wait : integer range 0 to 3999 := 0;
    signal idx : integer range 0 to REGS'high := 0;
    signal byte_idx : integer range 0 to 2 := 0;
    signal bit_idx : integer range 0 to 7 := 7;
    signal data_byte : std_logic_vector(7 downto 0) := x"72";
    signal addr : std_logic_vector(7 downto 0) := x"72";
    signal scl_low, sda_low, failed : std_logic := '0';
    signal tick : std_logic;
    signal next_i2c : i2c_values_t;
begin
    scl <= '0' when scl_low = '1' else 'Z';
    sda <= '0' when sda_low = '1' else 'Z';
    init_done <= '1' when state = FINISH else '0';
    tick <= '1' when divider = 249 else '0';

    p_divider : process(clk, rst)
    begin
        if rst = '1' then
            divider <= 0;
        elsif rising_edge(clk) then
            if divider = 249 then
                divider <= 0;
            else
                divider <= divider + 1;
            end if;
        end if;
    end process;

    p_calculate_i2c : process(state, power_wait, idx, byte_idx, bit_idx,
                              data_byte, addr, scl_low, sda_low, failed, scl, sda)
        variable result : i2c_values_t;
    begin
        result := (state, power_wait, idx, byte_idx, bit_idx,
                   data_byte, addr, scl_low, sda_low, failed);

        case state is
            when WAIT_POWER =>
                result.scl_low := '0';
                result.sda_low := '0';
                if power_wait = 3999 then
                    result.power_wait := 0;
                    result.state := START_A;
                else
                    result.power_wait := power_wait + 1;
                end if;

            when START_A =>
                result.scl_low := '0';
                result.sda_low := '0';
                result.byte_idx := 0;
                result.bit_idx := 7;
                result.data_byte := addr;
                result.failed := '0';
                result.state := START_B;

            when START_B =>
                result.sda_low := '1';
                result.state := BIT_LOW;

            when BIT_LOW =>
                result.scl_low := '1';
                result.sda_low := not data_byte(bit_idx);
                result.state := BIT_RISE;

            when BIT_RISE =>
                result.scl_low := '0';
                result.state := BIT_HIGH;

            when BIT_HIGH =>
                if to_X01(scl) = '1' then
                    result.state := BIT_FALL;
                end if;

            when BIT_FALL =>
                result.scl_low := '1';
                if bit_idx = 0 then
                    result.state := ACK_LOW;
                else
                    result.bit_idx := bit_idx - 1;
                    result.state := BIT_LOW;
                end if;

            when ACK_LOW =>
                result.scl_low := '1';
                result.sda_low := '0';
                result.state := ACK_RISE;

            when ACK_RISE =>
                result.scl_low := '0';
                result.state := ACK_HIGH;

            when ACK_HIGH =>
                if to_X01(scl) = '1' then
                    if to_X01(sda) /= '0' then
                        result.failed := '1';
                    end if;
                    result.state := ACK_FALL;
                end if;

            when ACK_FALL =>
                result.scl_low := '1';
                if failed = '1' or byte_idx = 2 then
                    result.state := STOP_LOW;
                else
                    if byte_idx = 0 then
                        result.data_byte := REGS(idx)(15 downto 8);
                    else
                        result.data_byte := REGS(idx)(7 downto 0);
                    end if;
                    result.byte_idx := byte_idx + 1;
                    result.bit_idx := 7;
                    result.state := BIT_LOW;
                end if;

            when STOP_LOW =>
                result.scl_low := '1';
                result.sda_low := '1';
                result.state := STOP_RISE;

            when STOP_RISE =>
                result.scl_low := '0';
                result.state := STOP_HIGH;

            when STOP_HIGH =>
                if to_X01(scl) = '1' then
                    result.sda_low := '0';
                    result.state := NEXT_REG;
                end if;

            when NEXT_REG =>
                if failed = '1' then
                    if byte_idx = 0 then
                        if addr = x"72" then
                            result.addr := x"7A";
                        else
                            result.addr := x"72";
                        end if;
                    end if;
                    result.idx := 0;
                    result.power_wait := 0;
                    result.state := WAIT_POWER;
                elsif idx = REGS'high then
                    result.state := FINISH;
                else
                    result.idx := idx + 1;
                    result.state := START_A;
                end if;

            when FINISH =>
                result.scl_low := '0';
                result.sda_low := '0';
        end case;

        next_i2c <= result;
    end process;

    p_state : process(clk, rst)
    begin
        if rst = '1' then
            state <= WAIT_POWER;
        elsif rising_edge(clk) then
            if tick = '1' then
                state <= next_i2c.state;
            end if;
        end if;
    end process;

    p_power_wait : process(clk, rst)
    begin
        if rst = '1' then
            power_wait <= 0;
        elsif rising_edge(clk) then
            if tick = '1' then
                power_wait <= next_i2c.power_wait;
            end if;
        end if;
    end process;

    p_idx : process(clk, rst)
    begin
        if rst = '1' then
            idx <= 0;
        elsif rising_edge(clk) then
            if tick = '1' then
                idx <= next_i2c.idx;
            end if;
        end if;
    end process;

    p_byte_idx : process(clk, rst)
    begin
        if rst = '1' then
            byte_idx <= 0;
        elsif rising_edge(clk) then
            if tick = '1' then
                byte_idx <= next_i2c.byte_idx;
            end if;
        end if;
    end process;

    p_bit_idx : process(clk, rst)
    begin
        if rst = '1' then
            bit_idx <= 7;
        elsif rising_edge(clk) then
            if tick = '1' then
                bit_idx <= next_i2c.bit_idx;
            end if;
        end if;
    end process;

    p_data_byte : process(clk, rst)
    begin
        if rst = '1' then
            data_byte <= x"72";
        elsif rising_edge(clk) then
            if tick = '1' then
                data_byte <= next_i2c.data_byte;
            end if;
        end if;
    end process;

    p_addr : process(clk, rst)
    begin
        if rst = '1' then
            addr <= x"72";
        elsif rising_edge(clk) then
            if tick = '1' then
                addr <= next_i2c.addr;
            end if;
        end if;
    end process;

    p_scl_low : process(clk, rst)
    begin
        if rst = '1' then
            scl_low <= '0';
        elsif rising_edge(clk) then
            if tick = '1' then
                scl_low <= next_i2c.scl_low;
            end if;
        end if;
    end process;

    p_sda_low : process(clk, rst)
    begin
        if rst = '1' then
            sda_low <= '0';
        elsif rising_edge(clk) then
            if tick = '1' then
                sda_low <= next_i2c.sda_low;
            end if;
        end if;
    end process;

    p_failed : process(clk, rst)
    begin
        if rst = '1' then
            failed <= '0';
        elsif rising_edge(clk) then
            if tick = '1' then
                failed <= next_i2c.failed;
            end if;
        end if;
    end process;
end architecture;
```
