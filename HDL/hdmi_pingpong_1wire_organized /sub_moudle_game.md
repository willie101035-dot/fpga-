``` Vhdl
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
    constant MAX_X     : integer := 640;
    constant MAX_Y     : integer := 480;
    constant PADDLE_W  : integer := 10;
    constant PADDLE_H  : integer := 60;
    constant BALL_SIZE : integer := 8;
    constant P1_X      : integer := 20;
    constant P2_X      : integer := 610;

    type game_values_t is record
        p1_y, p2_y : integer range 0 to 420;
        x          : integer range 0 to 632;
        y          : integer range 0 to 472;
        dx, dy     : integer range -2 to 2;
        score1     : integer range 0 to 99;
        score2     : integer range 0 to 99;
    end record;

    signal p1_y, p2_y : integer range 0 to 420 := 210;
    signal ball_x : integer range 0 to 632 := 316;
    signal ball_y : integer range 0 to 472 := 236;
    signal ball_dx, ball_dy : integer range -2 to 2 := 2;
    signal score1, score2 : integer range 0 to 99 := 0;
    signal btn_meta, btn_sync : std_logic_vector(3 downto 0) := "0000";
    signal next_game : game_values_t;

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
            (d(6) = '1' and x >= 4 and x < 20 and y < 4) or
            (d(5) = '1' and x >= 20 and y >= 4 and y < 18) or
            (d(4) = '1' and x >= 20 and y >= 22 and y < 36) or
            (d(3) = '1' and x >= 4 and x < 20 and y >= 36) or
            (d(2) = '1' and x < 4 and y >= 22 and y < 36) or
            (d(1) = '1' and x < 4 and y >= 4 and y < 18) or
            (d(0) = '1' and x >= 4 and x < 20 and y >= 18 and y < 22);
    end function;

    function move_paddle(position : integer;
                         up_key, down_key : std_logic) return integer is
    begin
        if up_key = '1' and position >= 10 then
            return position - 4;
        elsif down_key = '1' and position + PADDLE_H <= MAX_Y - 10 then
            return position + 4;
        end if;

        return position;
    end function;

    function add_point(score : integer) return integer is
    begin
        if score = 99 then
            return 0;
        end if;
        return score + 1;
    end function;
begin
    score_p1 <= score1;
    score_p2 <= score2;

    game_state <= std_logic_vector(to_unsigned(p1_y, 9)) &
                  std_logic_vector(to_unsigned(p2_y, 9)) &
                  std_logic_vector(to_unsigned(ball_x, 10)) &
                  std_logic_vector(to_unsigned(ball_y, 9)) &
                  std_logic_vector(to_unsigned(score1, 7)) &
                  std_logic_vector(to_unsigned(score2, 7));

    p_btn_meta : process(clk_25MHz, rst)
    begin
        if rst = '1' then
            btn_meta <= "0000";
        elsif rising_edge(clk_25MHz) then
            btn_meta <= btn_p1_up & btn_p1_down & btn_p2_up & btn_p2_down;
        end if;
    end process;

    p_btn_sync : process(clk_25MHz, rst)
    begin
        if rst = '1' then
            btn_sync <= "0000";
        elsif rising_edge(clk_25MHz) then
            btn_sync <= btn_meta;
        end if;
    end process;

    p_calculate_game : process(pixel_x, pixel_y, role_slave, link_ok,
                               remote_state, btn_sync, p1_y, p2_y,
                               ball_x, ball_y, ball_dx, ball_dy, score1, score2)
        variable result : game_values_t;
        variable nx, ny, dx, dy : integer;
    begin
        result := (p1_y, p2_y, ball_x, ball_y, ball_dx, ball_dy, score1, score2);

        if pixel_x = 0 and pixel_y = 480 and link_ok = '1' then
            if role_slave = '1' then
                result.p1_y := to_integer(unsigned(remote_state(50 downto 42)));
                result.p2_y := to_integer(unsigned(remote_state(41 downto 33)));
                result.x := to_integer(unsigned(remote_state(32 downto 23)));
                result.y := to_integer(unsigned(remote_state(22 downto 14)));
                result.score1 := to_integer(unsigned(remote_state(13 downto 7)));
                result.score2 := to_integer(unsigned(remote_state(6 downto 0)));
            else
                result.p1_y := move_paddle(p1_y, btn_sync(3), btn_sync(2));
                result.p2_y := move_paddle(p2_y, btn_sync(1), btn_sync(0));

                dx := ball_dx;
                dy := ball_dy;
                nx := ball_x + dx;
                ny := ball_y + dy;

                if ny <= 0 and dy < 0 then
                    ny := 0;
                    dy := 2;
                elsif ny + BALL_SIZE >= MAX_Y and dy > 0 then
                    ny := MAX_Y - BALL_SIZE;
                    dy := -2;
                end if;

                -- Collisions use the paddle positions from the current frame.
                if dx > 0 and ball_x + BALL_SIZE <= P2_X and
                   nx + BALL_SIZE >= P2_X and
                   ny + BALL_SIZE > p2_y and ny < p2_y + PADDLE_H then
                    nx := P2_X - BALL_SIZE;
                    dx := -2;
                elsif dx < 0 and ball_x >= P1_X + PADDLE_W and
                      nx <= P1_X + PADDLE_W and
                      ny + BALL_SIZE > p1_y and ny < p1_y + PADDLE_H then
                    nx := P1_X + PADDLE_W;
                    dx := 2;
                end if;

                if nx + BALL_SIZE > MAX_X then
                    result.score1 := add_point(score1);
                    nx := 316;
                    ny := 236;
                    dx := 2;
                    dy := 2;
                elsif nx < 0 then
                    result.score2 := add_point(score2);
                    nx := 316;
                    ny := 236;
                    dx := -2;
                    dy := 2;
                end if;

                result.x := nx;
                result.y := ny;
                result.dx := dx;
                result.dy := dy;
            end if;
        end if;

        next_game <= result;
    end process;

    p_p1_y : process(clk_25MHz, rst)
    begin
        if rst = '1' then
            p1_y <= 210;
        elsif rising_edge(clk_25MHz) then
            p1_y <= next_game.p1_y;
        end if;
    end process;

    p_p2_y : process(clk_25MHz, rst)
    begin
        if rst = '1' then
            p2_y <= 210;
        elsif rising_edge(clk_25MHz) then
            p2_y <= next_game.p2_y;
        end if;
    end process;

    p_ball_x : process(clk_25MHz, rst)
    begin
        if rst = '1' then
            ball_x <= 316;
        elsif rising_edge(clk_25MHz) then
            ball_x <= next_game.x;
        end if;
    end process;

    p_ball_y : process(clk_25MHz, rst)
    begin
        if rst = '1' then
            ball_y <= 236;
        elsif rising_edge(clk_25MHz) then
            ball_y <= next_game.y;
        end if;
    end process;

    p_ball_dx : process(clk_25MHz, rst)
    begin
        if rst = '1' then
            ball_dx <= 2;
        elsif rising_edge(clk_25MHz) then
            ball_dx <= next_game.dx;
        end if;
    end process;

    p_ball_dy : process(clk_25MHz, rst)
    begin
        if rst = '1' then
            ball_dy <= 2;
        elsif rising_edge(clk_25MHz) then
            ball_dy <= next_game.dy;
        end if;
    end process;

    p_score1 : process(clk_25MHz, rst)
    begin
        if rst = '1' then
            score1 <= 0;
        elsif rising_edge(clk_25MHz) then
            score1 <= next_game.score1;
        end if;
    end process;

    p_score2 : process(clk_25MHz, rst)
    begin
        if rst = '1' then
            score2 <= 0;
        elsif rising_edge(clk_25MHz) then
            score2 <= next_game.score2;
        end if;
    end process;

    p_render_pixel : process(disp_en_internal, pixel_x, pixel_y,
                             p1_y, p2_y, ball_x, ball_y, score1, score2)
    begin
        rgb <= x"000";

        if disp_en_internal = '1' then
            if digit_on(score1 / 10, pixel_x - 258, pixel_y - 12) or
               digit_on(score1 mod 10, pixel_x - 286, pixel_y - 12) then
                rgb <= x"F00";
            elsif pixel_x >= 317 and pixel_x < 323 and
                  ((pixel_y >= 23 and pixel_y < 29) or
                   (pixel_y >= 35 and pixel_y < 41)) then
                rgb <= x"FFF";
            elsif digit_on(score2 / 10, pixel_x - 330, pixel_y - 12) or
                  digit_on(score2 mod 10, pixel_x - 358, pixel_y - 12) then
                rgb <= x"00F";
            elsif pixel_x >= P1_X and pixel_x < P1_X + PADDLE_W and
                  pixel_y >= p1_y and pixel_y < p1_y + PADDLE_H then
                rgb <= x"FF0";
            elsif pixel_x >= P2_X and pixel_x < P2_X + PADDLE_W and
                  pixel_y >= p2_y and pixel_y < p2_y + PADDLE_H then
                rgb <= x"FF0";
            elsif pixel_x >= ball_x and pixel_x < ball_x + BALL_SIZE and
                  pixel_y >= ball_y and pixel_y < ball_y + BALL_SIZE then
                rgb <= x"FFF";
            end if;
        end if;
    end process;
end architecture;
```
