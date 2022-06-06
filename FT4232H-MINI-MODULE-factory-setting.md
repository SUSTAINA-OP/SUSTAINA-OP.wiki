SUSTAINA-OPに実装するとき，[FT4232H MINI MODULE setting](https://github.com/citbrains/SUSTAINA-OP/wiki/FT4232H-MINI-MODULE-setting)に記載しているように設定を変更するため，工場出荷時状態のFT4232H MINI MODULEのEEPROMを参考として下記に示す．

<code>SerialNumber FT7GT8U2</code>については，モジュールごとに変わるものである．

- [.xml Template](#xml-template)
- [FT Prog screenshots](#ft-prog-screenshots)

<h1 id="xml-template">.xml Template</h1>

```.xml
<?xml version="1.0" encoding="utf-16"?>
<FT_EEPROM>
  <Chip_Details>
    <Type>FT4232H</Type>
  </Chip_Details>
  <USB_Device_Descriptor>
    <VID_PID>0</VID_PID>
    <idVendor>0403</idVendor>
    <idProduct>6011</idProduct>
    <bcdUSB>USB 2.0</bcdUSB>
  </USB_Device_Descriptor>
  <USB_Config_Descriptor>
    <bmAttributes>
      <RemoteWakeupEnabled>false</RemoteWakeupEnabled>
      <SelfPowered>false</SelfPowered>
      <BusPowered>true</BusPowered>
    </bmAttributes>
    <IOpullDown>false</IOpullDown>
    <MaxPower>100</MaxPower>
  </USB_Config_Descriptor>
  <USB_String_Descriptors>
    <Manufacturer>FTDI</Manufacturer>
    <Product_Description>USB &lt;-&gt; Serial Converter</Product_Description>
    <SerialNumber_Enabled>true</SerialNumber_Enabled>
    <SerialNumber>FT7GT8U2</SerialNumber>
    <SerialNumberPrefix>FT</SerialNumberPrefix>
    <SerialNumber_AutoGenerate>false</SerialNumber_AutoGenerate>
  </USB_String_Descriptors>
  <Hardware_Specific>
    <TPRDRV>0</TPRDRV>
    <Port_A>
      <VCP>true</VCP>
      <D2XX>false</D2XX>
      <RI_RS485>false</RI_RS485>
    </Port_A>
    <Port_B>
      <VCP>true</VCP>
      <D2XX>false</D2XX>
      <RI_RS485>false</RI_RS485>
    </Port_B>
    <Port_C>
      <VCP>true</VCP>
      <D2XX>false</D2XX>
      <RI_RS485>false</RI_RS485>
    </Port_C>
    <Port_D>
      <VCP>true</VCP>
      <D2XX>false</D2XX>
      <RI_RS485>false</RI_RS485>
    </Port_D>
    <IO_Pins>
      <Group_A>
        <SlowSlew>false</SlowSlew>
        <Schmitt>false</Schmitt>
        <Drive>4mA</Drive>
      </Group_A>
      <Group_B>
        <SlowSlew>false</SlowSlew>
        <Schmitt>false</Schmitt>
        <Drive>4mA</Drive>
      </Group_B>
      <Group_C>
        <SlowSlew>false</SlowSlew>
        <Schmitt>false</Schmitt>
        <Drive>4mA</Drive>
      </Group_C>
      <Group_D>
        <SlowSlew>false</SlowSlew>
        <Schmitt>false</Schmitt>
        <Drive>4mA</Drive>
      </Group_D>
    </IO_Pins>
  </Hardware_Specific>
</FT_EEPROM>
```

<h1 id="ft-prog-screenshots">FT Prog screenshots</h1>

<img src="https://user-images.githubusercontent.com/53966390/172101653-12de29ab-bc9e-46bb-aed4-3eb20232114c.png" width="320px"> <br>
<img src="https://user-images.githubusercontent.com/53966390/172101670-101e84da-9759-466d-9316-29f3b2d7b93e.png" width="320px"> <br>
<img src="https://user-images.githubusercontent.com/53966390/172101681-bdf28107-f96c-4949-a042-b12bf8c8bb00.png" width="320px"> <br>
<img src="https://user-images.githubusercontent.com/53966390/172101691-4299ab60-82e7-4d15-874b-98a25f5b843f.png" width="320px"> <br>
<img src="https://user-images.githubusercontent.com/53966390/172101701-34158527-3b87-44a2-964f-66a5b16ee7e7.png" width="320px"> <br>
<img src="https://user-images.githubusercontent.com/53966390/172101717-224bd19b-9731-42d8-8ab9-17c35ec94fed.png" width="320px"> <br>
<img src="https://user-images.githubusercontent.com/53966390/172101734-0c048e35-3550-4919-a62f-f7234d845f60.png" width="320px"> <br>
<img src="https://user-images.githubusercontent.com/53966390/172101757-340dffb3-359f-4ee4-903d-0a1665a28102.png" width="320px"> <br>
<img src="https://user-images.githubusercontent.com/53966390/172101768-3df7bc81-abde-41d7-8e02-e0f78e690822.png" width="320px"> <br>
<img src="https://user-images.githubusercontent.com/53966390/172101783-09f2b5ad-8219-472e-aea6-85aee6b8f610.png" width="320px"> <br>
<img src="https://user-images.githubusercontent.com/53966390/172101801-d94300bb-55ff-4938-bc64-2f1bd8d7b5b1.png" width="320px"> <br>
<img src="https://user-images.githubusercontent.com/53966390/172101833-3c61ce88-dbb5-4d8b-a418-7f1c5e366269.png" width="320px"> <br>
<img src="https://user-images.githubusercontent.com/53966390/172101868-092572f8-94af-498e-9935-631890fb14fc.png" width="320px"> <br>
<img src="https://user-images.githubusercontent.com/53966390/172101888-f17733ef-c59f-453a-833b-9864ff60cfa1.png" width="320px"> <br>
<img src="https://user-images.githubusercontent.com/53966390/172101914-8721ff16-b4f6-45bc-b9b8-b554f013b327.png" width="320px"> <br>
<img src="https://user-images.githubusercontent.com/53966390/172101941-e3cdf06a-77a1-4209-b0af-2ee7ef458200.png" width="320px"> <br>
<img src="https://user-images.githubusercontent.com/53966390/172101963-464e058d-8f1a-41a6-b918-2c58ef91bc28.png" width="320px">