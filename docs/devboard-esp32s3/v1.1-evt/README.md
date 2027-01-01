# YUNXU · ESP32-S3 AI DevBoard V1.1（工程驗證板 · 100×80 mm 全單面貼裝）

> **定位說明**：本版為 **V1.1 工程驗證板（EVT）**，沿用 V1.0 全部電路與腳位定義，但將板尺寸自 `80 × 60 mm` 放大至 **`100 × 80 mm`**（仍在 JLCPCB `100 × 100 mm` 特價打樣級距內），並完成 **全單面貼裝（F.Cu only，0 顆背面元件）** 與多項除錯／機構／絲印改善。

## 相較 V1.0 的主要改善

1. **升級為 4-bit SDMMC（移除衝突排針與按鍵）**
   - `J21` microSD 卡槽升級為 **4-bit SDMMC**：`CLK=GPIO38`、`CMD=GPIO39`、`D0=GPIO40`、`D1=GPIO15`、`D2=GPIO16`、`D3=GPIO17`（均保留 10k 上拉電阻）。
   - 移除與 `GPIO15/16/17` 衝突的 `J7`（SPI TFT）、`J12`（UART1）、`J13`（TWAI）、`SW3/SW4`（+ `R56/R57`），減少 GPIO 共用與誤接風險。
2. **電源與 LED 參數優化**
   - `R9` 改為 **`2k 1%`**（`MCP73831` 充電電流提升至 **`500 mA`**，建議搭配 ≥ 500 mAh 單節鋰電池）。
   - `R8`（VBUS 洩放電阻）改為 **`10k`**（待機耗電由 2.27 mA 降至 0.5 mA）。
   - `R21/R22`（RGB 綠／藍燈限流電阻）改為 **`100R`**，提升 3.3V 下的亮度表現。
3. **板幅放大至 `100 × 80 mm`（仍在 JLCPCB `100 × 100 mm` 特價級距內）**
   - 裸板打樣價格幾乎不變，同時大幅改善佈線餘裕（自動佈線從 >100 s 縮短為 ~20 s，總過孔數由 379 孔降至 323 孔）。
2. **全單面貼裝（Single-Sided SMT）**
   - 原先位於背面的 26 顆元件（`U21 MAX98357A`、`U30 QMI8658C`、`U31 MAX17048`、`U32 PCF85063ATT`、`U33 TCA9554`、`Y30` 及其周邊被動元件）**全數移回正面 F.Cu**。
   - `B_Paste.gbp` 為空層（已由驗證腳本確認），方便加熱台手焊、示波器探棒量測與未來單面 SMT 代工。
3. **J3 右側 18 腳排針改為正面絲印**
   - `J2`（左側 1×18）與 `J3`（右側 1×18）均貼齊板邊（`x=3.0` / `x=97.0 mm`），**所有 18 個腳位名稱直接印在正面 `F.SilkS`**，除錯時無需再翻板對照。
4. **9 組跳線改用完整功能名稱**
   - 取消單字母縮寫，直接印出：`MCU*`（JP1）、`LCD`（JP2）、`SENS`（JP3）、`SD`（JP4）、`MIC`（JP5）、`AMP`（JP6）、`DIN*`（JP7）、`RX`（JP40）、`TX`（JP41），並以 `*` 標示預設建議短接的跳線。
5. **天線側邊留白與禁佈區**
   - `U1`（ESP32-S3-WROOM-1）置中靠上（`x=42, y=7.5 mm`），`J7`/`J8`/`J15` 等高速／外接介面排針向右拉開距離，`J2`/`J3` 排針自 `y=14 mm` 起算，降低插接杜邦線對天線的干擾風險。
6. **microSD 卡槽與 Qwiic 連接器間距改善**
   - `J21` microSD 卡槽與右側 `J3`、`J15` Qwiic 均留有充裕操作與返修空間。
7. **底部雙 USB-C、開關與按鍵空間大幅拉寬**
   - `J1` 原生 USB-C（`x=30`）與 `J40` CH340N 除錯 USB-C（`x=74`）中心距由 36 mm 拉寬至 **44 mm**，較粗的 Type-C 線殼不再干涉 `SW1 RESET`、`SW2 BOOT`、`SW7 POWER OFF/ON`、`J6 5V`、`J5 BAT`、`SW3 U1`、`SW4 U2`。
8. **電源區與類比／顯示區隔離**
   - `J10` 15P GH1.25 螢幕排線周圍乾淨空曠，下方不再隱藏 QFN 晶片。
   - `TPS63001` / `L1` / `MCP73831` 電源區獨立配置於中下方（`x=35..60, y=51..69`），與左側音訊區（`INMP441` / `MAX98357A`）及上方感測器區（`QMI8658C` / `PCF85063ATT`）自然分離。
9. **零違規 DRC**
   - `Found 0 DRC violations`（0 error / 0 warning）、`Found 0 unconnected pads`、`Found 0 Footprint errors`，包含絲印與焊盤（`silk_over_copper` / `silk_overlap`）皆已清零。

## 製造與檔案位置

- **Kelvin / KiCad 專案**：`hardware/devboard-esp32s3/v1.1-evt/S3.kicad_pro` / `S3.kicad_pcb`
- **JLCPCB 裸板 Gerber ZIP**：`fab/devboard-esp32s3/v1.1-evt/gerber/DevBoard-V1.1-JLCPCB.zip`
- **BOM（115 料位，全部 Side=F）**：`fab/devboard-esp32s3/v1.1-evt/bom/BOM.csv`
- **板廠預檢紀錄**：`fab/devboard-esp32s3/v1.1-evt/notes/JLCPCB.txt`
- **腳位表**：`docs/devboard-esp32s3/v1.1-evt/pinmap/Pins.csv`
- **渲染圖**：`docs/devboard-esp32s3/v1.1-evt/renders/`（`preflight.png`、`top.png`、`bottom.png`、`DevBoard-V1.1.png`）
- **驗證報告**：`docs/devboard-esp32s3/v1.1-evt/verification/DRC.txt`、`Verification.txt`

> **注意事項**：V1.1 仍為工程驗證板（EVT），尚未經實板測試，且 BOM 尚未補齊 LCSC 料號與 SMT 旋轉角度校正（請於 JLCPCB 3D 預覽中確認）。上電與電池安全規範同 [V1.0 手冊](../../v1.0-evt/README.md)。
