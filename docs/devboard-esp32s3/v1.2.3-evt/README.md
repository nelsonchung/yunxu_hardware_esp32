# YUNXU · ESP32-S3 AI DevBoard V1.2.3 EVT

100 × 80 mm 四層板，元件全數放在正面。V1.2.3 移除第二組 USB-C／CH340N（`J40`、`U40–U42`）、電源開關（`SW7`、`R55`）、外置電量計（`U31 MAX17048`）與外置 RTC（`U32 PCF85063ATT`、`Y30`、`C303`），改為上電即開機、**`100k` Basic `ADC1_CH0 (GPIO1)` 電池分壓**、`ICS-43434` 麥克風、`LSM6DS3TR-C (0x6B)` 六軸感測器、並排下緣 `RESET` / `BOOT` / `USB-C` / `SPK` / `BAT` / `5V-GND` / `UART0` / `JTAG OPT`、貼齊右邊緣 `QWIIC` (`J15`) 與下移 `10 mm` 的右側 18-pin 排針 (`J3`)，以及等長四線 SDMMC。**35 種唯一 LCSC 料號全部有現貨（`16` Extended / `19` Basic）**。

[Kelvin 專案](../../../hardware/devboard-esp32s3/v1.2.3-evt/S3.kicad_pro) · [腳位表](pinmap/Pins.csv) · [周邊採購清單](hardware_peri_checklist.md) · [裸板 Gerber](../../../fab/devboard-esp32s3/v1.2.3-evt/gerber/DevBoard-V1.2.3-JLCPCB.zip) · [SMT BOM](../../../fab/devboard-esp32s3/v1.2.3-evt/bom/JLCPCB-SMT-BOM.csv) · [SMT CPL](../../../fab/devboard-esp32s3/v1.2.3-evt/bom/JLCPCB-SMT-CPL.csv) · [ERC](verification/ERC.txt) · [DRC](verification/DRC.txt)

![V1.2.3 元件面](renders/top.png)

## 電池量測與 RTC 說明

- **`GPIO1 / ADC1_CH0`（`J3.2` 絲印為 `VBAT`，訊號名為 `VBAT_SENSE`）**：透過 `R303` / `R304`（兩顆 `100k` Basic `C25803`）與 `C302`（`100n`）將電池電壓分壓約 1/2（4.2 V → ~2.1 V）送入 `ADC1_CH0`，**開啟 Wi-Fi 時仍可正常讀取**。`J3.2` 保留給 ADC 量測使用，請勿接外部訊號或將 `GPIO1` 設為輸出，避免蓋掉分壓電壓。
- **ESP32-S3 內建 RTC**：移除外置 `PCF85063ATT` 後，改用 ESP32-S3 內建 RTC 搭配 Wi-Fi NTP 校時。內建 RTC 可**跨 Deep Sleep 與部分軟體重置保持時間**，但**完全失電後需要重新校時**（詳見 [Espressif System Time 文件](https://docs.espressif.com/projects/esp-idf/en/stable/esp32s3/api-reference/system/system_time.html)）。

## JP8 充電選擇

斷開 USB 和電池再改跳帽。JP8 為單節 4.2 V 截止，改變恆流階段標稱值：

| JP8 | PROG 對地電阻 | 標稱充電電流 | 使用條件 |
| :--- | :--- | :--- | :--- |
| 開路（預設） | `R9`，`3.9k 1%` (`C23018`) | `256 mA` | 確認電芯允許 256 mA 標稱值及充電 IC 與電阻公差下的最大電流，並核對 `J1` 可供應總電流 |
| 短接 | `R9` 並聯 `R10`，等效 `1.95k` | `513 mA` | 確認電芯允許 513 mA 標稱值及公差下的最大電流，並核對供電預算及溫升 |

`J5` 只接額定 3.7 V、截止 4.2 V、自帶保護板的單節鋰電池（`1: BAT+`、`2: GND`）。焊接與插接前請務必用三用電表確認正負極順序。

## 4-bit SDMMC 與排針隔離

| 訊號 | V1.2.3 GPIO | 至 `J3` 的選配 0Ω（預設 DNP） |
| :--- | :---: | :---: |
| SD CLK | 39 | `R209` |
| SD CMD | 40 | `R208` |
| SD D0 | 38 | `R210` |
| SD D1 | 48 | `R211` |
| SD D2 | 42 | `R206` |
| SD D3 | 41 | `R207` |
| 觸控中斷 `TP_INT` | 15 | 直連 `J2.8` |
| 螢幕片選 `LCD_CS` | 16 | 直連 `J2.9` |

`R206–R211` 預設不貼片（DNP），避免排針支線載入 SDMMC 高速訊號。一般除錯優先使用 `J1` 原生 USB Serial/JTAG；若需外接 `J8` 除錯器，斷電取出 SD 卡、停用 SDMMC、補焊 `R206–R209` 後再接。

## 接頭、跳線與 I²C 位址

- **底邊排列（由左至右）**：`RESET (SW1)`、`BOOT (SW2)`、`USB-C (J1)`、`SPK (J20)`、`BAT (J5)`、`5V/GND (J6)`、`UART0 (J11)`、`JTAG OPT (J8)`。
- **右側排列（由上至下）**：microSD (`J21`)、`QWIIC (J15)`（`196.2, 73.5, 270°`）、18-pin 排針 `J3`（`197.0, 84.0` 起）。
- **左排 `J2`**：`GND, V_MCU, EN, 4, 5, 6, 7, 15, 16, 17, 18, 8, 3, 46, 9, 10, 11, GND`。
- **右排 `J3`**：`GND, VBAT_SENSE (IO1), 2, TX (43), RX (44), 42*, 41*, 40*, 39*, 38*, 0, 45, 48*, 47, 21, 14, 13, 12`。
- **`J1` 原生 USB-C**：`GPIO19 (D-)`、`GPIO20 (D+)`，經 `U3 (USBLC6-2SC6)` ESD 保護。`J6` 輸出 `VBUS` 供量測，不可反灌。
- **`JP1–JP7` 跳線**：`JP1 MCU`（**開機必插**）、`JP2 LCD`、`JP3 SENS`、`JP4 SD`、`JP5 MIC`、`JP6 AMP`、`JP7 DIN`。
- **I²C 位址（`SDA=8`、`SCL=18`，`J4`/`J15` 共用）**：
  - `LSM6DS3TR-C (U30)`：`0x6B`
  - `TCA9554PWR (U33)`：`0x20`（`P0=LCD_RST`、`P1=TP_RST`、`P2=LCD_BL`、`P3/P4=VOL+/VOL-`）
- **`J10`（15-pin GH1.25，`BM15B-GHS-TBT` / `C5305069`）**：對接 Waveshare `1.85inch Touch LCD Module`（`35079`）與 `1.46inch Touch LCD Module`。依 [Waveshare 官方 GitHub 電路圖 PDF (`P1`)](https://github.com/waveshareteam/1.85inch-Touch-LCD-Module/blob/main/schematic/1.85inch%20Touch%20LCD%20Module.pdf) 核對：**`Pin 10 = TP_RST`、`Pin 14 = LCD_RST`**（註：Waveshare Wiki 文字表格曾誤植兩腳相反，以實際電路圖 PDF 為準）。
- **`J9` I²S**：`GND, 3V3, GPIO4 (BCLK), GPIO5 (LRCLK), GPIO6 (MIC_DATA), GPIO7 (SPK_DATA)`。`U20` 為 `ICS-43434`（左聲道 I²S），`U21` 為 `MAX98357A`。外接麥克風前請先拔除 `JP7`。

## 打樣與驗證

- **疊層與孔徑**：`JLC04161H-3313`、4 層、1.6 mm、HASL；`U1` 中心散熱過孔已加大至 **`0.30 mm`**（無小孔加價）。
- **JLCPCB 備註**：
  ```text
  Single-sided Top SMT only. Keep U1 antenna overhanging top edge clear. Leave R206-R211 DNP and all 2.54mm headers / J5 unpopulated.
  ```
- **驗證報告**（同版本統一產生）：
  - [ERC](verification/ERC.txt)：**`0 Errors、0 Warnings`**
  - [DRC（含原理圖一致性比對）](verification/DRC.txt)：**`0 DRC violations、0 unconnected pads、0 Footprint errors`**
  - 3D 預覽：[top.png](renders/top.png)、[bottom.png](renders/bottom.png)、[preflight.png](renders/preflight.png)
