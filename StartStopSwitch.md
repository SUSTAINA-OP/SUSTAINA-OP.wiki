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
そのため，緑ボタン（スタート）がジョイスティックのbutton0，赤ボタン（ストップ）がbutton1のボタン押下として処理し接続したコンピュータボードに情報を送信しています．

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
  
  <img src="https://github.com/citbrains/SUSTAINA-OP/blob/master/electronics/StartStopSwitch_ver3_0/brd_top.png" width="320px">

- [brd_top.png](https://github.com/citbrains/SUSTAINA-OP/blob/master/electronics/StartStopSwitch_ver3_0/brd_top.png) : Eagle ボード底面イメージ
  
  <img src="https://github.com/citbrains/SUSTAINA-OP/blob/master/electronics/StartStopSwitch_ver3_0/brd_bottom.png" width="320px">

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

※細ピンヘッダPHA-1x40SGは1x40ピンのうち1x24ピンのみ使用します．

<h2 id="subcontractors">Subcontractors</h2>

[ELECROW](https://www.elecrow.com/pcb-manufacturing.html)

<h3 id="custom">Custom</h3>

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

<h3 id="design-rule">Design rule</h3>

[Elecrow Eagle Design Rule](https://www.elecrow.com/download/Elecrow_PCB_eagle_rule.zip)

<h3 id="cam-file">CAM file</h3>

[Elecrow CAM file](https://www.elecrow.com/download/Elecrow_Gerber_Generater_DrillAlign.zip)

<h2 id="farmware">Farmware</h2>

https://github.com/citbrains/SUSTAINA-OP/tree/master/electronics/StartStopSwitch_ver3_0/firmware

```.cpp
#include "src/Joystick.h"

Joystick_ Joystick;

/*
 * The correspondence between physical buttons and output buttons is as follows.
 * button0 : Start Button
 * button1 : Stop Button
 */

// button state 0: release ,1:press
volatile int button0_state = 0;
volatile int button1_state = 0;

void setup() {
  // Initialize Button Pins
  pinMode(0, INPUT_PULLUP); // Start Button
  pinMode(1, INPUT_PULLUP); // Stop Button

  // Initialize Joystick Library
  Joystick.begin();

  // Initialize external interrupts
  attachInterrupt(2, button0_press, FALLING); // pin num 0 -> int.2
  attachInterrupt(3, button1_press, FALLING); // pin num 1 -> int.3
  /*
   * Refer to the following URL for attachInterrupt.
   * https://www.arduino.cc/en/Reference/AttachInterrupt
   */
}

void loop() {
  if(button0_state == 1 && digitalRead(0) == HIGH){
    Joystick.setButton(0, false);
    button0_state = 0;
  }
      
      
  if(button1_state == 1 && digitalRead(1) == HIGH){
    Joystick.setButton(1, false);
    button1_state = 0;
  }     
}

void button0_press(){
  Joystick.setButton(0, true);
  button0_state = 1;
}

void button1_press(){
  Joystick.setButton(1, true);
  button1_state = 1;
}
```

<h2 id="note">Note</h2>

<h2 id="reference-site">Reference site</h2>

- [ArduinoIDE Reference AttachInterrupt](https://www.arduino.cc/en/Reference/AttachInterrupt)
- [ArduinoJoystickLibrary](https://github.com/MHeironimus/ArduinoJoystickLibrary)
- [Arduino Leonardo/Micro As Game Controller/Joystick](https://www.instructables.com/Arduino-LeonardoMicro-as-Game-ControllerJoystick/)
- [【Ubuntu】ゲームパットを使う](https://blog2.k05.biz/2021/05/ubuntu-gamepad.html)