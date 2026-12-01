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
    signal local_state, remote_state : std_logic_vector(50 downto 0) := (others => '0');
    signal tx_data, rx_data : std_logic_vector(55 downto 0);
    signal tx_start, rx_valid, link_ok : std_logic;
    signal peer_packet, peer_state_ok, frame_tick : std_logic;
    signal age : integer range 0 to 8 := 8;

    function valid_state(s : std_logic_vector(50 downto 0)) return boolean is
    begin
        return unsigned(s(50 downto 42)) <= 420 and
               unsigned(s(41 downto 33)) <= 420 and
               unsigned(s(32 downto 23)) <= 632 and
               unsigned(s(22 downto 14)) <= 472 and
               unsigned(s(13 downto 7)) <= 99 and
               unsigned(s(6 downto 0)) <= 99;
    end function;

    function palette(color : std_logic_vector(11 downto 0))
        return std_logic_vector is
    begin
        case color is
            when x"F00" => return x"515AF0";
            when x"00F" => return x"29F06E";
            when x"FF0" => return x"D21092";
            when x"FFF" => return x"EB8080";
            when others => return x"108080";
        end case;
    end function;
begin
    -- 100 MHz * 31.5 / 5 / 25 = 25.2 MHz.
    u_mmcm : MMCME2_BASE
        generic map (
            CLKIN1_PERIOD    => 10.0,
            DIVCLK_DIVIDE    => 5,
            CLKFBOUT_MULT_F  => 31.5,
            CLKOUT0_DIVIDE_F => 25.0
        )
        port map (
            CLKIN1   => clk,         CLKFBIN  => fb,
            CLKFBOUT => fb_raw,      CLKOUT0  => clk_pix_raw,
            LOCKED   => locked,      PWRDWN   => '0',
            RST      => rst,         CLKFBOUTB => open,
            CLKOUT0B => open,        CLKOUT1  => open,
            CLKOUT1B => open,        CLKOUT2  => open,
            CLKOUT2B => open,        CLKOUT3  => open,
            CLKOUT3B => open,        CLKOUT4  => open,
            CLKOUT5  => open,        CLKOUT6  => open
        );

    u_fb : BUFG port map (I => fb_raw, O => fb);
    u_pix : BUFG port map (I => clk_pix_raw, O => clk_pix);

    video_rst <= rst or not locked;

    p_reset_meta : process(clk_pix, video_rst)
    begin
        if video_rst = '1' then
            reset_meta <= '1';
        elsif rising_edge(clk_pix) then
            reset_meta <= '0';
        end if;
    end process;

    p_reset_sync : process(clk_pix, video_rst)
    begin
        if video_rst = '1' then
            reset_sync <= '1';
        elsif rising_edge(clk_pix) then
            reset_sync <= reset_meta;
        end if;
    end process;

    u_sync : entity work.sub_moudle_sync
        port map (
            clk_25MHz        => clk_pix,
            rst              => reset_sync,
            hsync            => hs,
            vsync            => vs,
            disp_en_internal => de,
            pixel_x          => x,
            pixel_y          => y
        );

    u_game : entity work.sub_moudle_game
        port map (
            clk_25MHz        => clk_pix,
            rst              => reset_sync,
            disp_en_internal => de,
            pixel_x          => x,
            pixel_y          => y,
            btn_p1_up        => local_btn(1),
            btn_p1_down      => local_btn(0),
            btn_p2_up        => remote_btn(1),
            btn_p2_down      => remote_btn(0),
            role_slave       => role_slave,
            link_ok          => link_ok,
            remote_state     => remote_state,
            game_state       => local_state,
            rgb              => rgb,
            score_p1         => open,
            score_p2         => open
        );

    frame_tick <= '1' when x = 0 and y = 480 else '0';
    tx_start <= '1' when x = 8 and y = 480 and reset_sync = '0' else '0';
    tx_data <= role_slave & local_btn & local_state & "00";

    peer_packet <= '1' when rx_valid = '1' and rx_data(55) /= role_slave
                            and rx_data(1 downto 0) = "00" else '0';

    peer_state_ok <= '1' when peer_packet = '1' and role_slave = '1'
                              and valid_state(rx_data(52 downto 2)) else '0';

    link_ok <= '1' when age < 8 else '0';
    link_led <= link_ok;

    u_link : entity work.link_serial
        generic map (CLKS_PER_BIT => 504)
        port map (
            clk         => clk_pix,
            rst         => reset_sync,
            role_slave  => role_slave,
            frame_start => tx_start,
            tx_payload  => tx_data,
            link_io     => link_io,
            rx_payload  => rx_data,
            rx_valid    => rx_valid
        );

    p_role_meta : process(clk_pix, reset_sync)
    begin
        if reset_sync = '1' then
            role_meta <= '0';
        elsif rising_edge(clk_pix) then
            role_meta <= role_sel;
        end if;
    end process;

    p_role_slave : process(clk_pix, reset_sync)
    begin
        if reset_sync = '1' then
            role_slave <= '0';
        elsif rising_edge(clk_pix) then
            role_slave <= role_meta;
        end if;
    end process;

    p_role_prev : process(clk_pix, reset_sync)
    begin
        if reset_sync = '1' then
            role_prev <= '0';
        elsif rising_edge(clk_pix) then
            role_prev <= role_slave;
        end if;
    end process;

    p_local_meta : process(clk_pix, reset_sync)
    begin
        if reset_sync = '1' then
            local_meta <= "00";
        elsif rising_edge(clk_pix) then
            local_meta <= btn_up & btn_down;
        end if;
    end process;

    p_local_btn : process(clk_pix, reset_sync)
    begin
        if reset_sync = '1' then
            local_btn <= "00";
        elsif rising_edge(clk_pix) then
            local_btn <= local_meta;
        end if;
    end process;

    p_remote_btn : process(clk_pix, reset_sync)
    begin
        if reset_sync = '1' then
            remote_btn <= "00";
        elsif rising_edge(clk_pix) then
            if role_slave /= role_prev then
                remote_btn <= "00";
            elsif peer_packet = '1' and role_slave = '0' then
                remote_btn <= rx_data(54 downto 53);
            elsif peer_packet = '0' and frame_tick = '1' and age >= 7 then
                remote_btn <= "00";
            end if;
        end if;
    end process;

    p_remote_state : process(clk_pix, reset_sync)
    begin
        if reset_sync = '1' then
            remote_state <= (others => '0');
        elsif rising_edge(clk_pix) then
            if role_slave = role_prev and peer_state_ok = '1' then
                remote_state <= rx_data(52 downto 2);
            end if;
        end if;
    end process;

    p_age : process(clk_pix, reset_sync)
    begin
        if reset_sync = '1' then
            age <= 8;
        elsif rising_edge(clk_pix) then
            if role_slave /= role_prev then
                age <= 8;
            elsif peer_packet = '1' then
                if role_slave = '0' or peer_state_ok = '1' then
                    age <= 0;
                end if;
            elsif frame_tick = '1' and age < 8 then
                age <= age + 1;
            end if;
        end if;
    end process;

    u_init : entity work.adv7511_init
        port map (
            clk       => clk,
            rst       => rst,
            scl       => hdmi_scl,
            sda       => hdmi_sda,
            init_done => hdmi_ready
        );

    u_hdmi_clk : ODDR
        generic map (DDR_CLK_EDGE => "SAME_EDGE")
        port map (
            C  => clk_pix, CE => '1',
            D1 => '1',     D2 => '0',
            Q  => hdmi_clk, R => '0', S => '0'
        );

    p_hdmi_hsync : process(clk_pix)
    begin
        if falling_edge(clk_pix) then
            hdmi_hsync <= hs;
        end if;
    end process;

    p_hdmi_vsync : process(clk_pix)
    begin
        if falling_edge(clk_pix) then
            hdmi_vsync <= vs;
        end if;
    end process;

    p_hdmi_data : process(clk_pix)
        variable ycbcr  : std_logic_vector(23 downto 0);
        variable chroma : std_logic_vector(7 downto 0);
    begin
        if falling_edge(clk_pix) then
            ycbcr := palette(rgb);

            if x mod 2 = 0 then
                chroma := ycbcr(15 downto 8);
            else
                chroma := ycbcr(7 downto 0);
            end if;

            hdmi_d <= x"00" & chroma & ycbcr(23 downto 16);
        end if;
    end process;
end architecture;
```

