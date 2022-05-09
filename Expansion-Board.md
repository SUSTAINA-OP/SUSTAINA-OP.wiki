<h1 id="expansion-board-ver1.1">EN715 ExpansionBoard ver1.1</h1> 

ExpansionBoard ver1.0は，[AVerMedia CarrierBoard EN715](https://professional.avermedia.com/carrier-board/en715/)の20-pin Expansion headerにピンソケットで取り付ける拡張ボードです．

この拡張ボードには，USB Mini-Bコネクタを入力ポートとしてUSB Aコネクタ4ポートに増設するUSB-HUB，通信方法をボードのショートランドで選択できる[Strawberry Linux MPU-9250 9軸センサモジュール](https://strawberry-linux.com/catalog/items?code=12250)が実装されています．

<h2 id="data">Data</h2>

ExpansionBoard ver1.1に関する開発データは [SUSTAINA-OP/electronics/EN715_ExpansionBoard_ver1_1](https://github.com/citbrains/SUSTAINA-OP/tree/master/electronics/EN715_ExpansionBoard_ver1_1)のディレクトリに格納されています．

格納されているデータは下記の通りです．

- [libraries](https://github.com/citbrains/SUSTAINA-OP/blob/master/electronics/EN715_ExpansionBoard_ver1_1/EN715_ExpansionBoard_ver1_1.brd) : Eagle ライブラリ

- [EN715_ExpansionBoard_ver1_1.brd](https://github.com/citbrains/SUSTAINA-OP/blob/master/electronics/EN715_ExpansionBoard_ver1_1/EN715_ExpansionBoard_ver1_1.sch) : Eagle パターン設計データ

- [EN715_ExpansionBoard_ver1_1.sch](https://github.com/citbrains/SUSTAINA-OP/blob/master/electronics/StartStopSwitch_ver3_0/StartStopSwitch_Ver3_0.sch) : Eagle 回路図設計データ

- [EN715_ExpansionBoard_ver1_1_2022-04-26.zip](https://github.com/citbrains/SUSTAINA-OP/blob/master/electronics/EN715_ExpansionBoard_ver1_1/EN715_ExpansionBoard_ver1_1_2022-04-26.zip) : 基板発注用データ

- [brd.png](https://github.com/citbrains/SUSTAINA-OP/blob/master/electronics/EN715_ExpansionBoard_ver1_1/brd.png) : Eagle パターンイメージ
  
  <img src="https://github.com/citbrains/SUSTAINA-OP/blob/master/electronics/EN715_ExpansionBoard_ver1_1/brd.png" width="320px">

- [brd_bottom.png](https://github.com/citbrains/SUSTAINA-OP/blob/master/electronics/EN715_ExpansionBoard_ver1_1/brd_bottom.png) : Eagle ボード上面イメージ
  
  <img src="https://github.com/citbrains/SUSTAINA-OP/blob/master/electronics/EN715_ExpansionBoard_ver1_1/brd_bottom.png" width="320px">

- [brd_top.png](https://github.com/citbrains/SUSTAINA-OP/blob/master/electronics/EN715_ExpansionBoard_ver1_1/brd_top.png) : Eagle ボード底面イメージ
  
  <img src="https://github.com/citbrains/SUSTAINA-OP/blob/master/electronics/EN715_ExpansionBoard_ver1_1/brd_top.png" width="320px">

- [sch.png](https://github.com/citbrains/SUSTAINA-OP/blob/master/electronics/EN715_ExpansionBoard_ver1_1/sch.png) : Eagle 回路図イメージ
  
  <img src="https://github.com/citbrains/SUSTAINA-OP/blob/master/electronics/EN715_ExpansionBoard_ver1_1/sch.png" width="320px">

<h2 id="partslist">Partslist</h2>

作成に必要な部品は下記の通りです．

Eagle Num|Q'ty|Parts Name|Name
-- | -- | -- | --
  | 1 | [6604S-40](https://akizukidenshi.com/catalog/g/gP-01591/) | 丸ピンＩＣ用ソケット　（シングル４０Ｐ）　１×４０
  | 1 | [PHA-1x40SG](https://akizukidenshi.com/catalog/g/gC-06631/) | 細ピンヘッダ　１×４０　（黒）
C1, C2, C3 | 3 | [GRM188R6YA106MA73](https://akizukidenshi.com/catalog/g/gP-13161/) | チップ積層セラミックコンデンサー 10μF35V X5R 1608
C4 | 1 | [GRM188B11H103KA01](https://akizukidenshi.com/catalog/g/gP-13387/) | チップ積層セラミックコンデンサー 0.01μF50V B 1608
C5, C6 | 2 | [C1608C0G1H220J080AA](https://www.mouser.jp/ProductDetail/TDK/C1608C0G1H220J080AA?qs=NRhsANhppD%2FvEAPMU6eN6g%3D%3D) | 積層セラミックコンデンサ MLCC - SMD/SMT 0603 50VDC 22pF 5% C0G 0.8mm
CH1 | 1 | [FH-2x10SG](https://akizukidenshi.com/catalog/g/gC-00083/) | ピンソケット　（メス）　２×１０　（２０Ｐ）
CR1 | 1 | [FA238V 12.000000MHz](https://akizukidenshi.com/catalog/g/gP-05225/) | 表面実装型クリスタル(水晶発振子) 12MHz
D1, D2, D3, D4, D5, D6, D7, D8, D9, D10 | 10 | [CG0603MLC-05E](https://www.mouser.jp/ProductDetail/Bourns/CG0603MLC-05E?qs=lDok7oSghXVLNKMK69q%252BFQ%3D%3D) | ESDサプレッサ/ TVSダイオード Chip Guard 0603 5 Volts
F1 | 1 | [MF-MSMF050-2](https://www.mouser.jp/ProductDetail/Bourns/MF-MSMF050-2?qs=t3shhpq1i1DZ7OBD5kLNoA%3D%3D) | リセッタブルヒューズ - PPTC 15V .5A-HD 100A MAX
FL1, FL2, FL3, FL4, FL5 | 5 | [BLM18SD220SN1D](https://www.mouser.jp/ProductDetail/Murata-Electronics/BLM18SD220SN1D?qs=glnLrWX4TPq%2Fm8%2FdPQltLg%3D%3D) | フェライトビーズ 22 OHM
IC1 | 1 | [FE1.1S](https://www.aitendo.com/product/16185) | USBハブコントローラチップ [FE1.1S]
LED1 | 1 | [150060VS86000](https://www.mouser.jp/ProductDetail/Wurth-Elektronik/150060VS86000?qs=GedFDFLaBXGW9qOjzZ1Hmw%3D%3D) | 標準 LED - SMD WL-SMCW TopVw Grn 2V 20mA 573nm
LED2, LED3, LED4, LED5, LED6 | 5 | [150060YS75000](https://www.mouser.jp/ProductDetail/Wurth-Elektronik/150060YS75000?qs=LlUlMxKIyB0nKmwefHgtZw%3D%3D) | 標準 LED - SMD WL-SMCW SMDMono TpVw Waterclr 0603 Yellow
M1 | 1 | [MPU-9250 Module](https://strawberry-linux.com/catalog/items?code=12250) | MPU-9250 ９軸センサモジュール(３軸加速度＋３軸ジャイロ＋３軸コンパス)
R1, R3, R4, R5 | 4 | [RC0603FR-101KL](https://www.mouser.jp/ProductDetail/YAGEO/RC0603FR-101KL?qs=EiqXWrxQq63MM0wzm69ZKg%3D%3D) | 厚膜抵抗器 - SMD 1 kOhms 100-200mW 0603 1%
R2 | 1 | [RC0603FR-102K7L](https://www.mouser.jp/ProductDetail/YAGEO/RC0603FR-102K7L?qs=Iqe6t0HYRD6Xaw3IgOqXnw%3D%3D) | 厚膜抵抗器 - SMD 2.7 kOhms 100-200 mW 0603 1%
USB1 | 1 | [MUSB-5B-NE-S175](https://akizukidenshi.com/catalog/g/gC-05843/) | 表面実装用USBコネクタ・ミニB・メス
USB2, USB3, USB4, USB5 | 4 | [USB1046-GF-0190-L-B-A](https://www.mouser.jp/ProductDetail/640-USB1046GF0190LBA) | USBコネクタ USB A Skt, Top Mount, SMT, R/A, GF, Black, With 1.9mm shell stake, T&R

※丸ピンIC用ソケット[6604S-40](https://akizukidenshi.com/catalog/g/gP-01591/)， 細ピンヘッダ[PHA-1x40SG](https://akizukidenshi.com/catalog/g/gC-06631/)の２つの部品は，[MPU-9250 Module](https://strawberry-linux.com/catalog/items?code=12250)を取り付けるために1x40ピンのうち，10ピンのみ使用します．[MPU-9250 Module](https://strawberry-linux.com/catalog/items?code=12250)には通常太さのピンヘッダとピンソケットが付属していますが，実装時の高さをCarrierBoardに当たらないように低くする必要があるため使用しません．

<h2 id="subcontractors">Subcontractors</h2>

プリント基板製造は[ELECROW](https://www.elecrow.com/pcb-manufacturing.html)に外注はしました．カスタム仕様は下記の通りです．

- Layer : 2 layers
- Dimensions : 87 x 50
- PCB Qty : 10
- Different PCB Design : 1eg
- PCB Thickness : 1.6
- PCB Color : Black
- Surface Finish : HASL Lead Free
- Castellated Hole : No
- Copper Weight : 1oz
- PCB Stencil : Stencil 15cm X 15cm no frame

Eagle design rule : [Elecrow Eagle Design Rule](https://www.elecrow.com/download/Elecrow_PCB_eagle_rule.zip)

Eagle CAM file : [Elecrow CAM file](https://www.elecrow.com/download/Elecrow_Gerber_Generater_DrillAlign.zip)

発注用ガーバーファイル : [EN715_ExpansionBoard_ver1_1_2022-04-26.zip](https://github.com/citbrains/SUSTAINA-OP/blob/master/electronics/EN715_ExpansionBoard_ver1_1/EN715_ExpansionBoard_ver1_1_2022-04-26.zip) 

<h2 id="how-to-make">How to make?</h2>

<h2 id="operation-check">Operation check</h2>

<h2 id="note">Note</h2>

<h3 id="usb-hub">USB-HUB</h3>

ExpansionBoard Ver1.1には，FE1.1 USB 2.0 High Speed 4-Port HUB Controllerを使ったUSB-HUBが実装されている．

<h3 id="mpu9250">MPU9250</h3>

<h2 id="reference-site">Reference site</h2>
