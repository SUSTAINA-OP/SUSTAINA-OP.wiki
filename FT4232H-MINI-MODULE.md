<h1 id="spec">Specification</h1>

<blockquote>

The FT4232H is FTDI’s 5th generation of USB devices. The FT4232H is a USB 2.0 Hi-Speed (480Mb/s) to UART IC. It has the capability of being configured in a variety of industry standard serial or parallel interfaces.

The FT4232H features 4 UARTs. Two of these have an option to independently configure an MPSSE engine, this allows the FT4232H to operate as two UART/Bit-Bang ports plus two MPSSE engines used to emulate JTAG, SPI, I2C, Bit-bang or other synchronous serial modes.

The FT4232H is available in Pb-free (RoHS compliant) 64-pin LQFP/QFN and 56-pin VQFN packages.
</blockquote>

FT4232H は FTDI の第 5 世代 USB デバイスです。FT4232H は USB 2.0 Hi-Speed (480Mb/s) から UART IC への変換デバイスです。業界標準の様々なシリアルまたはパラレル・インタフェースに設定することが可能です。

FT4232Hは、4つのUARTを備えています。このため、FT4232Hは2つのUART/ビットバンポートと、JTAG、SPI、I2C、ビットバン、その他の同期シリアルモードのエミュレーションに使用する2つのMPSSEエンジンとして動作させることが可能です。

FT4232Hは、鉛フリー（RoHS指令準拠）の64ピンLQFP/QFNおよび56ピンVQFNパッケージで提供されます。

<blockquote>

 - Part No: FT4232H Mini-Module

USB HI-SPEED FT4232H EVALUATION

USB to quad channel serial/MPSSE/FIFO Development Module

- Data Rates: 12Mbaud
- Interfaces: MPSSE
- USB Connector: Mini B
- Packages: N/A
- Channels: 4
- I/O Connector: Two 26-pin, 0.1” dual-row headers
- I/O Voltage: 3.3V
- USB Class: FTDI Drivers
- Virtual Com Port: Yes
- FTDI Internal IC: FT4232H

<img src="https://ftdichip.com/wp-content/uploads/2020/07/FT4232H_Mini-Module.jpeg" width="320px">

</blockquote>

<h1 id="eeprom_setting">EEPROM Setting</h1>

FT4232H MINI MODULEをRS485 UARAインターフェースとして使用するためにはEEPROMの設定を行う必要がある．
設定を行う推奨環境はWindows OSである．

<h2>1. モジュールに電源を供給する</h2>

モジュールのUSB端子とPCをケーブルで接続してもチップに電源が供給されないため，デバイスとして認識されない．

電源を供給するためには，[FT4232H Mini-Module Data Sheet](https://www.ftdichip.com/Support/Documents/DataSheets/Modules/DS_FT4232H_Mini_Module.pdf)の7ページに記載されているUSB Bus-poweredの指示に従ってピンを接続する必要がある．

<blockquote>
In most cases, the FT4232H pin is connected directly to the associated pin on CN2 or CN3.
The FT4232H Mini Module allows configuration with both USB Bus-powered designs and USB Selfpowered designs:

**USB Bus-powered:**

1) Connect VBUS to VCC (CN3, pin 1 to CN3, pin 3). This connection takes the power from the
USB bus (VBUS) and connects it to the voltage regulator input on the FT4232H Mini Module. The
voltage regulator, in turn, provides V3V3, VPLL and VUSB power inputs to the FT4232H chip.

2) Connect V3V3 to VIO (CN2, pins 1, 3 & 5 to CN2, pins 11 & 21 and CN3, pins 12 & 22).
This connection provides the correct 3.3VDC operating voltage for VCCIO on the FT4232H chip.

</blockquote>

[FT4232H Mini-Module Data Sheet](https://www.ftdichip.com/Support/Documents/DataSheets/Modules/DS_FT4232H_Mini_Module.pdf)の5ページに記載されている下図の<b>Figure 3.1 FT4232H Mini Module Electrical Connections (Top View)</b>と９ページの<b>Figure 5.1 FT4232H Mini Module Schematic</b>を参照すると接続すべきピン配置がよくわかる．

<blockquote>
<img src="https://user-images.githubusercontent.com/53966390/161898114-47fa4b25-eb9a-4cab-a996-44ae9be812a0.png" width="320px">「Figure 3.1 FT4232H Mini Module Electrical Connections (Top View)」

<img src="https://user-images.githubusercontent.com/53966390/161896394-bd3d80ec-2f09-4ce8-b6ca-aada42ece21f.png" width="320px">「Figure 5.1 FT4232H Mini Module Schematic」
</blockquote>

実際にオスメスジャンパー線x4，ブレッドボードを使用した電源供給例は下図に示す．

<img src="https://user-images.githubusercontent.com/53966390/162065348-85208bc2-442a-4914-b372-622231c0feeb.png" width="320px">「電源供給例」

上記の工程で電源供給を行い，PCに接続するとドライバの更新が自動的に行われる．デバイスマネージャーで確認すると，下図のようにUSB Serial Port(COM3)~USB Serial Port(COM6)などと確認できる．

<img src="https://user-images.githubusercontent.com/53966390/162064804-a786cffe-8655-475d-8632-d972238f74f0.png" width="320px">「モジュール接続後のデバイスマネージャーの様子」

<h2>2. FT_PROGをインストール</h2>

https://ftdichip.com/utilities/ の **FT_PROG 3.12.14.633 - EEPROM Programming Utility** 欄にあるFT_PROGをインストールする．

FT_PROGは、[ここ](https://ftdichip.com/wp-content/uploads/2022/03/FT_Prog_v3.12.14.633-Installer.zip)をクリックしてダウンロードできます．

ダウンロードされたZIPファイルを解凍してEXEファイルを実行することでインストールすることができます．

<h2>3. RI# を TXDEN として利用する設定</h2>

Under construction...

インストールしたFT_Progを起動すると下図のような画面が表示される．

<img src="https://user-images.githubusercontent.com/53966390/162065702-0167b480-9225-45cd-bb76-f68fc8f91983.png" width="320px">

モジュールを接続した状態で，F5キーもしくは「DEVICES」→「Scan and Parse」をクリックしEEPROMを読み込む．

<img src="https://user-images.githubusercontent.com/53966390/162068579-39d1a673-828a-4b9e-b8fb-f1ab2dc29589.png" width="320px">

正常に読み込むと左下部に「Ready」と表示され下図のようになる．

<img src="https://user-images.githubusercontent.com/53966390/162068719-331acf5b-812b-4756-9bb3-a21f4b635686.png" width="320px">

Hardware Specificを展開すると，Port A，Port B，Port C，Port Dが存在することが確認できる．

<img src="https://user-images.githubusercontent.com/53966390/162069071-1baf968f-c3f4-499c-b19b-b5ed4b6cb720.png" width="320px">

RI# を TXDEN として利用するために，Port A，Port B，Port C，Port Dすべてのポートにおいて「RI as RS485 Enable」にチェックを入れる．

<img src="https://user-images.githubusercontent.com/53966390/162069507-9f1e7beb-9654-4cb6-83f0-1da8681617b9.png" width="320px">
<img src="https://user-images.githubusercontent.com/53966390/162069521-b586507d-a442-47fb-92cb-68385c712b57.png" width="320px">

EEPROMに書き込むために，Ctrl+Pキーもしくは「DEVICES」→「Program」をクリックする．

<img src="https://user-images.githubusercontent.com/53966390/162069940-03abd29b-ebf4-4220-b1d8-b9d500e7fc21.png" width="320px">

クリックすると下図のようなポップアップウィンドウが表示される．

<img src="https://user-images.githubusercontent.com/53966390/162070247-86c013d1-7159-44e1-a2a6-de593ced2170.png" width="320px">

「Device List」から書き込み先のモジュールを選択し，「Program」をクリックする．
左下部のに「Programming Successfull」→「Ready」と順に表示されると書き込み完了である．

<img src="https://user-images.githubusercontent.com/53966390/162070330-5af14c5e-03f3-4836-a6b7-62034b68e40b.png" width="320px">
<img src="https://user-images.githubusercontent.com/53966390/162070378-a31fbef3-15b4-4e96-8014-2579824131f5.png" width="320px">

デバイスのUSBケーブルを再接続またはモジュールを再起動することで，設定が反映される．設定を再確認するためには，再度F5キーもしくは「DEVICES」→「Scan and Parse」をクリックしEEPROMを読み込む．

<img src="https://user-images.githubusercontent.com/53966390/162071096-b8bbf808-5ba6-4967-866a-48fb8bdc93b1.png" width="320px">

<h1 id="documents">Documents</h1>

- [FT4232H Mini Module (FTDI)](https://ftdichip.com/products/ft4232h-mini-module/)

  - [FT4232H Mini-Module Data Sheet](https://www.ftdichip.com/Support/Documents/DataSheets/Modules/DS_FT4232H_Mini_Module.pdf)

- [FT4232HL (FTDI)](https://ftdichip.com/products/ft4232hl/)

  - [FT4232H Hi-Speed Quad USB UART IC Data Sheet](https://ftdichip.com/wp-content/uploads/2020/08/DS_FT4232H.pdf)

- [FT_PROG User Guide](https://ftdichip.com/wp-content/uploads/2020/07/AN_124_User_Guide_For_FT_PROG.pdf)

- [FTDI Drivers Installation Guide for
Linux](https://ftdichip.com/wp-content/uploads/2020/08/AN_220_FTDI_Drivers_Installation_Guide_for_Linux-1.pdf)

- [FT4232H: Configuring RI# as TXDEN Using FTProg](https://electronics.stackexchange.com/questions/502325/ft4232h-configuring-ri-as-txden-using-ftprog)
<h1 id="supplier">Supplier</h1>

- [Mouser Electronics](https://www.mouser.jp/ProductDetail/FTDI/FT4232H-MINI-MODULE?qs=y8i7Sk8A7hKBoUzIUiNYjg%3D%3D)

- [RS Components](https://jp.rs-online.com/web/p/communication-wireless-development-tools/7300146)