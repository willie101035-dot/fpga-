# 兩塊板子單線雙向通訊(ping_pong_game)
> ## 技術文件
>> ### breakdown
>>>
>>>  #### first layer
>>>  <img width="674" height="322" alt="未命名绘图-第 2 页 drawio" src="https://github.com/user-attachments/assets/4777c5af-026a-44c8-9e8f-db3b549dd94c" />
>>>
>>>  #### second layer
>>>  ##### top_module
>>>  <img width="1954" height="290" alt="未命名绘图 drawio" src="https://github.com/user-attachments/assets/19c8e36d-84d5-4aff-806a-52116dbe569c" />
>>>
>>>  #### bottom layer
>>>  ##### adv7511_init
>>><img width="1658" height="274" alt="未命名绘图-第 4 页 drawio" src="https://github.com/user-attachments/assets/d973fdc3-e93a-4acd-ac8a-c081f03fce63" />
>>> 
>>>  ##### link_serial
>>>  <img width="1770" height="1074" alt="未命名绘图-第 3 页 drawio" src="https://github.com/user-attachments/assets/d19dc692-0214-4ae5-a527-cbb6081d6ba2" />
>>>
>>>  ##### sub_moudle_game
>>><img width="1930" height="274" alt="未命名绘图-第 5 页 drawio" src="https://github.com/user-attachments/assets/ef84c693-7737-42da-8fb5-1acee1957ea7" />
>>>
>>>  ##### sub_moudle_sync
>>><img width="834" height="258" alt="未命名绘图-第 6 页 drawio" src="https://github.com/user-attachments/assets/494ec967-46ba-4ab1-b9bc-74383222873f" />


            
| 原始檔 | 用途 |
|---|---|
| [top_module.vhd](https://github.com/willie101035-dot/fpga-/blob/main/hdmi_pingpong%20_1wire_organized/HDL/%20top_module.md) | 時脈、按鍵同步、封包組合、HDMI 資料輸出 |
| [link_serial.vhd](https://github.com/willie101035-dot/fpga-/blob/main/hdmi_pingpong%20_1wire_organized/HDL/%20link_serial.md) | `uart_packet` 負責封包編解碼和 TX/RX，`link_serial` 負責單線換向 |
| [sub_moudle_game.vhd](https://github.com/willie101035-dot/fpga-/blob/main/hdmi_pingpong%20_1wire_organized/HDL/%20sub_moudle_game.md) | 主板計算碰撞與比分，從板套用主板狀態，兩板各自繪圖 |
| [sub_moudle_sync.vhd](https://github.com/willie101035-dot/fpga-/blob/main/hdmi_pingpong%20_1wire_organized/HDL/%20sub_moudle_sync.md) | 水平與垂直像素計數、同步訊號 |
| [adv7511_init.vhd](https://github.com/willie101035-dot/fpga-/blob/main/hdmi_pingpong%20_1wire_organized/HDL/adv7511_init.md) | 經 I²C 初始化 HDMI 發射晶片 |
