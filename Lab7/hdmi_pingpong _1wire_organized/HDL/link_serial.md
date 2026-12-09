``` vhdl
library IEEE;
use IEEE.STD_LOGIC_1164.ALL;

entity uart_packet is
    generic (
        CLKS_PER_BIT : positive := 504
    );
    port (
        clk        : in  std_logic;
        rst        : in  std_logic;

        tx_start   : in  std_logic;
        tx_payload : in  std_logic_vector(55 downto 0);
        tx_pin     : out std_logic;
        tx_busy    : out std_logic;

        rx_pin     : in  std_logic;
        rx_payload : out std_logic_vector(55 downto 0);
        rx_valid   : out std_logic
    );
end entity uart_packet;

architecture RTL of uart_packet is

    constant HEADER        : std_logic_vector(7 downto 0) := x"A5";
    constant BYTE_COUNT    : positive := 9;
    constant UART_BITS     : positive := BYTE_COUNT * 10;
    constant HALF_BIT      : positive := (CLKS_PER_BIT + 1) / 2;
    constant RX_GAP_LIMIT  : positive := 30 * CLKS_PER_BIT;

    subtype payload_t is std_logic_vector(55 downto 0);
    subtype uart_frame_t is std_logic_vector(UART_BITS - 1 downto 0);

    function checksum(payload : payload_t) return std_logic_vector is
        variable result : std_logic_vector(7 downto 0) := HEADER;
    begin
        for i in 0 to 6 loop
            result := result xor payload(i * 8 + 7 downto i * 8);
        end loop;

        return result;
    end function;

    function encode_packet(payload : payload_t) return uart_frame_t is
        variable packet : std_logic_vector(71 downto 0);
        variable frame  : uart_frame_t;
    begin
        -- Byte order on the wire: header, payload LSB byte first, checksum.
        packet := checksum(payload) & payload & HEADER;

        for i in 0 to BYTE_COUNT - 1 loop
            -- Each byte is shifted out from bit 0: start, data, stop.
            frame(i * 10 + 9 downto i * 10) :=
                '1' & packet(i * 8 + 7 downto i * 8) & '0';
        end loop;

        return frame;
    end function;

    signal tx_shift     : uart_frame_t;
    signal tx_active    : std_logic;
    signal tx_begin     : std_logic;
    signal tx_bit_done  : std_logic;
    signal tx_div       : integer range 0 to CLKS_PER_BIT - 1;
    signal tx_bit_index : integer range 0 to UART_BITS - 1;

    type rx_state_t is (IDLE, START_BIT, DATA_BITS, STOP_BIT);

    signal rx_state      : rx_state_t;
    signal rx_meta       : std_logic;
    signal rx_sync       : std_logic;
    signal rx_prev       : std_logic;
    signal rx_falling    : std_logic;
    signal rx_sample     : std_logic;
    signal rx_data_bit   : std_logic;
    signal rx_stop_bit   : std_logic;
    signal rx_byte_ok    : std_logic;
    signal rx_packet_ok  : std_logic;
    signal rx_div        : integer range 0 to CLKS_PER_BIT - 1;
    signal rx_bit_index  : integer range 0 to 7;
    signal rx_byte       : std_logic_vector(7 downto 0);
    signal rx_byte_index : integer range 0 to 8;
    signal rx_buffer     : payload_t;
    signal rx_gap        : integer range 0 to RX_GAP_LIMIT;

    attribute ASYNC_REG : string;
    attribute ASYNC_REG of rx_meta : signal is "TRUE";
    attribute ASYNC_REG of rx_sync : signal is "TRUE";

begin

    --------------------------------------------------------------------
    -- TX
    --------------------------------------------------------------------

    tx_pin  <= tx_shift(0) when tx_active = '1' else '1';
    tx_busy <= tx_active;

    tx_begin <= '1' when tx_start = '1' and tx_active = '0' else '0';

    tx_bit_done <= '1' when tx_active = '1' and
                            tx_div = CLKS_PER_BIT - 1 else '0';

    p_tx_active : process(clk, rst)
    begin
        if rst = '1' then
            tx_active <= '0';
        elsif rising_edge(clk) then
            if tx_begin = '1' then
                tx_active <= '1';
            elsif tx_bit_done = '1' and tx_bit_index = UART_BITS - 1 then
                tx_active <= '0';
            end if;
        end if;
    end process;

    p_tx_div : process(clk, rst)
    begin
        if rst = '1' then
            tx_div <= 0;
        elsif rising_edge(clk) then
            if tx_active = '0' or tx_bit_done = '1' then
                tx_div <= 0;
            else
                tx_div <= tx_div + 1;
            end if;
        end if;
    end process;

    p_tx_bit_index : process(clk, rst)
    begin
        if rst = '1' then
            tx_bit_index <= 0;
        elsif rising_edge(clk) then
            if tx_begin = '1' then
                tx_bit_index <= 0;
            elsif tx_bit_done = '1' and tx_bit_index < UART_BITS - 1 then
                tx_bit_index <= tx_bit_index + 1;
            end if;
        end if;
    end process;

    p_transmit_bits : process(clk, rst)
    begin
        if rst = '1' then
            tx_shift <= (others => '1');
        elsif rising_edge(clk) then
            if tx_begin = '1' then
                tx_shift <= encode_packet(tx_payload);
            elsif tx_bit_done = '1' then
                tx_shift <= '1' & tx_shift(UART_BITS - 1 downto 1);
            end if;
        end if;
    end process;

    --------------------------------------------------------------------
    -- RX input synchronization
    --------------------------------------------------------------------

    p_rx_meta : process(clk, rst)
    begin
        if rst = '1' then
            rx_meta <= '1';
        elsif rising_edge(clk) then
            rx_meta <= to_X01(rx_pin);
        end if;
    end process;

    p_rx_sync : process(clk, rst)
    begin
        if rst = '1' then
            rx_sync <= '1';
        elsif rising_edge(clk) then
            rx_sync <= rx_meta;
        end if;
    end process;

    p_rx_prev : process(clk, rst)
    begin
        if rst = '1' then
            rx_prev <= '1';
        elsif rising_edge(clk) then
            rx_prev <= rx_sync;
        end if;
    end process;

    rx_falling <= '1' when rx_prev = '1' and rx_sync = '0' else '0';
    rx_sample  <= '1' when rx_div = 0 else '0';

    rx_data_bit <= '1' when rx_state = DATA_BITS and
                            rx_sample = '1' else '0';

    rx_stop_bit <= '1' when rx_state = STOP_BIT and
                            rx_sample = '1' else '0';

    rx_byte_ok <= '1' when rx_stop_bit = '1' and rx_sync = '1' else '0';

    rx_packet_ok <= '1' when rx_byte_ok = '1' and
                             rx_byte_index = 8 and
                             rx_byte = checksum(rx_buffer) else '0';

    --------------------------------------------------------------------
    -- RX UART byte
    --------------------------------------------------------------------

    p_rx_state : process(clk, rst)
    begin
        if rst = '1' then
            rx_state <= IDLE;
        elsif rising_edge(clk) then
            case rx_state is
                when IDLE =>
                    if rx_falling = '1' then
                        rx_state <= START_BIT;
                    end if;

                when START_BIT =>
                    if rx_sample = '1' then
                        if rx_sync = '0' then
                            rx_state <= DATA_BITS;
                        else
                            rx_state <= IDLE;
                        end if;
                    end if;

                when DATA_BITS =>
                    if rx_data_bit = '1' and rx_bit_index = 7 then
                        rx_state <= STOP_BIT;
                    end if;

                when STOP_BIT =>
                    if rx_stop_bit = '1' then
                        rx_state <= IDLE;
                    end if;
            end case;
        end if;
    end process;

    p_rx_div : process(clk, rst)
    begin
        if rst = '1' then
            rx_div <= 0;
        elsif rising_edge(clk) then
            if rx_state = IDLE then
                if rx_falling = '1' then
                    rx_div <= HALF_BIT - 1;
                end if;
            elsif rx_div > 0 then
                rx_div <= rx_div - 1;
            elsif (rx_state = START_BIT and rx_sync = '0') or
                   rx_state = DATA_BITS then
                rx_div <= CLKS_PER_BIT - 1;
            end if;
        end if;
    end process;

    p_rx_bit_index : process(clk, rst)
    begin
        if rst = '1' then
            rx_bit_index <= 0;
        elsif rising_edge(clk) then
            if rx_state = START_BIT and rx_sample = '1' then
                rx_bit_index <= 0;
            elsif rx_data_bit = '1' and rx_bit_index < 7 then
                rx_bit_index <= rx_bit_index + 1;
            end if;
        end if;
    end process;

    p_receive_bits : process(clk, rst)
    begin
        if rst = '1' then
            rx_byte <= (others => '0');
        elsif rising_edge(clk) then
            if rx_data_bit = '1' then
                rx_byte(rx_bit_index) <= rx_sync;
            end if;
        end if;
    end process;

    --------------------------------------------------------------------
    -- RX packet assembly
    --------------------------------------------------------------------

    p_rx_gap : process(clk, rst)
    begin
        if rst = '1' then
            rx_gap <= RX_GAP_LIMIT;
        elsif rising_edge(clk) then
            if rx_byte_ok = '1' then
                rx_gap <= 0;
            elsif rx_gap < RX_GAP_LIMIT then
                rx_gap <= rx_gap + 1;
            end if;
        end if;
    end process;

    p_rx_byte_index : process(clk, rst)
    begin
        if rst = '1' then
            rx_byte_index <= 0;
        elsif rising_edge(clk) then
            if rx_stop_bit = '1' then
                if rx_byte_ok = '0' then
                    rx_byte_index <= 0;
                elsif rx_byte_index = 0 then
                    if rx_byte = HEADER then
                        rx_byte_index <= 1;
                    end if;
                elsif rx_byte_index < 8 then
                    rx_byte_index <= rx_byte_index + 1;
                else
                    rx_byte_index <= 0;
                end if;
            elsif rx_gap = RX_GAP_LIMIT then
                rx_byte_index <= 0;
            end if;
        end if;
    end process;

    p_rx_buffer : process(clk, rst)
    begin
        if rst = '1' then
            rx_buffer <= (others => '0');
        elsif rising_edge(clk) then
            if rx_byte_ok = '1' and
               rx_byte_index >= 1 and rx_byte_index <= 7 then
                -- After seven bytes, the first byte is in bits 7:0.
                rx_buffer <= rx_byte & rx_buffer(55 downto 8);
            end if;
        end if;
    end process;

    p_rx_payload : process(clk, rst)
    begin
        if rst = '1' then
            rx_payload <= (others => '0');
        elsif rising_edge(clk) then
            if rx_packet_ok = '1' then
                rx_payload <= rx_buffer;
            end if;
        end if;
    end process;

    p_rx_valid : process(clk, rst)
    begin
        if rst = '1' then
            rx_valid <= '0';
        elsif rising_edge(clk) then
            rx_valid <= rx_packet_ok;
        end if;
    end process;

end architecture RTL;


library IEEE;
use IEEE.STD_LOGIC_1164.ALL;

entity link_serial is
    generic (
        CLKS_PER_BIT : positive := 504
    );
    port (
        clk         : in    std_logic;
        rst         : in    std_logic;
        role_slave  : in    std_logic;
        frame_start : in    std_logic;
        tx_payload  : in    std_logic_vector(55 downto 0);
        link_io     : inout std_logic;
        rx_payload  : out   std_logic_vector(55 downto 0);
        rx_valid    : out   std_logic
    );
end entity link_serial;

architecture Half_Duplex of link_serial is

    constant REPLY_GUARD : positive := 12 * CLKS_PER_BIT;

    signal uart_tx       : std_logic;
    signal busy          : std_logic;
    signal send          : std_logic;
    signal received      : std_logic;
    signal peer_data     : std_logic_vector(55 downto 0);
    signal accept_packet : std_logic;
    signal previous_role : std_logic;
    signal role_stable   : std_logic;
    signal bus_idle      : std_logic;
    signal wait_reply    : integer range 0 to REPLY_GUARD;

begin

    -- Open drain: drive low for a zero, release the line otherwise.
    link_io <= '0' when busy = '1' and uart_tx = '0' and rst = '0'
               else 'Z';

    role_stable <= '1' when previous_role = role_slave else '0';
    bus_idle    <= '1' when to_X01(link_io) = '1' else '0';

    -- The role bit filters local echoes. Bits 1:0 are reserved.
    accept_packet <= '1' when role_stable = '1' and
                              received = '1' and busy = '0' and
                              peer_data(55) /= role_slave and
                              peer_data(1 downto 0) = "00"
                     else '0';

    u_uart : entity work.uart_packet
        generic map (
            CLKS_PER_BIT => CLKS_PER_BIT
        )
        port map (
            clk        => clk,
            rst        => rst,
            tx_start   => send,
            tx_payload => tx_payload,
            tx_pin     => uart_tx,
            tx_busy    => busy,
            rx_pin     => link_io,
            rx_payload => peer_data,
            rx_valid   => received
        );

    p_previous_role : process(clk, rst)
    begin
        if rst = '1' then
            previous_role <= '0';
        elsif rising_edge(clk) then
            previous_role <= role_slave;
        end if;
    end process;

    p_wait_reply : process(clk, rst)
    begin
        if rst = '1' then
            wait_reply <= 0;
        elsif rising_edge(clk) then
            if role_stable = '0' then
                wait_reply <= 0;
            elsif accept_packet = '1' and role_slave = '1' then
                wait_reply <= REPLY_GUARD;
            elsif wait_reply > 0 then
                wait_reply <= wait_reply - 1;
            end if;
        end if;
    end process;

    p_schedule_transfer : process(clk, rst)
    begin
        if rst = '1' then
            send <= '0';
        elsif rising_edge(clk) then
            send <= '0';

            if role_stable = '1' and busy = '0' and bus_idle = '1' then
                if role_slave = '0' and frame_start = '1' then
                    send <= '1';
                elsif role_slave = '1' and wait_reply = 1 and
                      accept_packet = '0' then
                    send <= '1';
                end if;
            end if;
        end if;
    end process;

    p_link_rx_payload : process(clk, rst)
    begin
        if rst = '1' then
            rx_payload <= (others => '0');
        elsif rising_edge(clk) then
            if accept_packet = '1' then
                rx_payload <= peer_data;
            end if;
        end if;
    end process;

    p_link_rx_valid : process(clk, rst)
    begin
        if rst = '1' then
            rx_valid <= '0';
        elsif rising_edge(clk) then
            rx_valid <= accept_packet;
        end if;
    end process;

end architecture Half_Duplex;
```
