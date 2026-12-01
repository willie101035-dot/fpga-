
| 原始檔 | 用途 |
|---|---|
| [top_module.vhd](https://github.com/willie101035-dot/fpga-/blob/main/hdmi_pingpong%20_1wire_organized/HDL/%20top_module.md) | 時脈、按鍵同步、封包組合、HDMI 資料輸出 |
| [link_serial.vhd](https://github.com/willie101035-dot/fpga-/blob/main/hdmi_pingpong%20_1wire_organized/HDL/%20link_serial.md) | `uart_packet` 負責封包編解碼和 TX/RX，`link_serial` 負責單線換向 |
| [sub_moudle_game.vhd](https://github.com/willie101035-dot/fpga-/blob/main/hdmi_pingpong%20_1wire_organized/HDL/%20sub_moudle_game.md) | 主板計算碰撞與比分，從板套用主板狀態，兩板各自繪圖 |
| [sub_moudle_sync.vhd](https://github.com/willie101035-dot/fpga-/blob/main/hdmi_pingpong%20_1wire_organized/HDL/%20sub_moudle_sync.md) | 水平與垂直像素計數、同步訊號 |
| [adv7511_init.vhd](https://github.com/willie101035-dot/fpga-/blob/main/hdmi_pingpong%20_1wire_organized/HDL/adv7511_init.md) | 經 I²C 初始化 HDMI 發射晶片 |
