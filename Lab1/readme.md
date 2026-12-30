# 雙向計數器

## 需求

- 使用兩組 4-bit 計數器進行正數與倒數。
- 透過 dir 選擇兩組計數器的增減方向。
- 計數範圍為 0～9，到達上限或下限時循環。
- rst 為高準位時重置兩組計數器。

## 分析

- 使用 27-bit div_reg 進行時脈除頻，取 div_reg(26) 作為 slow_clk。
- Qn、Pn 分別由獨立的 process 控制，計數方向互相相反。
- dir = 1 時 Qn 遞增、Pn 遞減；dir = 0 時方向相反。
- 重置時 Qn = 0、Pn = 9；最後將整數轉為 4-bit Q、P 輸出。

## 使用腳位

| Signal | FPGA Pin | Description |
|---|---|---|
| clk | Y9 | 系統時脈 |
| rst | F22 | 系統重置 |
| dir | G22 | 計數方向 |
| Q[0] | T22 | 計數器 Q Bit 0 |
| Q[1] | T21 | 計數器 Q Bit 1 |
| Q[2] | U22 | 計數器 Q Bit 2 |
| Q[3] | U21 | 計數器 Q Bit 3 |
| P[0] | V22 | 計數器 P Bit 0 |
| P[1] | W22 | 計數器 P Bit 1 |
| P[2] | U19 | 計數器 P Bit 2 |
| P[3] | U14 | 計數器 P Bit 3 |

腳位依既有 updncounter_v2 專案的 XDC 配置。

## 技術文件

### 架構圖

<img width="793" height="306" alt="image" src="https://github.com/user-attachments/assets/4e3b3145-24b7-4d77-970d-22a56617115f" />

### breakdown

<img width="490" height="326" alt="image" src="https://github.com/user-attachments/assets/eddca6c9-5c21-4419-b792-bc9d28d2d67f" />

### AOV

<img width="609" height="375" alt="image" src="https://github.com/user-attachments/assets/f39f70e0-9ac4-44e8-90cc-33047f362076" />

### MSC

<img width="1040" height="353" alt="image" src="https://github.com/user-attachments/assets/6a8f4b08-736d-4a1a-84f5-f7f1b9b8da2d" />

### 波形圖

<img width="1537" height="698" alt="Image" src="https://github.com/user-attachments/assets/5defec92-80a9-40d0-adb2-c8ace8778111" />

### updncounter_v2

```vhdl
library IEEE;
use IEEE.STD_LOGIC_1164.ALL;
use IEEE.NUMERIC_STD.ALL;

entity updncounter_v2 is
	generic(
		upper : integer := 9; 
		lower : integer := 0
	);
	port(
		clk, rst : in  STD_LOGIC; 
		dir      : in  STD_LOGIC;
		Q        : out STD_LOGIC_VECTOR(3 downto 0);
		P        : out STD_LOGIC_VECTOR(3 downto 0)
	);
end updncounter_v2;
	
architecture Behavioral of updncounter_v2 is

	signal div_reg  : unsigned(26 downto 0) := (others => '0');
	signal slow_clk : std_logic;

    
	signal Qn : integer := lower;
	signal Pn : integer := lower;
begin


	process(clk)
	begin
		if rising_edge(clk) then
			div_reg <= div_reg + 1;
		end if;
	end process;
	

	slow_clk <= div_reg(26);


	counter1 : process(slow_clk, rst)
	begin
		if rst = '1' then
			Qn <= lower;
		elsif rising_edge(slow_clk) then
			if dir = '1' then
				if Qn >= upper then
					Qn <= lower;
				else
					Qn <= Qn + 1;
				end if;
			else
				if Qn <= lower then
					Qn <= upper;
				else 
					Qn <= Qn - 1;
				end if;
			end if;
		end if;
	end process;

	counter2 : process(slow_clk, rst)
	begin
		if rst = '1' then
			Pn <= upper;
		elsif rising_edge(slow_clk) then
			if dir = '1' then
				if Pn <= lower then
					Pn <= upper;
				else
					Pn <= Pn - 1;
				end if;
			else
				if Pn >= upper then
					Pn <= lower;
				else 
					Pn <= Pn + 1;
				end if;
			end if;
		end if;
	end process;

	Q <= std_logic_vector(to_unsigned(Qn, Q'length));
	P <= std_logic_vector(to_unsigned(Pn, P'length));

end Behavioral;
```

## FPGA板

https://github.com/user-attachments/assets/8ddda7bf-457c-418a-ac13-3c24c14deb33
