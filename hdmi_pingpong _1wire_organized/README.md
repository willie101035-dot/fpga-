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
>>> 
>>### AOV 圖
>>
>>> ```mermaid
>>> flowchart TD
>>>    J["START"] --> A
>>>   A["主板更新球拍、球座標與比分"] --> B["主板組合 56 位元封包內容"]
>>>    B --> C["主板經 GPIO14 傳送封包"]
>>>    C --> D["從板接收並驗證封包"]
>>>    D --> E["從板儲存主板的遊戲狀態"]
>>>    D --> F["從板等待 12 個位元時間"]
>>>    F --> G["從板經 GPIO14 回傳按鍵"]
>>>    G --> H["主板接收並驗證回覆"]
>>>    H --> I["主板儲存從板按鍵"]
>>>    I --> K["FINISH"] 
>>>```
>
>>### FSM
>>#### ADV7511 
>>>```mermaid
>>>stateDiagram-v2
>>>    direction TB
>>>    state "WAIT_POWER" as PWR
>>>    state "START_A → START_B" as ST
>>>    state "BIT_LOW → BIT_RISE → BIT_HIGH → BIT_FALL" as BIT
>>>    state "ACK_LOW → ACK_RISE → ACK_HIGH → ACK_FALL" as ACK
>>>    state "STOP_LOW → STOP_RISE → STOP_HIGH" as STP
>>>    state "NEXT_REG" as NEXT
>>>    state "FINISH" as DONE
>>>
>>>    [*] --> PWR
>>>    PWR --> ST : 等待約 10 ms
>>>    ST --> BIT : 發出 START
>>>    BIT --> BIT : 本位元組還有位元
>>>    BIT --> ACK : bit 0 送完
>>>    ACK --> BIT : 收到 ACK 且還有下一個位元組
>>>    ACK --> STP : 第三個位元組送完或未收到 ACK
>>>    STP --> NEXT : 發出 STOP
>>>    NEXT --> ST : 寫入成功且還有設定項目
>>>    NEXT --> PWR : 寫入失敗，等待後重試
>>>    NEXT --> DONE : 最後一筆設定寫入成功
>>>```
>
>>#### UART 接收 FSM
>>>```mermaid
>>>stateDiagram-v2
>>>    [*] --> IDLE
>>>    IDLE --> START_BIT : 偵測到下降緣
>>>    START_BIT --> DATA_BITS : 半個位元後取樣仍為 0
>>>    START_BIT --> IDLE : 半個位元後取樣不為 0
>>>    DATA_BITS --> DATA_BITS : 每隔一個位元時間取樣，直到 bit 6
>>>    DATA_BITS --> STOP_BIT : 已取樣 bit 7
>>>    STOP_BIT --> IDLE : 停止位元取樣完成
>>>```
>> ### tspec
>>><img width="1740" height="466" alt="wavedrom" src="https://github.com/user-attachments/assets/97483a59-2cca-4227-9899-2bf4ba6afd9e" />
>
> ## 模擬結果
>> 波形圖
>> <img width="1537" height="780" alt="image" src="https://github.com/user-attachments/assets/d1b109c4-b558-439f-b2aa-fc3b83a3f3a2" />
>
>## 專案模組架構
>>| 模組 | 主要作用 |
>>|---|---|
>>| `top_module` | 系統頂層。整合像素時脈、板載按鍵、主從角色、單線 UART、遊戲邏輯和 HDMI 輸出。 |
>>| `adv7511_init` | 透過 I²C 寫入 ADV7511 的設定暫存器，完成 HDMI 發射晶片初始化。 |
>>| `link_serial` | 管理兩塊板的單線半雙工通訊。主板傳遊戲狀態，從板回傳按鍵。 |
>>| `sub_moudle_game` | 更新球拍、球的位置與速度、碰撞及比分，並依像素座標繪出畫面。 |
>>| `sub_moudle_sync` | 產生水平與垂直像素座標、同步訊號和有效畫面訊號。 |
> ### top_module
>>| 圖中項目 | 寫入或輸出訊號 | 作用 |
>>|---|---|---|
>>| `p_age` | `age` | 收到有效對方封包時歸零。每個畫面幀累加，達到 8 時連線視為逾時。 |
>>| `p_role_prev` | `role_prev` | 記住上一拍的角色，供目前的 `role_slave` 比對，以偵測主從切換。 |
>>| `p_role_slave` | `role_slave` | 角色同步第二級。`0` 代表主板，`1` 代表從板。 |
>>| `p_remote_btn` | `remote_btn` | 主板收到從板封包後，儲存從板的上下按鍵。角色切換或連線逾時時清除。 |
>>| `p_role_meta` | `role_meta` | 角色同步第一級，取樣板上的 `role_sel` 開關。 |
>>| `p_local_btn` | `local_btn` | 本機按鍵同步第二級。同步後的按鍵狀態可提供遊戲或封包使用。 |
>>| `u_hdmi_clk` | `hdmi_clk` | ODDR 原語實例，將 **25.2 MHz 像素時脈**轉送給 ADV7511。 |
>>| `p_hdmi_hsync` | `hdmi_hsync` | 在像素時脈下降緣鎖存水平同步訊號 `hs`。 |
>>| `p_hdmi_vsync` | `hdmi_vsync` | 在像素時脈下降緣鎖存垂直同步訊號 `vs`。 |
>>| `p_hdmi_data` | `hdmi_d` | 將遊戲的 RGB 色盤轉成 YCbCr，在像素時脈下降緣更新資料。偶數像素送 Cb，奇數像素送 Cr。 |
>>| `p_remote_state` | `remote_state` | 從板接收並儲存已通過範圍檢查的遊戲狀態，包含兩個球拍、球座標及比分。 |
>>| `p_local_meta` | `local_meta` | 本機按鍵同步第一級，取樣 `btn_up` 和 `btn_down`。 |
>### sub_moudle_sync 顯示時序
>>| 圖中項目 | 寫入或輸出訊號 | 作用 |
>>|---|---|---|
>>| `p_h_count` | `h_count` | 每個像素時脈加一，範圍為 `0～799`。計到 799 後回到 0，也就是開始掃描下一行。 |
>>| `p_v_count` | `v_count` | 每掃完一行加一，範圍為 `0～524`。最後一行掃完後回到 0，開始下一幀。 |
>>| `hsync` | `hsync` | 水平同步訊號，`h_count` 在 **656～751** 時為低電位，共 96 個像素時脈。 |
>>| `vsync` | `vsync` | 垂直同步訊號，`v_count` 在 **490～491** 時為低電位，共 2 行。 |
>>| `disp_en_internal` | `disp_en_internal` | 在 `h_count < 640`、`v_count < 480` 且解除重設時為 `1`，表示目前像素位於有效畫面。 |
>### sub_moudle_game 遊戲邏輯
>>| 圖中項目 | 寫入訊號 | 作用 |
>>|---|---|---|
>>| `p_btn_meta` | `btn_meta` | 按鍵同步第一級，取樣 P1、P2 的上下控制訊號。 |
>>| `p_btn_sync` | `btn_sync` | 按鍵同步第二級，把同步後的四個按鍵位元提供給球拍移動邏輯。 |
>>| `p_calculate_game` | `next_game` | 計算下一幀的遊戲狀態。主板計算移動、碰撞與得分，從板使用 `remote_state` 的座標與比分。 |
>>| `p_p1_y` | `p1_y` | 儲存左球拍的 Y 座標，重設值為 `210`。 |
>>| `p_p2_y` | `p2_y` | 儲存右球拍的 Y 座標，重設值為 `210`。 |
>>| `p_ball_x` | `ball_x` | 儲存球左上角的 X 座標，重設值為 `316`。 |
>>| `p_ball_y` | `ball_y` | 儲存球左上角的 Y 座標，重設值為 `236`。 |
>>| `p_ball_dx` | `ball_dx` | 儲存球的水平速度與方向。`+2` 向右，`-2` 向左。 |
>>| `p_ball_dy` | `ball_dy` | 儲存球的垂直速度與方向。`+2` 向下，`-2` 向上。 |
>>| `p_score1` | `score1` | 儲存左方分數，球越過右側邊界時加分。 |
>>| `p_score2` | `score2` | 儲存右方分數，球越過左側邊界時加分。 |
>>| `p_render_pixel` | `rgb` | 依目前的 `pixel_x`、`pixel_y` 決定顏色，繪出黑底、黃色球拍、白球及紅藍比分。 |
> ### adv7511_init HDMI 初始化
>>| 圖中項目 | 寫入訊號 | 作用 |
>>|---|---|---|
>>| `p_divider` | `divider` | 將 100 MHz 時脈每 250 拍產生一次 `tick`，供 I²C 狀態機使用。 |
>>| `p_calculate_i2c` | `next_i2c` | 依目前狀態及 SCL、SDA 電位，計算 I²C 的下一步，例如 START、送資料、讀 ACK 或 STOP。 |
>>| `p_state` | `state` | 在 `tick` 到來時更新 I²C 狀態。進入 `FINISH` 後，`init_done` 變為 `1`。 |
>>| `p_power_wait` | `power_wait` | 上電後先等待約 **10 ms**，再開始寫入 ADV7511。 |
>>| `p_idx` | `idx` | 指向 `REGS` 表目前要寫的項目。每個項目包含一個暫存器位址與一筆設定值。 |
>>| `p_byte_idx` | `byte_idx` | 記錄單筆 I²C 寫入送到第幾個 Byte，依序為裝置寫入位址、暫存器位址、設定值。 |
>>| `p_bit_idx` | `bit_idx` | 記錄目前 Byte 送到第幾個位元，從 bit 7 到 bit 0。 |
>>| `p_data_byte` | `data_byte` | 暫存目前正在送出的 8 位元資料。 |
>>| `p_addr` | `addr` | 儲存 ADV7511 的寫入位址 Byte。裝置位址未收到 ACK 時，在 `0x72` 與 `0x7A` 間切換重試。 |
>>| `p_scl_low` | `scl_low` | 控制 SCL。`1` 表示主動拉低，`0` 表示釋放，由上拉拉高。 |
>>| `p_sda_low` | `sda_low` | 控制 SDA。傳送 `0` 時拉低，傳送 `1` 或讀取 ACK 時釋放。 |
>>| `p_failed` | `failed` | 記錄本次 I²C 傳輸是否未收到 ACK，供狀態機決定重試。 |
>### link_serial.vhd 單線 UART
>>#### RTL 的 TX 傳送
>>>| 圖中項目 | 寫入或輸出訊號 | 作用 |
>>>|---|---|---|
>>>| `tx_pin` | `tx_pin` | 傳送中輸出 `tx_shift(0)`，閒置時輸出邏輯 `1`。 |
>>>| `tx_busy` | `tx_busy` | 反映 `tx_active`，通知外層目前仍在傳送。 |
>>>| `tx_begin` | `tx_begin` | 當 `tx_start = '1'` 且 TX 閒置時，啟動傳送。 |
>>>| `tx_bit_done` | `tx_bit_done` | 傳送計數器達到一個位元時間時，通知 TX 可以切換到下一個位元。 |
>>>| `p_tx_active` | `tx_active` | 封包開始時設為 `1`，最後一個位元送完後清為 `0`。 |
>>>| `p_tx_div` | `tx_div` | 計算單一傳輸位元已經過幾拍。實際雙板版每個位元使用 504 個像素時脈。 |
>>>| `p_tx_bit_index` | `tx_bit_index` | 記錄整個封包傳到第幾個 UART 位元，索引為 `0～89`。 |
>>>| `p_transmit_bits` | `tx_shift` | 載入編碼好的封包，每送完一個位元就移位一次。 |
>>#### RTL 的 RX 接收
>>>| 圖中項目 | 寫入或輸出訊號 | 作用 |
>>>|---|---|---|
>>>| `p_rx_meta` | `rx_meta` | RX 同步第一級，取樣共用線電位。模擬中的弱高電位 `H` 會轉為邏輯 `1`。 |
>>>| `p_rx_sync` | `rx_sync` | RX 同步第二級，提供接收邏輯使用。 |
>>>| `p_rx_prev` | `rx_prev` | 保留上一拍的 `rx_sync`，用於判斷下降緣。 |
>>>| `rx_falling` | `rx_falling` | 當 RX 從 `1` 變成 `0` 時成立，供閒置狀態偵測 UART 起始位元。 |
>>>| `rx_stop_bit` | `rx_stop_bit` | 表示現在到了停止位元的取樣時點。 |
>>>| `rx_byte_ok` | `rx_byte_ok` | 停止位元在取樣時為 `1`，表示這個 Byte 的停止位格式正確。 |
>>>| `p_rx_div` | `rx_div` | RX 取樣倒數計數器。先等待半個位元時間確認起始位，之後每隔一個位元時間取樣。 |
>>>| `rx_sample` | `rx_sample` | 當 `rx_div = 0` 時成立，表示到達取樣時點。 |
>>>| `p_rx_valid` | `rx_valid` | 封包通過檢查後，對外送出一拍的有效脈波。 |
>>>| `rx_data_bit` | `rx_data_bit` | 在接收資料位元且到達取樣時點時成立。 |
>>>| `rx_packet_ok` | `rx_packet_ok` | 收到封包最後一個 Byte、停止位正確且 XOR 校驗相符時成立。 |
>>>| `p_rx_state` | `rx_state` | 控制 RX 在閒置、確認起始位、接收 8 個資料位元、檢查停止位之間切換。 |
>>>| `p_rx_byte_index` | `rx_byte_index` | 找到 `0xA5` 標頭後開始計算封包內的 Byte 位置，依序接收 7 個資料 Byte 和 1 個校驗 Byte。 |
>>>| `p_rx_buffer` | `rx_buffer` | 將 7 個資料 Byte 依接收順序組成 56 位元的封包內容。 |
>>>| `p_rx_payload` | `rx_payload` | 封包校驗通過時，把 `rx_buffer` 鎖存到輸出。 |
>>>| `p_rx_bit_index` | `rx_bit_index` | 記錄當前 Byte 的位元位置，依序從 bit 0 接收到 bit 7。 |
>>>| `p_receive_bits` | `rx_byte` | 將取樣到的位元寫入 `rx_byte` 的對應位置。 |
>>>| `p_rx_gap` | `rx_gap` | 計算距離上一個有效 Byte 的時間。間隔過長時，讓封包位置計數回到等待標頭。 |
>>#### Half_Duplex 的主從與換向控制
>>>| 圖中項目 | 寫入或輸出訊號 | 作用 |
>>>|---|---|---|
>>>| `accept_packet` | `accept_packet` | 角色穩定、TX 閒置、UART 封包有效、來源角色與本板相反且保留位元為 `00` 時，接受這筆封包。 |
>>>| `role_stable` | `role_stable` | 比較目前與上一拍角色，相同時允許正常收發。 |
>>>| `bus_idle` | `bus_idle` | 共用線取樣為高電位時成立，作為允許啟動傳送的其中一個條件。 |
>>>| `p_schedule_transfer` | `send` | 主板在 `frame_start` 時提出傳送。從板收到主板封包並等到換向時間後提出回覆。符合條件時送出一拍 `send`。 |
>>>| `p_wait_reply` | `wait_reply` | 從板收到有效封包後載入 **12 個位元時間**的倒數，留出換向間隔。 |
>>>| `p_link_rx_payload` | 外層 `rx_payload` | 將已通過主從條件檢查的封包內容鎖存給 `top_module`。 |
>>>| `p_link_rx_valid` | 外層 `rx_valid` | 通知 `top_module`，外層 `rx_payload` 已更新為一筆有效的對方封包。 |
>>>| `p_previous_role` | `previous_role` | 儲存上一拍的 `role_slave`，供 `role_stable` 判斷。 |
>>>| `link_io` | `link_io` | GPIO14 的開漏控制。傳送 `0` 時拉低，傳送 `1`、接收或閒置時釋放為 `Z`，由上拉維持高電位。 |
>>
>
>>## 使用的腳位
>>>|腳位|用途|
>>>|---|---|
>>>|GPIO 14|雙向訊號的傳輸|
>>>|SW0|主板、從板的切換|
>>>|BTN U|球拍的上移|
>>>|BTN D|球拍的下移|
>>>|BTN C|reset(遊戲的重置)|
>
>>RTL(VHD)            
>>>| 原始檔 | 用途 |
>>>|---|---|
>>>| [top_module.vhd](https://github.com/willie101035-dot/fpga-/blob/main/hdmi_pingpong%20_1wire_organized/HDL/%20top_module.md) | 時脈、按鍵同步、封包組合、HDMI 資料輸出 |
>>>| [link_serial.vhd](https://github.com/willie101035-dot/fpga-/blob/main/hdmi_pingpong%20_1wire_organized/HDL/%20link_serial.md) | `uart_packet` 負責封包編解碼和 TX/RX，`link_serial` 負責單線換向 |
>>>| [sub_moudle_game.vhd](https://github.com/willie101035-dot/fpga-/blob/main/hdmi_pingpong%20_1wire_organized/HDL/%20sub_moudle_game.md) | 主板計算碰撞與比分，從板套用主板狀態，兩板各自繪圖 |
>>>| [sub_moudle_sync.vhd](https://github.com/willie101035-dot/fpga-/blob/main/hdmi_pingpong%20_1wire_organized/HDL/%20sub_moudle_sync.md) | 水平與垂直像素計數、同步訊號 |
>>>| [adv7511_init.vhd](https://github.com/willie101035-dot/fpga-/blob/main/hdmi_pingpong%20_1wire_organized/HDL/adv7511_init.md) | 經 I²C 初始化 HDMI 發射晶片 |
