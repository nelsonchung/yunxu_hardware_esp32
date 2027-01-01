# V1.2 貼裝與下單檢查

1. 裸板只用 [Gerber](../gerber/DevBoard-V1.2-JLCPCB.zip)。確認 100 × 80 mm、四層、JLC04161H-3313、1.6 mm、單面貼裝。兩組 USB-C 共八個鍍通槽，另有四個 M3 孔。
2. 正面 SMT 上傳 [92 位號 BOM](../bom/JLCPCB-SMT-BOM.csv) 與 [對應 CPL](../bom/JLCPCB-SMT-CPL.csv)。這兩份已排除手焊、測試點、安裝孔及 DNP。完整 110 位號清單見 [BOM](../bom/BOM.csv) 和 [CPL-All](../bom/CPL-All.csv)。Kelvin 原始預檢的缺料號提醒在匯出時產生，正式 SMT 清單已另行配對料號，不代表庫存或廠端轉角已確認。
3. 手焊 18 處，包括 J5 電池座、J2/J3/J6/J8/J9/J11/J14、JP1–JP8 與 JP40/JP41。**JP8 裝排針，出廠不插跳帽**。另有 R206–R211 六個 [DNP 位置](../bom/Optional-DNP.csv)，預設都不貼。
4. 逐項核對下表。CPL 為 mm，以 Gerber 原點為準，Y 軸為負，不能自行歸零。Kelvin 已調整 Q1、U3、U4、U32、U33、U41、U42 共七個封裝角度。更換廠牌後必須重新對 Pin 1，無法從 CAD 座標保證料帶方向。

|位號|核對內容|
|---|---|
|C1、C2、C7|[C13585](https://jlcpcb.com/partdetail/C13585) Samsung CL31A106KBHNNNE，1206、10 µF、50 V X5R（Basic Part，免換料費）。|
|R9、R10|[C2984443](https://jlcpcb.com/partdetail/C2984443)，0603、4.00 kΩ、1%。兩顆都裝。|
|L1|[C520302](https://jlcpcb.com/partdetail/C520302) CR4018-2R2M，2.2 µH，溫升電流 2 A、飽和電流 2.7 A。90°，焊端上下排列。[資料表第 8 頁](https://datasheet.lcsc.com/datasheet/pdf/1d417c98c543d3c5b231d56428a59204.pdf?productCode=C520302#page=8) 建議焊盤 3.7 × 1.1 mm、間距 1.9 mm，本板 3.6 × 1.15 mm、間距 1.8 mm，外跨同為 4.1 mm。首件確認焊端重疊與溫升。|
|U1、J21、J1/J40|天線朝上且超出板邊，microSD 開口向上，USB 開口向下。|
|U20、U21、U30、U31|核對麥克風底部聲孔與定位點，確認 QFN/LGA 第 1 腳、散熱焊盤及阻焊方向。|
|U2、U4、U40、U42、Q1|核對 TPS63001、充電 IC、CH340N、LDO 和 MOSFET 的 Pin 1。U40 角度 90°。|
|D1–D4、U3/U41、U32/U33|確認 LED 極性、D2 陰極朝 SYS，RGB 共陽及防護 IC、時鐘、擴充器的 Pin 1。|
|J4/J15、J10、J20、SW7|核對插口方向、腳序及開關撥桿朝板外。|

首件回板後先不接電池，按 [V1.2 手冊](../../../docs/devboard-esp32s3/v1.2-evt/README.md) 驗證電源。JLCPCB 線上預覽、付款下單與實板測試未執行。
