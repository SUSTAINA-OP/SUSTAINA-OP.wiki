<table bgcolor="#cccccc">
    <tr>
        <th>Type</th>
        <th colspan="3">Parameter name</th>
        <th>B3M-SC-1170-A</th>
        <th>B3M-SB/SC-1040-A</th>
    </tr>
    <tr>
        <td>System</td>
        <td colspan="3">Pos Minmum [deg]</td>
        <td colspan="2" align="center">-32,000</td>
    </tr>
    <tr>
        <td>System</td>
        <td colspan="3">Pos Maximum [deg]</td>
        <td colspan="2" align="center">32,000</td>
    </tr>
    <tr>
        <td>System</td>
        <td colspan="3">Baudrate [bps]</td>
        <td colspan="2" align="center">3,000,000</td>
    </tr>
    <tr>
        <td>Motor Status</td>
        <td colspan="3">PWM Frequency [Hz]</td>
        <td colspan="2" align="center">8,000</td>
    </tr>
    <tr>
        <td>System</td>
        <td colspan="3">Dead Band [deg]</td>
        <td colspan="2" align="center">15</td>
    </tr>
    <tr>
        <td>System</td>
        <td colspan="3">PWM Limit [%]</td>
        <td colspan="2" align="center">100</td>
    </tr>
    <tr>
        <td rowspan="15">Servo Paramters</td>
        <td rowspan="15">Gain Preset</td>
        <td rowspan="5">No.0</td>
        <td>Kp</td>
        <td>42,000</td>
        <td>35,000</td>
    </tr>
    <tr>
        <td>Kd</td>
        <td>400</td>
        <td>500</td>
    </tr>
    <tr>
        <td>Ki</td>
        <td>1,000</td>
        <td>1,800</td>
    </tr>
    <tr>
        <td>Static Friction</td>
        <td>0</td>
        <td>0</td>
    </tr>
    <tr>
        <td>Dynamic Friction</td>
        <td>0</td>
        <td>0</td>
    </tr>
    <tr>
        <td rowspan="5">No.1</td>
        <td>Kp</td>
        <td>0</td>
        <td>5,500</td>
    </tr>
    <tr>
        <td>Kd</td>
        <td>0</td>
        <td>100</td>
    </tr>
    <tr>
        <td>Ki</td>
        <td>0</td>
        <td>580</td>
    </tr>
    <tr>
        <td>Static Friction</td>
        <td>0</td>
        <td>100</td>
    </tr>
    <tr>
        <td>Dynamic Friction</td>
        <td>0</td>
        <td>50</td>
    </tr>
    <tr>
        <td rowspan="5">No.2</td>
        <td>Kp</td>
        <td>42,000</td>
        <td>100,000</td>
    </tr>
    <tr>
        <td>Kd</td>
        <td>750</td>
        <td>500</td>
    </tr>
    <tr>
        <td>Ki</td>
        <td>6,000</td>
        <td>10,000</td>
    </tr>
    <tr>
        <td>Static Friction</td>
        <td>0</td>
        <td>100</td>
    </tr>
    <tr>
        <td>Dynamic Friction</td>
        <td>50</td>
        <td>50</td>
    </tr>
</table>

<h1 id="reverse-mode">Reverse Mode</h1>

下記のID:部位に対しては，B3M側で回転方向を反転させるために「Options and Status」->「Servo Option」->「**Reverse**」にチェックを入れROMに書き込み，Reverse Modeにする必要がある．

- ID 3 : 右膝下ピッチ軸
- ID 4 : 右膝上ピッチ軸
- ID 7 : 右肩ピッチ軸

- ID 12 : 左膝下ピッチ軸
- ID 13 : 左膝上ピッチ軸
- ID 16 : 左肩ピッチ軸

<img src="https://user-images.githubusercontent.com/53966390/171974217-acacdf79-8be3-4fa7-b718-a21bf3b08619.png" width="320px">

<h1 id="note">Note</h1>

下記のパラメータ設定に関してはROM書き込み後，再起動しないと設定が反映されない．
- Baudrate (通信速度)
- PWM Frequency (PWM制御周波数)
