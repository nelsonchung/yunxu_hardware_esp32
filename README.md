# YUNXU · ESP32-S3 硬體設計（V1.0 工程驗證板）

本倉庫存放以 **ESP32-S3-WROOM-1** 為核心的硬體 PCB 設計與打樣輸出檔案，目前定位為 **V1.0 工程驗證板（Engineering Verification / EVT）**，用於小量打樣與硬體功能、供電、介面及機構驗證。

> **重要說明**：目前兩版設計皆為 **裸板工程驗證樣機**，尚未完成實板測試，亦不包含韌體、AI 雲端服務或 SMT 代工取放座標校正。首次上電與電池測試請務必依照各板手冊以限流電源逐項驗證。

---

## 硬體版本總覽

### 1. ESP32-S3 AI DevBoard V1.0（工程驗證板）

80 × 60 mm 四層矩形開發驗證板，引出雙 USB-C、顯示器、音訊、感測器、microSD、擴充排針與 9 組隔離跳線／14 個裸銅測試點，方便逐支路除錯與量測電流。

* **JLCPCB 裸板打樣檔**：[DevBoard-V1.0-JLCPCB.zip](outputs/DevBoard-V1.0/DevBoard-V1.0-JLCPCB.zip)
* **完整專案壓縮包**：[ESP32-S3-AI-DevBoard-V1.0.zip](outputs/ESP32-S3-AI-DevBoard-V1.0.zip)
* **Kelvin / KiCad 專案**：[S3.kicad_pro](outputs/DevBoard-V1.0/S3.kicad_pro) · [原理圖](outputs/DevBoard-V1.0/S3.kicad_sch) · [PCB](outputs/DevBoard-V1.0/S3.kicad_pcb)
* **清單與接腳查詢**：[BOM.csv](outputs/DevBoard-V1.0/BOM.csv)（115 料位） · [Pins.csv](outputs/DevBoard-V1.0/Pins.csv) · [PinMap.html](outputs/DevBoard-V1.0/PinMap.html)
* **圖面與手冊**：[preflight.png](outputs/DevBoard-V1.0/preflight.png) · [DevBoard.png](outputs/DevBoard-V1.0/DevBoard.png) · [README.md](outputs/DevBoard-V1.0/README.md)
* **驗證報告**：[ERC.txt](outputs/DevBoard-V1.0/ERC.txt)（0 Err / 0 Warn） · [DRC.txt](outputs/DevBoard-V1.0/DRC.txt)（0 violations / 0 unconnected） · [Verification.txt](outputs/DevBoard-V1.0/Verification.txt)（PASS）

### 2. R4 Pro Compact（圓形工程樣機）

直徑 60 mm 圓形四層雙面貼裝開發主板，透過三支 M2 隔柱直接對接 Waveshare 1.85" 圓形觸控螢幕背面。

* **JLCPCB 裸板打樣檔**：[R4-Compact-A-JLCPCB.zip](outputs/R4-Pro-Compact/R4-Compact-A-JLCPCB.zip)
* **完整專案壓縮包**：[R4-Compact-A-Kelvin.zip](outputs/R4-Pro-Compact/R4-Compact-A-Kelvin.zip)
* **Kelvin / KiCad 專案**：[S3.kicad_pro](outputs/R4-Pro-Compact/S3.kicad_pro) · [原理圖](outputs/R4-Pro-Compact/S3.kicad_sch) · [PCB](outputs/R4-Pro-Compact/S3.kicad_pcb)
* **清單與機構圖**：[BOM.csv](outputs/R4-Pro-Compact/BOM.csv) · [Assembly.html](outputs/R4-Pro-Compact/Assembly.html) · [Mounting.svg](outputs/R4-Pro-Compact/Mounting.svg)
* **圖面與手冊**：[Preflight.png](outputs/R4-Pro-Compact/Preflight.png) · [PCB.png](outputs/R4-Pro-Compact/PCB.png) · [README.md](outputs/R4-Pro-Compact/README.md)
* **驗證報告**：[ERC.txt](outputs/R4-Pro-Compact/ERC.txt)（0 Err / 0 Warn） · [DRC.txt](outputs/R4-Pro-Compact/DRC.txt)（0 violations / 0 unconnected） · [verification.txt](outputs/R4-Pro-Compact/verification.txt)（PASS）

---

## 工程驗證注意事項

* 兩版皆採用自訂被動符號，ERC / DRC 通過不代表已驗證電源方向、時序、訊號完整性或射頻性能。
* 僅上傳對應的 `*-JLCPCB.zip` 作裸板打樣；4 層板規格為 `JLC04161H-3313`（標稱 1.6 mm）。
* 電池充電（MCP73831）、升降壓（TPS63001）、L1 電感規格、USB 差分阻抗、QSPI 長線與 Waveshare 1.85" 螢幕腳位（第 10／14 腳定義）均須在實板打樣後逐項核對與量測。

## 授權

請參閱 [LICENSE](LICENSE)。
