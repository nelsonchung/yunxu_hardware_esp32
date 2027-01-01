# YUNXU · ESP32-S3 AI DevBoard V1.2.1 EVT

100 × 80 mm 四層板，元件全數放在正面。V1.2.1 在 V1.2 基礎上移除 `SW7` 電源撥動開關（`TPS63001` RUN 直連 `SYS`，插電即開機）與 `U40`（`CH340N`）除錯 USB-C 區塊（`J40, U41, U42, R400–R403, C400–C404, JP40–JP41`），改用 `ICS-43434`（I²S 麥克風）與 `LSM6DS3TR-C`（6 軸 IMU，`0x6B`）、`R9/R10 = 3.9k 1%`（Basic Part，`256 / 513 mA`）、`U1` 散熱孔 `0.30 mm`（免小孔加價），並保留 `J1` 原生 USB-C、`J11` UART0、單節鋰電池雙檔充電與等長四線 SDMMC。**韌體需設定 SD、顯示器、觸控腳位及 IMU `LSM6DS3TR-C (0x6B)`。**

[Kelvin 專案](../../../hardware/devboard-esp32s3/v1.2.1-evt/S3.kicad_pro) · [腳位表](pinmap/Pins.csv) · [裸板 Gerber](../../../fab/devboard-esp32s3/v1.2.1-evt/gerber/DevBoard-V1.2.1-JLCPCB.zip) · [貼片前核對](../../../fab/devboard-esp32s3/v1.2.1-evt/notes/JLCPCB-SMT-Checklist.md) · [檢查報告](verification/Verification.txt)

![V1.2.1 元件面](renders/DevBoard-V1.2.1.png)

## JP8 充電選擇

斷開 USB 和電池再改跳帽。JP8 是右下方電池座左側的兩針跳線。出廠不要裝短路帽。兩個模式均為單節 4.2 V 截止，改變的是恆流階段的標稱值。

|JP8|PROG 對地電阻|標稱充電電流|使用條件|
|---|---|---|---|
|開路，預設|R9，3.90 kΩ|256 mA|確認電芯允許至少 250 mA，並核對 J1 可供應的總電流|
|短接|R9 並聯 R10，等效 1.95 kΩ|513 mA|限經過供電預算、充電溫升及電池規格確認的情況|

J1 的供電負載還包括 MCU、無線峰值、螢幕、音訊與外接設備。CC1/CC2 為被動下拉，無 USB 電流協商或整板輸入限流。不可假設電腦 USB 埠一定能負擔。J40 僅給 CH340N 供電，不能增加主板可用電流。

以 5 V 輸入、3.2 V 電芯恆流充電估算，U4 線性耗散約 0.45 W 或 0.90 W。[MCP73831](https://www.microchip.com/en-us/product/MCP73831) 可能熱降流，實際電流也會受元件公差、預充和恆壓階段影響。沒有電芯溫度監測或反接保護。J5 只接額定 3.7 V、截止 4.2 V、自帶保護板的單節電池，1 BAT+、2 GND。先量插頭極性，電池容量不能單獨決定安全充電電流。未經實測前請勿無人看管充電。

## 從 V1.1 移植

|訊號|V1.1 PCB GPIO|V1.2.1 GPIO|至 J3 的選配 0Ω|
|---|---:|---:|---|
|SD CLK|38|39|R209|
|SD CMD|39|40|R208|
|SD D0|40|38|R210|
|SD D1|15|48|R211|
|SD D2|16|42|R206|
|SD D3|17|41|R207|
|觸控中斷|41|15|直接連 J2.8|
|LCD CS|48|16|直接連 J2.9|

GPIO17 已釋出。更新 BSP 的 SDMMC、LCD_CS、TP_INT 定義和 GPIO matrix 設定。SDMMC 主線均在 F.Cu，參考 In1 地平面，CLK 與資料最長相差 0.17 mm。參考 [Espressif SDIO 佈線指南](https://docs.espressif.com/projects/esp-hardware-design-guidelines/en/latest/esp32s3/pcb-layout-design.html#sdio)。尚未量測阻抗或時序，實機先跑低速 1-bit，再測 4-bit、20 MHz 與 40 MHz，做長時間檔案寫讀校驗。

J3 星號腳與 J8 預設斷開。R206–R211 是 0603 選配電阻，預設全部不裝，避免排針支線載入 SD。需要外部 JTAG 時，斷電取出 SD 卡、停用 SDMMC、裝 R206–R209，確認 ESP32 的 JTAG 路由後再接 J8。J8 順序為 VTREF、TCK 39、TDO 40、TDI 41、TMS 42、GND。裝回隔離電阻會帶回支線和 SD 上拉影響。一般除錯優先使用 J1 USB-JTAG。

## 接頭與跳線

USB 朝下。兩側排針由上往下，正面方焊盤為 1。IO 皆用 3.3 V。GPIO0、3、45、46 為啟動設定腳，GPIO35–37 保留給 Octal PSRAM。

- J2 左排依序為 GND、V_MCU、EN、4、5、6、7、15、16、17、18、8、3、46、9、10、11、GND。
- J3 右排依序為 GND、1、2、43、44、42*、41*、40*、39*、38*、0、45、48*、47、21、14、13、12。星號為選配連接。
- J1 原生 USB-C，GPIO19 D−、20 D+。J6 輸出 J1 的 VBUS，不能反灌。J40 除錯 USB-C 與主板共地，JP40、JP41 只在兩邊都已供電時接通。拔線或關機前先移除兩跳帽。J11 外接 UART0 時拔除兩跳帽。手動下載按住 BOOT、按放 RESET 再放開 BOOT。
- JP1 MCU，JP2 螢幕，JP3 IMU 與 RTC，JP4 SD，JP5 麥克風，JP6 功放 SYS，JP7 麥克風資料。只接需要的支路。量測電流時用電表串聯取代相應跳帽，先停止匯流排活動並排除訊號反向供電。SW7 OFF 只關閉 3.3 V 穩壓器，SYS 和充電支路仍可能帶電。
- J4/J15 共用 Qwiic SDA 8、SCL 18。IMU (LSM6DS3TR-C) 0x6B、電量計 0x36、RTC 0x51、TCA9554 0x20。P0 LCD_RST、P1 TP_RST、P2 BL、P3/P4 音量鍵。RGB GPIO9/10/11 低有效。
- J10 接 Waveshare 1.85inch Touch LCD Module，GH 15P 直通線。D0–D3 為 12、13、14、21，CLK 47，CS 16，中斷 15。依[模組電路圖](https://github.com/waveshareteam/1.85inch-Touch-LCD-Module/blob/main/schematic/1.85inch%20Touch%20LCD%20Module.pdf)第 10 腳 TP_RST、第 14 腳 LCD_RST，接線前核對版本。
- J9 I²S 為 GND、3V3、GPIO4 BCLK、5 LRCLK、6 MIC_DATA、7 SPK_DATA。外接麥克風先拔 JP7。J20 接 8 Ω 喇叭，任一端都不可接地。J14 ADC 的 GPIO4 與音訊共用。
- TP1–7 依序為 VBUS、3V3、BAT、SYS、GND、TX、RX。TP8–14 為 SDA、SCL、EN、BOOT、BCLK、LRCLK、GND。

## 打樣與驗證

JLC04161H-3313，標稱 1.6 mm，四層依序為訊號與地、GND、3V3、訊號與地。4 個 M3 孔位，板框外須留天線空間。裸板上傳單獨的 Gerber ZIP。0.20 mm 散熱孔可能加價。備妥跳帽並查看 [SMT 說明](../../../fab/devboard-esp32s3/v1.2.1-evt/notes/JLCPCB-SMT-Checklist.md)。

本次使用 Kelvin 檢查 [ERC](verification/ERC.txt)、[含原理圖比對的 DRC](verification/DRC.txt) 及 JLCPCB 預檢，另核對實際 PCB 與 XML 的 483 個接腳、SD 走線及製造檔。USB-C 兩組翻面接點各有短跨線，主線維持同層。被動接腳符號的 ERC 不驗證電源方向。首次上電先拔電池及外設，以限流電源檢查各電源軌，再用電池模擬器驗證兩檔電流、終止、溫升及 USB 切換，最後才接合規電池。高速匯流排、USB、天線和電源性能仍需實測。
