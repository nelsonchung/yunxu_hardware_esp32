# R4 Pro Compact 圓形開發主板 · 工程樣機

Compact A 僅修改 J4 的 Qwiic 絲印及位置，電路與機構沿用 Compact。

用 Kelvin 開啟 S3.kicad_pro，保留同層本地庫。上傳 JLCPCB 裸板時只使用獨立 Gerber ZIP。建議 FR-4，直徑 60 mm，四層 JLC04161H-3313，標稱 1.6 mm，外層 1 oz、內層 0.5 oz。由上至下為訊號與地、GND、3V3、訊號與地。留意模組伸出板邊，天線及 microSD 禁佈區固定在板上，移動零件時需同步移動。0.20 mm 模組散熱孔可能加價。無元件位號絲印，BOM 以左上外接方框為座標原點。尚未核對代工貼片料號及貼片旋轉角度。

## 螢幕安裝
以主板元件面朝自己、USB 向下為準。螢幕背面面向主板背面，將原廠背視圖逆時針旋轉 90°，單一螺柱在左、另兩個在右，韌體同步調整畫面和觸控座標。H1、H2、H3 為 Ø2.4 mm 非金屬化孔，圓心為原點，向右與向下為正，座標 (-21,0)、(14.85,-14.85)、(14.85,14.85) mm。可先按實際大小列印 Mounting.svg，確認 20 mm 比例尺。
建議試裝三支 M2 公母隔柱，柱身 12 mm，外徑不超過 4 mm。先確認公牙長度不超過原廠螺孔可用深度，勿頂到玻璃。先將隔柱鎖上模組，再接好兩板間的 GH 線，避開天線和麥克風孔。由主板元件面以小頭 M2 螺絲固定，螺絲長度依板厚與隔柱有效牙深選定。依原廠 4 mm 螺柱估算，兩 PCB 間距約 16 mm。線束彎曲空間、插頭高度及螺紋尚需實物試裝。天線伸出圓板，外殼勿以 60 mm 作整機最大外徑。
本版雙面貼裝，J10、I²C 晶片及音訊放大器位於背面，BOM 的 F/B 代表元件面與螢幕側。H1–H3 僅為板上機械特徵，不需採購電子料。原廠圖面 https://github.com/waveshareteam/1.85inch-Touch-LCD-Module/blob/main/dimensions/1_85inch_touch_lcd_module.pdf

## 另購與線束
- Waveshare 1.85inch Touch LCD Module 圓形觸控版，360×360，ST77916 + CST816S。搭配短的 JST-GH 1.25 mm 15 芯雙端線，依兩側 1→1 至 15→15 核對導通。不要接另一塊 ESP32 主板或直接接裸屏 FPC。螢幕直接以三支 M2 隔柱固定在主板背面。PCB.png 使用部分替代模型，Assembly.html 為可旋轉拆解示意圖，不含線束與焊接元件。
- J10 依序為 1 3V3、2 GND、3–6 LCD D0–D3、7 CLK、8 CS、9 TE 留空、10 TP_RST、11 BL、12 SDA、13 SCL、14 LCD_RST、15 TP_INT。官方電路圖與商品頁的 10、14 相反。上電前核對版本，必要時在韌體互換 P0、P1。背光先保持關閉，低速驗證顯示後再提高 QSPI 時鐘。
- J20 用 JST-SH 1.0 mm 2 芯線接 8Ω 2W 喇叭。1 SPK+、2 SPK−，兩端都不能接地。2W 是喇叭額定值，非保證輸出功率。U20 底部 0.50 mm 麥克風聲孔須保持暢通。另購 microSD 卡。
- J5 JST-PH 2.0 mm，1 BAT+、2 GND。只用自帶保護、額定 3.7V、截止 4.2V、允許 100mA 充電的單節鋰電池。先用電表核對極性。無反接保護、電芯溫度監測或板上獨立電芯保護。拔 USB 後仍由電池供電。J6 1 為 USB 5V 輸出、2 GND，禁止反灌，電池模式無 5V 升壓。

## 韌體腳位（GPIO）
- ESP32-S3-WROOM-1-N16R8，16 MB Flash、8 MB Octal PSRAM。保留 35–37。USB D− 19、D+ 20。下載時按住 BOOT，按放 RESET 再放開 BOOT。
- LCD D0–D3 為 12、13、14、21。CLK 47，CS 48。觸控 IRQ 41。TCA9554 0x20 的 P0 LCD_RST、P1 TP_RST、P2 BL。先設輸出鎖存器低三位為 011，再把低三位設為輸出，分別重置後再開啟背光。
- I²C 與 Qwiic 共用 SDA 8、SCL 18，3.3V，板上各 4.7k 上拉。QMI8658C 0x6A、MAX17048 0x36、PCF85063ATT 0x51。感測器輪詢，電量計由電池供電。RTC 使用 32.768kHz、7pF 晶體，兩種電源全斷後需校時。
- I²S 共用 BCLK 4、LRCLK 5，INMP441 資料輸入 6，MAX98357A 資料輸出 7。左聲道，立體聲幀 64 BCLK。SDMMC 1-bit CLK 38、CMD 39、DAT0 40。共陽 RGB 紅綠藍 9、10、11，低有效。
- USB 朝下，下方 J2 由左向右 3V3、EN、15、16、17、18、8、GND。左側 J3 由上向下 為 GND、1、2、TX43、RX44、42、0、3V3。兩排均向主板元件面插接。

## 打樣驗證範圍
Kelvin 自訂被動符號 ERC 與 PCB 連線比對不驗證電源方向、時序或性能。GERBER 是工程試板。先不接電池與螢幕，以限流電源測試供電，使用電池模擬器驗證 MCP73831 充電截止、電流及切換。檢測 TPS63001 的負載瞬態、電源溫升、音訊峰值和 Wi-Fi 同時運作的電流預算，未驗證前避免無人看管充電。需實測 USB 阻抗、LCD 線束、卡槽機構、麥克風與 RF。BOM 的 L1 採購前確認封裝及飽和電流。未含韌體、AI 服務、外殼或整機認證。

## 參考
- https://www.waveshare.com/product/1.85inch-touch-lcd-module.htm
- https://github.com/waveshareteam/1.85inch-Touch-LCD-Module/blob/main/schematic/1.85inch%20Touch%20LCD%20Module.pdf
- https://www.ti.com/lit/ds/symlink/tps63001.pdf
- https://www.microchip.com/en-us/product/MCP73831
- https://jlcpcb.com/features/4-layer-pcb
