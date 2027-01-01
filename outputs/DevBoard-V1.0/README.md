# YUNXU · ESP32-S3 AI DevBoard V1.0

以 Kelvin 開啟 S3.kicad_pro，保留同層封裝及符號庫。PinMap.html 是離線接腳查詢圖。USB-C 朝下，排針以方焊盤為 1，J2、J3 向下遞增，水平排針向右遞增。BOM.csv 為 115 個電子料位置，排除 14 個裸銅測試點及 4 個安裝孔。位置以板框左上為原點，向右、向下為正，單位 mm。F 為正面，B 為背面。清單未校正代工廠取放角度。另備 2.54 mm 跳帽九個。

## 第一次上電
1. 先不裝電池、螢幕、SD 或外接模組。斷電時拔掉 JP40、JP41，SW7 先置 OFF。檢查 VBUS、SYS、3V3 對地阻值和二極體方向。J1 是左側原生 USB-C，從限流 5V 開始，確認 TP1 與 TP4。切至 ON，確認 TP2 穩定在 3.3V。TP5、TP14 為 GND。注意 OFF 僅關閉 3.3V 轉換器，充電、電池與 SYS 仍可帶電。
2. 斷電裝 JP1，接回 J1，開機。需要手動下載時按住 BOOT、短按 RESET 再放開 BOOT。主埠 GPIO19/20 保留給原生 USB 裝置、Serial/JTAG 及燒錄。CC 為裝置端下拉，未設計供電型 OTG Host。無 5V 升壓。J6 1 為 J1 VBUS 輸出，2 為 GND，不可反灌。
3. J40 右側為 CH340N 專用 USB-C，AP2112K 供應獨立 3.3V，兩埠只共用地與串列訊號，沒有電氣隔離。兩側都上電才接 JP40、JP41，配合 UART0 手動燒錄或記錄。拔線或關任一側前先移除兩跳帽，避免訊號回灌。沒有 DTR 自動下載。
4. 逐支路測試。測電流時以電表串接替代跳帽，勿跨接電源與地。斷開支路前先讓相關 GPIO 高阻並停用上拉，必要時拔掉外設。跳線僅切開指定電源，並未隔離訊號。穩壓、USB、音訊、電池、射頻及外設尚無實測，請先小量打樣。

## 跳線及測試點
|跳線|功能|
|---|---|
|JP1|3V3 → V_MCU，模組、去耦、EN 與 BOOT 上拉，正常運作必接|
|JP2|3V3 → V_LCD，J10 與 J7|
|JP3|3V3 → V_SENS，IMU 和 RTC，不包含電量計、擴充器及 Qwiic|
|JP4|3V3 → V_SD，卡座及拉高電阻|
|JP5|3V3 → V_MIC，板載數位麥克風|
|JP6|SYS → V_AMP，音訊放大器。功放的使能訊號取自 3V3|
|JP7|板載 MIC_OUT → GPIO6。換外接麥克風時拔除|
|JP40、JP41|分別接通 ESP RX、ESP TX 至 CH340N，串有 1k 電阻|

TP1–7 依序為 VBUS、3V3、BAT、SYS、GND、TXD0、RXD0。TP8–14 為 SDA、SCL、EN、BOOT、BCLK、LRCLK、GND。PinMap.html 可點選排針或測試點定位。JP1 量測值不包含整板周邊。

## 接口與腳位共用
- J2 自上而下 GND、V_MCU、EN、4、5、6、7、15、16、17、18、8、3、46、9、10、11、GND。J3 自上而下 GND、1、2、43、44、42、41、40、39、38、0、45、48、47、21、14、13、12。J3 腳號印在板背。GPIO0、3、45、46 牽涉啟動設定，開機時勿強制電位。GPIO35–37 供 Octal PSRAM，勿使用。邏輯僅 3.3V。
- J4 和 J15 同一條 Qwiic 3.3V I²C，SDA 8、SCL 18。QMI8658C 0x6A，MAX17048 0x36，RTC PCF85063ATT 0x51，TCA9554 0x20。RTC 無獨立備援。VOL+、VOL− 分別接擴充器 P3、P4，設輸入低有效。RGB 9、10、11 低有效。D1 電源燈，D3 充電狀態，無電池時不能據此判斷。
- J7 SPI TFT 依序 GND、V_LCD、15 CLK、16 MOSI、17 MISO、42 CS、1 DC、2 RST。外接前確認顯示器順序。J10 為 Waveshare 1.85inch Touch LCD Module 的 GH 15P 直通線，非裸屏 FPC。QSPI D0–3 為 12、13、14、21，CLK 47、CS 48、IRQ 41。P0 LCD_RST、P1 TP_RST、P2 BL。J10 10 及 14 腳依原廠電路圖，與商品頁順序不同，接線前核對重置功能。先低速測試。
- J8 依序 3V3 參考、39 TCK、40 TDO、41 TDI、42 TMS、GND。需先確認 ESP32-S3 外部 JTAG 路由。預設優先用 J1 USB-JTAG，沒有修改 eFuse。用 J8 時拔 SD、斷開螢幕，停用 J7/J13。J21 microSD 1-bit CLK 38、CMD 39、D0 40。
- J11 UART0 GND、43 TX、44 RX、3V3，與 USB 除錯共用，外接轉接器前移除 JP40/41。J12 UART1 GND、15 TX、16 RX、3V3。USER1/2 也接 15/16，串 1k，輸入需內部上拉，使用 SPI 或 UART1 時避免按下。J13 GND、17 TX、42 RX、3V3 為 TWAI 邏輯，需另接 CAN 收發器，不可直連 CANH/L。J14 GND、1、2、4 為 ADC，與螢幕控制和音訊共用。
- J9 I²S GND、3V3、4 BCLK、5 LRCLK、6 MIC_DATA、7 SPK_DATA。外部送資料至 GPIO6 時拔 JP7。INMP441 左聲道，音孔勿堵。J20 接 8Ω 2W 喇叭，兩端都不可接地。MAX98357A 的 SYS 支路不受 3V3 開關直接切斷。

## 製造與電池
僅上傳 DevBoard-V1.0-JLCPCB.zip 作裸板打樣。80 × 60 mm，四層 JLC04161H-3313，標稱 1.6 mm，外 1 oz 內 0.5 oz，F 訊號及地、In1 GND、In2 3V3、B 訊號及地。四個 Ø3.2 mm M3 安裝孔中心為 x=5.2、75.8，y=3.5、56.5。模組天線伸出上緣。留意 0.20 mm 散熱孔報價及吸錫風險。雙面裝配，未提供 SMT 下單檔。請按實際電感核對 L1 焊盤、飽和電流與升降壓穩定性。
J5 JST-PH 2.0，1 BAT+、2 GND。僅用帶保護板的單節標稱 3.7 V、截止 4.2 V、可接受 100 mA 充電的電池。沒有反接或電芯溫度監測。先用電表核對線序，用電池模擬器驗證 MCP73831 截止、電源切換及溫升。電池接著時關機不等於完全斷電。未實測前勿無人看管充電。
ERC 使用被動符號，不驗證電氣方向。自動佈線未作訊號完整性認證，USB 差分阻抗與時序、QSPI 長線、外接排線負載及傳導干擾均須量測。此版是開發板硬體，不含韌體或 AI 雲端服務。
