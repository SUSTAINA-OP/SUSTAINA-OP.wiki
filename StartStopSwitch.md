<h1 id="startstopswitch-ver3.0">StartStopSwitch ver3.0</h1>

<!--
<img src="" width="320px">「StartStopSwitch ver3.0」
-->

StartStopSwitch ver3.0は，SUSTAINA-OP Ver1.0に搭載するNVIDIA Jetson Xavier NX / AVerMedia CarrierBoard EN715にUSBで接続する2つのボタンが搭載された制御スイッチです．

[RoboCup Humanoid League Laws of the Game March 24th, 2022](http://humanoid.robocup.org/wp-content/uploads/RC-HL-2022-Rules-1.pdf)で定義される下記のルールに基づいて作成しています．

<blockquote>
<b>The Design of the Robots</b>

Robots competing in the physical competition must be equipped with an emergency stop button that makes the robot immediately desist with all motions, or ideally go limp and/or cut power to the actuators. In addition to the emergency stop button, robots may only have up to two additional physical or virtual buttons: One to start the robot behaviour and one to stop the behaviour. The buttons must be clearly labeled. If the robot has more buttons that cannot be detached, they must be visibly masked during the games. 
</blockquote>

緑・赤の2色のボタンが搭載され，ボタンを押下することで，ロボットをスタート・ストップする仕様になっています．また，赤色のボタンを3回連続で押下することでロボットを直立姿勢にすることができます．

デバイスは，ATmega32U4が搭載されたArduino互換ボードである[SparkFun DEV-12640](https://www.sparkfun.com/products/12640)を使用しており，ファームウェアを書き込んだStartStopSwitch ver3.0は<code>ID 2341:8036 Arduino SA Leonardo</code>として認識されます．

[ファームウェア](https://github.com/citbrains/SUSTAINA-OP/tree/master/electronics/StartStopSwitch_ver3_0/firmware/StartStopSwitch)はArduino IDEを用いて[ArduinoJoystickLibrary](https://github.com/MHeironimus/ArduinoJoystickLibrary)をベースに開発されています．
そのため，緑ボタン（スタート）がジョイスティックの**button2**，赤ボタン（ストップ）が**button1**のボタン押下として処理し接続したコンピュータボードに情報を送信しています．

ジョイスティックコントローラであるため，デバイスは<code>/dev/input/js0</code>に接続されます．

StartStopSwitch ver3.0は，[ArduinoJoystickLibrary](https://github.com/MHeironimus/ArduinoJoystickLibrary)のごく一部の機能しか利用していなく，Arduino互換ボードを使用しているため，容易に機能を追加実装することができます．Arduino互換ボードはStartStopSwitch ver3.0基板にピンソケットを介して実装されているため容易に挿抜することができます．

<h2 id="data">Data</h2>

StartStopSwitch ver3.0に関する開発データは [SUSTAINA-OP/electronics/StartStopSwitch_ver3_0](https://github.com/citbrains/SUSTAINA-OP/tree/master/electronics/StartStopSwitch_ver3_0)のディレクトリに格納されています．

格納されているデータは下記の通りです．

- [firmware/StartStopSwitch](https://github.com/citbrains/SUSTAINA-OP/tree/master/electronics/StartStopSwitch_ver3_0/firmware/StartStopSwitch) : Arduino に書き込むファームウェア

- [libraries](https://github.com/citbrains/SUSTAINA-OP/tree/master/electronics/StartStopSwitch_ver3_0/libraries) : Eagle ライブラリ

- [StartStopSwitch_Ver3_0.brd](https://github.com/citbrains/SUSTAINA-OP/blob/master/electronics/StartStopSwitch_ver3_0/StartStopSwitch_Ver3_0.brd) : Eagle パターン設計データ

- [StartStopSwitch_Ver3_0.sch](https://github.com/citbrains/SUSTAINA-OP/blob/master/electronics/StartStopSwitch_ver3_0/StartStopSwitch_Ver3_0.sch) : Eagle 回路図設計データ

- [StartStopSwitch_Ver3_0_2022-04-10.zip](https://github.com/citbrains/SUSTAINA-OP/blob/master/electronics/StartStopSwitch_ver3_0/StartStopSwitch_Ver3_0_2022-04-10.zip) : 基板発注用データ

- [brd.png](https://github.com/citbrains/SUSTAINA-OP/blob/master/electronics/StartStopSwitch_ver3_0/brd.png) : Eagle パターンイメージ
  
  <img src="https://github.com/citbrains/SUSTAINA-OP/blob/master/electronics/StartStopSwitch_ver3_0/brd.png" width="320px">

- [brd_bottom.png](https://github.com/citbrains/SUSTAINA-OP/blob/master/electronics/StartStopSwitch_ver3_0/brd_bottom.png) : Eagle ボード上面イメージ
  
  <img src="https://github.com/citbrains/SUSTAINA-OP/blob/master/electronics/StartStopSwitch_ver3_0/brd_bottom.png" width="320px">

- [brd_top.png](https://github.com/citbrains/SUSTAINA-OP/blob/master/electronics/StartStopSwitch_ver3_0/brd_top.png) : Eagle ボード底面イメージ
  
  <img src="https://github.com/citbrains/SUSTAINA-OP/blob/master/electronics/StartStopSwitch_ver3_0/brd_top.png" width="320px">

- [sch.png](https://github.com/citbrains/SUSTAINA-OP/blob/master/electronics/StartStopSwitch_ver3_0/sch.png) : Eagle 回路図イメージ
  
  <img src="https://github.com/citbrains/SUSTAINA-OP/blob/master/electronics/StartStopSwitch_ver3_0/sch.png" width="320px">

<h2 id="partslist">Partslist</h2>

作成に必要な部品は下記の通りです．

Eagle Num | Q'ty | Parts Name | Name
-- | -- | -- | --
  | 1 | [PHA-1x40SG](https://akizukidenshi.com/catalog/g/gC-06631/) | 細ピンヘッダ　１×４０　（黒）
  | 1 | [DEV-12640](https://www.digikey.jp/ja/products/detail/sparkfun-electronics/DEV-12640/5140825) | 開発ボードとキット - AVR Pro Micro - 5V/16MHz
M1 | 1 | [110-87-624-41-105101](https://jp.rs-online.com/web/p/dil-sockets/7020597) | Preci-Dip DILソケット 2.54mm ピッチ 24 ピン
S1 | 1 | [JF15SP1F](https://www.mouser.jp/ProductDetail/NKK-Switches/JF15SP1F?qs=/ha2pyFadug6XMB03Bkus0Mu9c37rOrIdqRyNSNGAfUzUG04tLkntA==) | タクタイルスイッチ SPST SQ/SQ GREEN
S2 | 1 | [JF15SP1C](https://www.mouser.jp/ProductDetail/NKK-Switches/JF15SP1C?qs=/ha2pyFadug6XMB03BkuswUPYFG07/KtB9uj2vYZzN2ozyWFBgrvgQ%3D%3D) | タクタイルスイッチ SPST SQ/SQ RED

※細ピンヘッダPHA-1x40SGは1x40ピンのうち1x24ピンのみ使用します．ニッパー等で切断して用いて下さい．

<h2 id="subcontractors">Subcontractors</h2>

プリント基板製造は[ELECROW](https://www.elecrow.com/pcb-manufacturing.html)に外注はしました．カスタム仕様は下記の通りです．

- Layer : 2 layers
- Dimensions : 58 x 22.5
- PCB Qty : 10
- Different PCB Design : 1eg
- PCB Thickness : 1.6
- PCB Color : Black
- Surface Finish : OSP
- Castellated Hole : No
- Copper Weight : 1oz
- PCB Stencil : No

※<code>Surface Finish : OSP</code>は発注ミスであり，HASL Lead Freeを推奨します．

Eagle design rule : [Elecrow Eagle Design Rule](https://www.elecrow.com/download/Elecrow_PCB_eagle_rule.zip)

Eagle CAM file : [Elecrow CAM file](https://www.elecrow.com/download/Elecrow_Gerber_Generater_DrillAlign.zip)

発注用ガーバーファイル : [StartStopSwitch_Ver3_0_2022-04-10.zip](https://github.com/citbrains/SUSTAINA-OP/blob/master/electronics/StartStopSwitch_ver3_0/StartStopSwitch_Ver3_0_2022-04-10.zip)

<h2 id="how-to-make">How to make?</h2>

下記の動画を参照してください．

https://youtu.be/ntGQOd9pe1A

<h2 id="farmware">Farmware</h2>

Arduino互換ボード[SparkFun DEV-12640](https://www.sparkfun.com/products/12640)に書き込むファームフェアは下記にあります．

https://github.com/citbrains/SUSTAINA-OP/tree/master/electronics/StartStopSwitch_ver3_0/firmware

書き込むためには，オープンソースArduinoソフトウェア[Arduino IDE](https://www.arduino.cc/en/software)がインストールされたPC，パソコンとマイコンボード(USB Micro-B端子)をつなぐUSBケーブルが必要になります．

書き込み手順は下記の通りです．

1. SUSTAINA-OP リポジトリをダウンロードもしくはクローンする．

    [ここ](https://github.com/citbrains/SUSTAINA-OP/archive/refs/heads/master.zip)をクリックするとファームウェアが入ったリポジトリをダウンロード出来ます．
    ダウンロード後にフォルダを解凍してください．

    PCにgit環境があれば下記のコマンドでクローン出来ます．

    ```
    https://github.com/citbrains/SUSTAINA-OP.git
    ```

2. Arduino IDEで<code>SUSTAINA-OP\electronics\StartStopSwitch_ver3_0\firmware\StartStopSwitch</code>階層にあるStartStopSwitch.inoを開く．

    エクスプローラーからStartStopSwitch.inoをクリックして「Aruduino IDE」を選択する．

    <img src="https://user-images.githubusercontent.com/53966390/167298337-1438aa12-6902-4171-98c8-1f9d9a4bd96e.png" width="320px">

    もしくは，Arduino IDEを起動し，「ファイル」→「開く」からStartStopSwitch.inoを選択し開くこともできます．

    <img src="https://user-images.githubusercontent.com/53966390/167298386-a127c0bc-b683-4f3b-b8f3-88a4a99ef6b4.png" width="320px">

3. PCとArduino互換ボード[SparkFun DEV-12640](https://www.sparkfun.com/products/12640)を接続する．

4. 「ツール」→「ボード」で「Arduino Leonardo」，「ツール」→「シリアルポート」でポートを選択する．

    <img src="https://user-images.githubusercontent.com/53966390/167298562-40d18657-8c79-453b-befc-7a3b609dcc22.png" width="320px">

5. 左上の右矢印マーク「マイコンボードに書き込む」をクリックしファームウェアを書き込む．

    <img src="https://user-images.githubusercontent.com/53966390/167298673-1ea51ff0-08f5-472d-b397-fcde3e43257e.png" width="320px">

    下欄に「ボードへの書き込みが完了しました。」と表示されれば完了．

<h3 id="farmware-common-troubles">Common troubles</h3>

よくあるトラブルとして下図のように「src/Joystick.h:No such file or directory」が表示されることがある．これは，必要なライブラリが指定箇所に存在していないことを意味している．ファームウェア「StartStopSwitch.ino」と同じ階層にsrcディレクトリさらにその中にライブラリ群がある必要があるため，ソースコードのコピペだけでは書き込むことができないので注意が必要である．

<img src="https://user-images.githubusercontent.com/53966390/167298876-612a8233-b7d2-4a27-bede-84429a6cc97a.png" width="320px">

<h2 id="operation-check">Operation check</h2>

<h2 id="operation-check-windows">Windows</h2>

windowsで動作確認するためには，[Arduino Leonardo/Micro As Game Controller/Joystick](https://www.instructables.com/Arduino-LeonardoMicro-as-Game-ControllerJoystick/)を参考にした手順で確認できる．

1. <code>コントロール パネル\ハードウェアとサウンド\デバイスとプリンター</code>に「Arduino Leonardo」と表示・認識される．

<img src="https://user-images.githubusercontent.com/53966390/159156349-8534b606-247a-485b-9ffd-c92a05102fb8.png" width="320px">

2. 「Arduino Leonardo」を右クリックし，ゲームコントローラの設定を開く．
    
<img src="https://user-images.githubusercontent.com/53966390/159156480-7c3fd292-fdac-4097-a808-127f05cbbd4f.png" width="320px">

3. 「ゲームコントローラー」ウィンドウ中のArduino Leonardoをクリックし，「Arduino Leonardoのプロパティ」を表示させる．

<img src="https://user-images.githubusercontent.com/53966390/159156455-7328e1db-c656-4699-be70-1de67f1653cf.png" width="320px">

4. ボタンを押下してプロパティ上の「ボタン」項目が下記の画像のように変化することを確認する．

<img src="https://user-images.githubusercontent.com/53966390/172092125-2c83699c-f478-4c00-8949-746c7b1b2c41.png" width="320px">「緑（スタート）押下」

<img src="https://user-images.githubusercontent.com/53966390/172092114-74f3565c-7861-47e0-bcaf-0d52722176a1.png" width="320px">「赤（スタート）押下」

※この時に表示されるボタン番号（例：スタート→3，ストップ→2）は，ボタン番号が1から始まっているwindows環境独自の表記であり，ファームウェア・ubuntu OSのボタン番号と異なるため注意．

<h2 id="operation-check-ubuntu">Ubuntu</h2>

[【Ubuntu】ゲームパットを使う](https://blog2.k05.biz/2021/05/ubuntu-gamepad.html)を参考にした手順で確認できる．

1. joystickの導入 下記の2つのパッケージをダウンロード
```
sudo apt-get install joystick
sudo apt-get install jstest-gtk
```
- sudo apt-get install joystick　：ドライバー
- sudo apt-get install jstest-gtk　：動作確認用のアプリjstest-gtk

2. アプリ 「jstest-gtk」を実行すると接続されたゲームパットが表示される．

<img src="https://user-images.githubusercontent.com/53966390/159157921-0dd48b1c-f668-4008-bed4-195b31672113.png" width="320px">

3. 「Arduino LLC Aruduino Leonardo」をクリックする．

4. タクトスイッチを押下して，Bottomsが下記の画像のように変化することを確認する．

Under construction...

<img src="" width="320px">

<h2 id="note">Note</h2>

<h2 id="reference-site">Reference site</h2>

- [ArduinoIDE Reference AttachInterrupt](https://www.arduino.cc/en/Reference/AttachInterrupt)
- [ArduinoJoystickLibrary](https://github.com/MHeironimus/ArduinoJoystickLibrary)
- [Arduino Leonardo/Micro As Game Controller/Joystick](https://www.instructables.com/Arduino-LeonardoMicro-as-Game-ControllerJoystick/)
- [【Ubuntu】ゲームパットを使う](https://blog2.k05.biz/2021/05/ubuntu-gamepad.html)