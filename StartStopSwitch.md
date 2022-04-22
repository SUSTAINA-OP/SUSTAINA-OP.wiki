<h1 id="startstopswitch-ver3.0">StartStopSwitch ver3.0</h1>

Under construction...

<h2 id="data">Data</h2>

- [StartStopSwitch_ver3_0](https://github.com/citbrains/SUSTAINA-OP/tree/master/electronics/StartStopSwitch_ver3_0)

<h3 id="image">Image</h3>

<img src="https://github.com/citbrains/SUSTAINA-OP/blob/master/electronics/StartStopSwitch_ver3_0/sch.png" width="320px">
<img src="https://github.com/citbrains/SUSTAINA-OP/blob/master/electronics/StartStopSwitch_ver3_0/brd.png" width="320px">
<br>
<img src="https://github.com/citbrains/SUSTAINA-OP/blob/master/electronics/StartStopSwitch_ver3_0/brd_top.png" width="320px">
<img src="https://github.com/citbrains/SUSTAINA-OP/blob/master/electronics/StartStopSwitch_ver3_0/brd_bottom.png" width="320px">

<h2 id="partslist">Partslist</h2>

- [SparkFun DEV-12640](https://www.mouser.jp/ProductDetail/SparkFun/DEV-12640?qs=WyAARYrbSnb2ipr1B6qalg%3D%3D) x1
- [細ピンヘッダ 1×40 (黒)](https://akizukidenshi.com/catalog/g/gC-06631/) x1　※40Pの内24P使用
- [Preci-Dip DILソケット 2.54mm ピッチ 24 ピン](https://jp.rs-online.com/web/p/dil-sockets/7020597) x1
- [NKK Switches JF15SP1C](https://www.mouser.jp/ProductDetail/NKK-Switches/JF15SP1C?qs=/ha2pyFadug6XMB03BkuswUPYFG07/KtB9uj2vYZzN2ozyWFBgrvgQ==) x1
- [NKK Switches JF15SP1F](https://www.mouser.jp/ProductDetail/NKK-Switches/JF15SP1F?qs=/ha2pyFadug6XMB03Bkus0Mu9c37rOrIdqRyNSNGAfUzUG04tLkntA==) x1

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