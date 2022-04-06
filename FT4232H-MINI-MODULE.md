<h1 id="eeprom_setting">EEPROM Setting</h1>

FT4232H MINI MODULEをRS485 UARAインターフェースとして使用するためにはEEPROMの設定を行う必要がある．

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

<h2>2. FT_PROGをインストール</h2>

https://ftdichip.com/utilities/ の **FT_PROG 3.12.14.633 - EEPROM Programming Utility** 欄にあるFT_PROGをインストールする．

FT_PROGは、[ここ](https://ftdichip.com/wp-content/uploads/2022/03/FT_Prog_v3.12.14.633-Installer.zip)をクリックしてダウンロードできます．

ダウンロードされたZIPファイルを解凍してEXEファイルを実行することでインストールすることができます．

<h2>3. RI# を TXDEN として利用する設定</h2>

Under construction...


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