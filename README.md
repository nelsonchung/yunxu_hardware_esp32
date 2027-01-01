# YUNXU · ESP32-S3 硬體設計（EVT 工程驗證板）

本倉庫存放以 **ESP32-S3-WROOM-1** 為核心的硬體 PCB 設計與打樣輸出檔案，目前定位為 **工程驗證板（Engineering Verification / EVT）**（含 DevBoard V1.0 / V1.1 與 R4 Pro Compact），用於小量打樣與硬體功能、供電、介面及機構驗證。

> **重要說明**：目前所有版本皆為 **裸板工程驗證樣機**，尚未完成實板測試，亦不包含韌體、AI 雲端服務或 SMT 代工取放座標校正。首次上電與電池測試請務必依照各板手冊以限流電源逐項驗證。

---

## 目錄架構

```text
├── hardware/          # 設計原始檔（KiCad / Kelvin 專案與本地封裝庫）
│   ├── devboard-esp32s3/v1.0-evt/
│   ├── devboard-esp32s3/v1.1-evt/
│   ├── devboard-esp32s3/v1.2-evt/
│   ├── devboard-esp32s3/v1.2.1-evt/
│   ├── devboard-esp32s3/v1.2.2-evt/
│   ├── devboard-esp32s3/v1.2.3-evt/
│   └── r4-pro-compact/v1.0-evt/
├── fab/               # 製造輸出（Gerber ZIP、BOM、疊層與板廠說明）
│   ├── devboard-esp32s3/v1.0-evt/{gerber,bom,notes}/
│   ├── devboard-esp32s3/v1.1-evt/{gerber,bom,notes}/
│   ├── devboard-esp32s3/v1.2-evt/{gerber,bom,notes}/
│   ├── devboard-esp32s3/v1.2.1-evt/{gerber,bom,notes}/
│   ├── devboard-esp32s3/v1.2.2-evt/{gerber,bom,notes}/
│   ├── devboard-esp32s3/v1.2.3-evt/{gerber,bom,notes}/
│   └── r4-pro-compact/v1.0-evt/{gerber,bom,notes}/
├── docs/              # 文件、接腳圖、機構圖、渲染預覽與 ERC/DRC 驗證報告
│   ├── devboard-esp32s3/v1.0-evt/{pinmap,renders,verification}/
│   ├── devboard-esp32s3/v1.1-evt/{pinmap,renders,verification}/
│   ├── devboard-esp32s3/v1.2-evt/{pinmap,renders,verification}/
│   ├── devboard-esp32s3/v1.2.1-evt/{pinmap,renders,verification}/
│   ├── devboard-esp32s3/v1.2.2-evt/{pinmap,renders,verification}/
│   ├── devboard-esp32s3/v1.2.3-evt/{pinmap,renders,verification}/
│   └── r4-pro-compact/v1.0-evt/{mechanical,renders,verification}/
└── releases/          # 完整打包的專案歸檔 ZIP
```

---

## 硬體版本總覽

### 1. ESP32-S3 AI DevBoard V1.2.3（工程驗證板 · 最新推薦）

100 × 80 mm 四層全單面貼裝（F.Cu only）。在 V1.2.2 基礎上移除外置 RTC（`U32 PCF85063ATT`、`Y30`、`C303`），改用 **ESP32-S3 內建 RTC + Wi-Fi NTP 校時**。**35 種唯一 LCSC 料號 100% 現貨（`17` Extended / `18` Basic，`ZERO: 0, LOW: 0`）**、`Price cliffs: pass`，**5 裸板 + 全貼 5 片僅 `$198 – $223 USD`（`NT$6,343 – NT$7,143`）**。

* **JLCPCB 裸板打樣檔**：[DevBoard-V1.2.3-JLCPCB.zip](fab/devboard-esp32s3/v1.2.3-evt/gerber/DevBoard-V1.2.3-JLCPCB.zip)
* **Kelvin / KiCad 專案**：[S3.kicad_pro](hardware/devboard-esp32s3/v1.2.3-evt/S3.kicad_pro) · [原理圖](hardware/devboard-esp32s3/v1.2.3-evt/S3.kicad_sch) · [PCB](hardware/devboard-esp32s3/v1.2.3-evt/S3.kicad_pcb)
* **BOM / SMT**：[JLCPCB-SMT-BOM.csv](fab/devboard-esp32s3/v1.2.3-evt/bom/JLCPCB-SMT-BOM.csv)（75 SMT） · [JLCPCB-SMT-CPL.csv](fab/devboard-esp32s3/v1.2.3-evt/bom/JLCPCB-SMT-CPL.csv) · [BOM.csv](fab/devboard-esp32s3/v1.2.3-evt/bom/BOM.csv)
* **手冊與圖面**：[README.md](docs/devboard-esp32s3/v1.2.3-evt/README.md) · [preflight.png](docs/devboard-esp32s3/v1.2.3-evt/renders/preflight.png)
* **驗證報告**：[ERC.txt](docs/devboard-esp32s3/v1.2.3-evt/verification/ERC.txt)（0 Err / 0 Warn） · [DRC.txt](docs/devboard-esp32s3/v1.2.3-evt/verification/DRC.txt)（0 violations / 0 unconnected）

### 2. ESP32-S3 AI DevBoard V1.2.2（工程驗證板）

100 × 80 mm 四層全單面貼裝（F.Cu only）。在 V1.2.1 基礎上移除 `U31`（`MAX17048`），改用兩顆 **Basic `100k` 電阻分壓 + `100n` 濾波接至 `GPIO1 (ADC1_CH0)`**（**開 Wi-Fi 仍可量測電池電量，省 `$12.57 USD`**）。**37 種唯一 LCSC 料號 100% 現貨（`19` Extended / `18` Basic，`ZERO: 0, LOW: 0`）**、`Price cliffs: pass`。

* **JLCPCB 裸板打樣檔**：[DevBoard-V1.2.2-JLCPCB.zip](fab/devboard-esp32s3/v1.2.2-evt/gerber/DevBoard-V1.2.2-JLCPCB.zip)
* **Kelvin / KiCad 專案**：[S3.kicad_pro](hardware/devboard-esp32s3/v1.2.2-evt/S3.kicad_pro) · [原理圖](hardware/devboard-esp32s3/v1.2.2-evt/S3.kicad_sch) · [PCB](hardware/devboard-esp32s3/v1.2.2-evt/S3.kicad_pcb)
* **BOM / SMT**：[JLCPCB-SMT-BOM.csv](fab/devboard-esp32s3/v1.2.2-evt/bom/JLCPCB-SMT-BOM.csv)（78 SMT） · [JLCPCB-SMT-CPL.csv](fab/devboard-esp32s3/v1.2.2-evt/bom/JLCPCB-SMT-CPL.csv) · [BOM.csv](fab/devboard-esp32s3/v1.2.2-evt/bom/BOM.csv)
* **手冊與圖面**：[README.md](docs/devboard-esp32s3/v1.2.2-evt/README.md) · [preflight.png](docs/devboard-esp32s3/v1.2.2-evt/renders/preflight.png)
* **驗證報告**：[ERC.txt](docs/devboard-esp32s3/v1.2.2-evt/verification/ERC.txt)（0 Err / 0 Warn） · [DRC.txt](docs/devboard-esp32s3/v1.2.2-evt/verification/DRC.txt)（0 violations / 0 unconnected）

### 3. ESP32-S3 AI DevBoard V1.2.1（工程驗證板）

100 × 80 mm 四層全單面貼裝（F.Cu only）。在 V1.2 基礎上移除 **`SW7`**（`TPS63001` RUN 直連 `SYS`，插電即開機）與 **`U40`（`CH340N`）除錯 USB-C 區塊**；換用全現貨 **`ICS-43434`（I²S 麥克風）**、**`LSM6DS3TR-C`（6 軸 IMU，`0x6B`）**、**Basic `3.9k 1%`（`256 / 513 mA`）** 與 **`0.30 mm` `U1` 散熱孔（免小孔加價）**。**38 種唯一 LCSC 料號 100% 有貨（`ZERO: 0, LOW: 0`）**。

* **JLCPCB 裸板打樣檔**：[DevBoard-V1.2.1-JLCPCB.zip](fab/devboard-esp32s3/v1.2.1-evt/gerber/DevBoard-V1.2.1-JLCPCB.zip)
* **Kelvin / KiCad 專案**：[S3.kicad_pro](hardware/devboard-esp32s3/v1.2.1-evt/S3.kicad_pro) · [原理圖](hardware/devboard-esp32s3/v1.2.1-evt/S3.kicad_sch) · [PCB](hardware/devboard-esp32s3/v1.2.1-evt/S3.kicad_pcb)
* **BOM / SMT**：[JLCPCB-SMT-BOM.csv](fab/devboard-esp32s3/v1.2.1-evt/bom/JLCPCB-SMT-BOM.csv)（77 SMT，20 Extended / 18 Basic） · [JLCPCB-SMT-CPL.csv](fab/devboard-esp32s3/v1.2.1-evt/bom/JLCPCB-SMT-CPL.csv) · [BOM.csv](fab/devboard-esp32s3/v1.2.1-evt/bom/BOM.csv)（93 總數）
* **手冊與圖面**：[README.md](docs/devboard-esp32s3/v1.2.1-evt/README.md) · [preflight.png](docs/devboard-esp32s3/v1.2.1-evt/renders/preflight.png) · [DevBoard-V1.2.1.png](docs/devboard-esp32s3/v1.2.1-evt/renders/DevBoard-V1.2.1.png)
* **驗證報告**：[ERC.txt](docs/devboard-esp32s3/v1.2.1-evt/verification/ERC.txt)（0 Err / 0 Warn） · [DRC.txt](docs/devboard-esp32s3/v1.2.1-evt/verification/DRC.txt)（0 violations / 0 unconnected）

### 4. ESP32-S3 AI DevBoard V1.2（工程驗證板）

100 × 80 mm 四層全單面貼裝（F.Cu only）。在 V1.1 基礎上重建乾淨原理圖，新增 **`JP8` 雙檔充電電流選擇（開路 250 mA / 短接 500 mA）**、**`F.Cu` 同層等長 4-bit SDMMC（最大線長差 0.17 mm）**、**`R206–R211` DNP 隔離電阻**、**電源線寬加粗至 `0.6 / 0.35 mm`** 與 **24 mm 寬四層天線淨空區**，並釋出 `GPIO17`。

* **JLCPCB 裸板打樣檔**：[DevBoard-V1.2-JLCPCB.zip](fab/devboard-esp32s3/v1.2-evt/gerber/DevBoard-V1.2-JLCPCB.zip)
* **Kelvin / KiCad 專案**：[S3.kicad_pro](hardware/devboard-esp32s3/v1.2-evt/S3.kicad_pro) · [原理圖](hardware/devboard-esp32s3/v1.2-evt/S3.kicad_sch) · [PCB](hardware/devboard-esp32s3/v1.2-evt/S3.kicad_pcb)
* **BOM / SMT 與板廠說明**：[JLCPCB-SMT-BOM.csv](fab/devboard-esp32s3/v1.2-evt/bom/JLCPCB-SMT-BOM.csv)（92 SMT） · [Optional-DNP.csv](fab/devboard-esp32s3/v1.2-evt/bom/Optional-DNP.csv)（6 DNP） · [BOM.csv](fab/devboard-esp32s3/v1.2-evt/bom/BOM.csv)（110 總數） · [JLCPCB-SMT-Checklist.md](fab/devboard-esp32s3/v1.2-evt/notes/JLCPCB-SMT-Checklist.md)
* **手冊與接腳查詢**：[README.md](docs/devboard-esp32s3/v1.2-evt/README.md) · [Pins.csv](docs/devboard-esp32s3/v1.2-evt/pinmap/Pins.csv)
* **圖面預覽**：[preflight.png](docs/devboard-esp32s3/v1.2-evt/renders/preflight.png) · [DevBoard-V1.2.png](docs/devboard-esp32s3/v1.2-evt/renders/DevBoard-V1.2.png) · [top.png](docs/devboard-esp32s3/v1.2-evt/renders/top.png) · [bottom.png](docs/devboard-esp32s3/v1.2-evt/renders/bottom.png)
* **驗證報告**：[ERC.txt](docs/devboard-esp32s3/v1.2-evt/verification/ERC.txt)（0 Err / 0 Warn） · [DRC.txt](docs/devboard-esp32s3/v1.2-evt/verification/DRC.txt)（0 violations / 0 unconnected） · [Verification.txt](docs/devboard-esp32s3/v1.2-evt/verification/Verification.txt)（PASS）

### 5. ESP32-S3 AI DevBoard V1.1（工程驗證板）

100 × 80 mm（仍在 JLCPCB 100×100 mm 特價級距內）四層矩形開發驗證板，沿用 V1.0 全部電路並改為 **全單面貼裝（F.Cu only，0 顆背面元件）**、將 `J3` 18 腳位與 9 組跳線完整名稱全數印在正面絲印、`J21` microSD 卡槽貼齊上板邊無干涉，並拉寬雙 USB-C 間距至 44 mm。

* **JLCPCB 裸板打樣檔**：[DevBoard-V1.1-JLCPCB.zip](fab/devboard-esp32s3/v1.1-evt/gerber/DevBoard-V1.1-JLCPCB.zip)
* **Kelvin / KiCad 專案**：[S3.kicad_pro](hardware/devboard-esp32s3/v1.1-evt/S3.kicad_pro) · [PCB](hardware/devboard-esp32s3/v1.1-evt/S3.kicad_pcb)
* **BOM 與板廠說明**：[BOM.csv](fab/devboard-esp32s3/v1.1-evt/bom/BOM.csv)（108 料位，全部 Side=F） · [Stackup.txt](fab/devboard-esp32s3/v1.1-evt/notes/Stackup.txt) · [JLCPCB.txt](fab/devboard-esp32s3/v1.1-evt/notes/JLCPCB.txt)
* **手冊與接腳查詢**：[README.md](docs/devboard-esp32s3/v1.1-evt/README.md) · [Pins.csv](docs/devboard-esp32s3/v1.1-evt/pinmap/Pins.csv)
* **圖面預覽**：[preflight.png](docs/devboard-esp32s3/v1.1-evt/renders/preflight.png) · [DevBoard-V1.1.png](docs/devboard-esp32s3/v1.1-evt/renders/DevBoard-V1.1.png) · [top.png](docs/devboard-esp32s3/v1.1-evt/renders/top.png) · [bottom.png](docs/devboard-esp32s3/v1.1-evt/renders/bottom.png)
* **驗證報告**：[DRC.txt](docs/devboard-esp32s3/v1.1-evt/verification/DRC.txt)（0 violations / 0 unconnected） · [Verification.txt](docs/devboard-esp32s3/v1.1-evt/verification/Verification.txt)（PASS，Paste,Bot 空層）

### 6. ESP32-S3 AI DevBoard V1.0（工程驗證板）

80 × 60 mm 四層矩形開發驗證板，引出雙 USB-C、顯示器、音訊、感測器、microSD、擴充排針與 9 組隔離跳線／14 個裸銅測試點，方便逐支路除錯與量測電流。

* **JLCPCB 裸板打樣檔**：[DevBoard-V1.0-JLCPCB.zip](fab/devboard-esp32s3/v1.0-evt/gerber/DevBoard-V1.0-JLCPCB.zip)
* **完整專案壓縮包**：[ESP32-S3-AI-DevBoard-V1.0.zip](releases/ESP32-S3-AI-DevBoard-V1.0.zip)
* **Kelvin / KiCad 專案**：[S3.kicad_pro](hardware/devboard-esp32s3/v1.0-evt/S3.kicad_pro) · [原理圖](hardware/devboard-esp32s3/v1.0-evt/S3.kicad_sch) · [PCB](hardware/devboard-esp32s3/v1.0-evt/S3.kicad_pcb)
* **BOM 與板廠說明**：[BOM.csv](fab/devboard-esp32s3/v1.0-evt/bom/BOM.csv)（115 料位） · [Stackup.txt](fab/devboard-esp32s3/v1.0-evt/notes/Stackup.txt) · [JLCPCB.txt](fab/devboard-esp32s3/v1.0-evt/notes/JLCPCB.txt)
* **手冊與接腳查詢**：[README.md](docs/devboard-esp32s3/v1.0-evt/README.md) · [Pins.csv](docs/devboard-esp32s3/v1.0-evt/pinmap/Pins.csv) · [PinMap.html](docs/devboard-esp32s3/v1.0-evt/pinmap/PinMap.html)
* **圖面預覽**：[preflight.png](docs/devboard-esp32s3/v1.0-evt/renders/preflight.png) · [DevBoard.png](docs/devboard-esp32s3/v1.0-evt/renders/DevBoard.png) · [top.png](docs/devboard-esp32s3/v1.0-evt/renders/top.png) · [bottom.png](docs/devboard-esp32s3/v1.0-evt/renders/bottom.png)
* **驗證報告**：[ERC.txt](docs/devboard-esp32s3/v1.0-evt/verification/ERC.txt)（0 Err / 0 Warn） · [DRC.txt](docs/devboard-esp32s3/v1.0-evt/verification/DRC.txt)（0 violations / 0 unconnected） · [Verification.txt](docs/devboard-esp32s3/v1.0-evt/verification/Verification.txt)（PASS）

### 7. R4 Pro Compact（圓形工程樣機）

直徑 60 mm 圓形四層雙面貼裝開發主板，透過三支 M2 隔柱直接對接 Waveshare 1.85" 圓形觸控螢幕背面。

* **JLCPCB 裸板打樣檔**：[R4-Compact-A-JLCPCB.zip](fab/r4-pro-compact/v1.0-evt/gerber/R4-Compact-A-JLCPCB.zip)
* **完整專案壓縮包**：[R4-Compact-A-Kelvin.zip](releases/R4-Compact-A-Kelvin.zip)
* **Kelvin / KiCad 專案**：[S3.kicad_pro](hardware/r4-pro-compact/v1.0-evt/S3.kicad_pro) · [原理圖](hardware/r4-pro-compact/v1.0-evt/S3.kicad_sch) · [PCB](hardware/r4-pro-compact/v1.0-evt/S3.kicad_pcb)
* **BOM 與板廠說明**：[BOM.csv](fab/r4-pro-compact/v1.0-evt/bom/BOM.csv) · [stackup.txt](fab/r4-pro-compact/v1.0-evt/notes/stackup.txt) · [JLCPCB.txt](fab/r4-pro-compact/v1.0-evt/notes/JLCPCB.txt)
* **手冊與機構圖**：[README.md](docs/r4-pro-compact/v1.0-evt/README.md) · [Assembly.html](docs/r4-pro-compact/v1.0-evt/mechanical/Assembly.html) · [Assembly.png](docs/r4-pro-compact/v1.0-evt/mechanical/Assembly.png) · [Mounting.svg](docs/r4-pro-compact/v1.0-evt/mechanical/Mounting.svg)
* **圖面預覽**：[Preflight.png](docs/r4-pro-compact/v1.0-evt/renders/Preflight.png) · [PCB.png](docs/r4-pro-compact/v1.0-evt/renders/PCB.png) · [Top.png](docs/r4-pro-compact/v1.0-evt/renders/Top.png) · [Bottom.png](docs/r4-pro-compact/v1.0-evt/renders/Bottom.png)
* **驗證報告**：[ERC.txt](docs/r4-pro-compact/v1.0-evt/verification/ERC.txt)（0 Err / 0 Warn） · [DRC.txt](docs/r4-pro-compact/v1.0-evt/verification/DRC.txt)（0 violations / 0 unconnected） · [verification.txt](docs/r4-pro-compact/v1.0-evt/verification/verification.txt)（PASS）

---

## 工程驗證注意事項

* 各版本皆採用自訂被動符號，ERC / DRC 通過不代表已驗證電源方向、時序、訊號完整性或射頻性能。
* 僅上傳對應的 `*-JLCPCB.zip` 作裸板打樣；4 層板規格為 `JLC04161H-3313`（標稱 1.6 mm）。
* 電池充電（MCP73831）、升降壓（TPS63001）、L1 電感規格、USB 差分阻抗、QSPI 長線與 Waveshare 1.85" 螢幕腳位（第 10／14 腳定義）均須在實板打樣後逐項核對與量測。

## 授權

請參閱 [LICENSE](LICENSE)。
