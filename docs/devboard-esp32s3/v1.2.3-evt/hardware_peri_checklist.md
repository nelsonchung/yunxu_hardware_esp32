# V1.2.3 EVT 周邊採購與對接檢查清單（Hardware Peripheral Checklist）

本文件整理 `v1.2.3-evt` 開發板搭配的周邊商品連結、接頭相容性與開工前檢查項目。

---

## 1. LCD 觸控螢幕模組（可直接對插 `J10`）

`v1.2.3-evt` 的 `J10` 已對齊 **Waveshare 15-pin GH1.25（QSPI + I²C 觸控）** 官方電路圖 PDF（[1.85inch Touch LCD Module.pdf](https://github.com/waveshareteam/1.85inch-Touch-LCD-Module/blob/main/schematic/1.85inch%20Touch%20LCD%20Module.pdf) 連接器 `P1`：**`Pin 10 = TP_RST`、`Pin 14 = LCD_RST`**）。購買純螢幕模組後，**使用隨附的 15-pin GH1.25 排線直接對插即可，免焊接**。

> 註：Waveshare Wiki 頁面文字表格曾將 `Pin 10` 與 `Pin 14` 誤植相反，實際出貨模組應以 GitHub 官方電路圖 PDF 為準。

| 型號 | 規格 / 驅動晶片 | 與 `J10` 相容 | 購買與參考連結 |
| :--- | :--- | :---: | :--- |
| **Waveshare `1.85inch Touch LCD Module`**（SKU `35079`） | 360×360 圓形 IPS、`ST77916` (QSPI) + `CST816S` (I²C 觸控)、附 15-pin GH1.25 線材 | ✅ 直接對插 | [Waveshare 官方商品頁](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQFzd0TwNgIe-q2QNbaYJsThhlDs5IYL6dzxxsIIiKkiXtc7qCELKRvUmLkfB_kaVwSHopesLNJNlueL1Rpjknfatv_Kw8eKUZ4hMI_TweX2hfBh2A9cVuLTM6htSEEPJbHiAX2KDqZY76nB) / [Waveshare Wiki](https://www.waveshare.com/wiki/1.85inch_Touch_LCD_Module) / [iCShop 頁面 1](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQFoYQlmW5XjBWOjefaswZCk9UchhoX9ChFVGAAqso0zYwbpNWSeNZz8zUBaogwKo19xhNyJNx8M_st7ahXKVxT2wBC6OOG9rkrGEMn4tSge1AmwagzkOhP64jmk2HpZlEg1gyCfLEKsOQ==) / [iCShop 頁面 2](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQFwrK-QnJvXUe6RZxAAMKcJLTOLwYpus_hjbMK9bfjVqOz1eI_byOJ62ifPZoY06cjRdogxnUg52fOPEW9AmO2aLhHQ0SfLbMDyLvHPURntjJW_65ANg-lRrThJLy6zOJH3qQUMqQ==) |
| **Waveshare `1.46inch Touch LCD Module`** | 412×412 圓形 IPS、`SPD2010` (QSPI + I²C 觸控)、附 GH1.25 與 FFC 線材 | ✅ 直接對插 | [Waveshare 商品頁](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQENbcmpcCb6T9hV4MaaVH_YlEHNTLXoI7KH7O7hCxQY4YWj-15GxTdhUOWWdxJqSItbAXQ_XlraiaXycaOQO_vIVyjPQJjbTr7VKpETnCdx5FOVojNtDRniv4p4reiHSrisXy9ya-ObxtHHFIw=) / [iCShop 商品頁](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQGcFmlY1mncJMEfQfaicDyo4xXe9ox6_G9GSr7D2dZTlMW52B7wQZGhJzJBLy-JLcIk53x3MTybSChNLpXJqNkWwA1j82KRw6yV6VnlrFV0Re4pj8AdVVCre0XHpFhL85743VWl1HH_A==) |

> **下單辨識技巧**：純螢幕模組的背面也會有一片小圓形轉接板（電源轉換、背光驅動與 GH1.25/FPC 座），只要確認標題**不含 `ESP32-S3-` 或 `RP2350-`** 就不會買成整合型開發板。

---

## 2. 不相容／僅參考用螢幕（避免誤買）

| 商品連結 | 實際品項 | 說明 |
| :--- | :--- | :--- |
| [iCShop `388320200167`](https://www.icshop.com.tw/products/388320200167) | Waveshare `ESP32-S3-Touch-LCD-1.85` 開發板 | ❌ 已內建 ESP32-S3 的一體式開發板，非純螢幕模組 |
| [iCShop `368031700011`](https://www.icshop.com.tw/products/368031700011) | Waveshare 1.28 吋圓形 LCD（MPN `19192`，`GC9A01` / 4-line SPI） | ⚠️ 為 **PH2.0 8-pin、無觸控、非 QSPI**；不能直插 `J10`，僅能用杜邦線接兩側 `J2`/`J3` GPIO 排針 |

---

## 3. 主板連接座參考（`J10`：15-pin GH1.25）

JLCPCB SMT 已包含貼焊 `J10`（不需自行購買或焊接）。

- **料號**：`BM15B-GHS-TBT`（LCSC：`C5305069`）
- **尺寸**：22.0 × 4.3 × 4.1 mm（插上線頭後總高約 7.3 mm），間距 1.25 mm，帶卡扣防呆
- **連結**：
  - [JLCPCB 零件頁面（BM15B-GHS-TBT / C5305069）](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQGwspU4u-nk0_H3IUpOAefiM2Ebtk6WvPVAuWQQSVXSC-YH8IbnPzfzIAGySY9BTZbyzk38uxJx52VkFjUwZfCcMVly4bWhhzapu__RscaIKSoXqC5hjb1QWoHJ9hKSiNJyQVpStQk1THHBwj9s1Xk-idOt)
  - [DigiKey 規格與實物照（BM15B-GHS-TBT）](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQHs5UXkah7fDVnYbtzlmm5RKyOdptgdotNCUnI1_KuSctWX0ENyylE-S2Nd_3c_Cin_ngIf_qYRYMkBaTZg-ixCFkh8ZspplOQrkYG5KUqUEAvCG_qVYXSnVxBvdhATSfFICoEJfYO6Nqpb2IvljfCMxdAdoctjbqp6HHX)
  - [JST 官方 GH 系列頁面](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQHBtutsHSgB9FkGhASmc9iFFcYjpg4JdL2yvKWQrsupTbCqIndobsiNieXdrJE-fkb9CtjDvO4wtpg2hQiFzdjqTYM8_OtPVdGYkJMlabWuwrWjmae18_ZwhkNT58wgmAlSrE8K8IkXAqlLI5XqQ==)

### `J10` 腳位定義（Pin 1–15）

| Pin | 網路名稱 | 功能 | Pin | 網路名稱 | 功能 |
| :---: | :--- | :--- | :---: | :--- | :--- |
| 1 | `V_LCD` | 3.3V 電源（經 `JP2` 跳線） | 9 | `TE` | 未接（NC） |
| 2 | `GND` | 接地 | **10** | **`TP_RST`** | 觸控重置（由 `TCA9554` 控制） |
| 3 | `LCD_D0` | QSPI IO0 | 11 | `LCD_BL` | 背光控制 |
| 4 | `LCD_D1` | QSPI IO1 | 12 | `IO8` | 觸控 I²C `SDA` |
| 5 | `LCD_D2` | QSPI IO2 | 13 | `IO18` | 觸控 I²C `SCL` |
| 6 | `LCD_D3` | QSPI IO3 | **14** | **`LCD_RST`** | LCD 重置（由 `TCA9554` 控制） |
| 7 | `LCD_CLK` | QSPI 時脈 | 15 | `TP_INT` | 觸控中斷 |
| 8 | `LCD_CS` | LCD 片選 | — | — | — |

---

## 4. 收到板子後開工 Checklist

- [ ] **LCD 排線**：使用模組原裝 15-pin GH1.25 線材，確認防呆卡扣朝向正確、`Pin 1` 對 `Pin 1` 插入 `J10`。
- [ ] **電源跳線帽**：確認 **`JP2` (`LCD`)**、`JP1` (`MCU`)、`JP3` (`SENS`)、`JP4` (`SD`)、`JP5` (`MIC`)、`JP6` (`AMP`)、`JP7` (`DIN`) 依測試需求插上 2.54 mm 短路帽。
- [ ] **自行手焊配件**（未納入 JLCPCB SMT，預估 `~NT$450`）：
  - [ ] 2.54 mm 排針（`J2`、`J3`、`J6`、`J8`、`J9`、`J11`、`J14` 與 `JP1–JP8`）
  - [ ] `J5`（`BAT` 電池座）
- [ ] **外接周邊**：
  - [ ] 喇叭（接底邊 `J20` `SPK`，JST GH/SH 2-pin `BM02B-SRSS-TB`）
  - [ ] 3.7V 鋰電池（接底邊 `J5` `BAT`）
  - [ ] microSD 卡（插右上角 `J21`，支援 4-bit SDMMC）
  - [ ] 如有 Qwiic/STEMMA QT I²C 模組，接左上 `J4` 或右側板邊 `J15`
- [ ] **韌體初始化提醒**：開機時先透過 I²C 操作 **`TCA9554`** 將 `LCD_RST` / `TP_RST` 重置拉高，再初始化 `ST77916`（或 `SPD2010`）QSPI 顯示與觸控驅動。
