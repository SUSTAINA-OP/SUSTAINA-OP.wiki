SUSTAINA-OPでは，サーボモータのXHコネクタケーブルの作成工程を減らすためにダイセン工業製の[アッセンブリワイヤー](https://www.daisen-netstore.com/shopdetail/000000000152/)を採用している．

また，コネクタにはXHコネクタ互換であるダイセン工業製の[2.54ピッチナイロンコネクター(ハウジング) ](https://www.daisen-netstore.com/shopdetail/000000000030/ct7/page1/order/)を採用している．
このナイロンコネクタはJST純正のXHコネクタにはないコネクタ色があり，部位により接続先が異なるためその挿入ミスなどヒューマンエラーを減らすために採用されている．

<h1 id="cable-color">Cable color</h1>

配線の色は，KONDO純正の[XH接続ケーブル 400mm](https://kondo-robot.com/d/product/02144)と同等であり，役割については下記のようになっている．

<img src="https://makeshop-multi-images.akamaized.net/Daisen5553/shopimages/52/01/1_000000000152.jpg?1601440423" width="320px">

- 黒 : GND
- 赤 : VCC
- 青 : D+
- 黄 : D-


<h1 id="connector-color">Connector color</h1>

コネクタの色による接続先については下記のようになっている．
基本的には，同色同士接続することを想定している．

<img src="https://makeshop-multi-images.akamaized.net/Daisen5553/shopimages/30/00/1_000000000030.jpg?1601345108" width="320px">

- 黒 : サーボモータ本体に実装されているコネクタ
- 赤 : MainBoardに実装されている **赤色** XH 4P コネクタ
- 青 : MainBoardに実装されている **青色** XH 4P コネクタ
- 緑 : MainBoardに実装されている **緑色** XH 4P コネクタ
- 黄 : MainBoardに実装されている **黄色** XH 4P コネクタ

<h1 id="connection-method">Connection method</h1>

<h2 id="required-cables">Required Cables</h2>

1機体あたりに必要なケーブルは下記の通りです．

- 100mm x 4 pcs
  - Connector color : Black/Black

- 150mm x 3 pcs
  - Connector color : Black/Black

- 200mm x 4 pcs
  - Connector color : Black/Black　x 2 pcs
  - Connector color : Black/Blue　x 1 pcs
  - Connector color : Black/Yellow　x 1 pcs

- 250mm x 7 pcs
  - Connector color : Black/Black　x 5 pcs
  - Connector color : Black/Red　x 1 pcs
  - Connector color : Black/Green　x 1 pcs

- 300mm x 1 pcs
  - Connector color : Black/Black

<h2 id="how-to-connect">How to connect</h2>

サーボモータケーブルは，下記の表に従って接続してください．

<img src="https://user-images.githubusercontent.com/53966390/184806944-4c366f03-ecfe-43a0-b1a3-24da329aaf1a.png" width="320px">

<table>
    <tr>
        <th>No.</th>
        <th>長さ mm</th>
        <th colspan="2">接続場所</th>
        <th colspan="2">接続場所</th>
        <th>コネクタ色</th>
    </tr>
    <tr>
        <th>1</th>
        <td>150</td>
        <td>ID 1 : 右首 ロール軸</td>
        <td>左側</td>
        <td>ID 2 : 右首 ピッチ軸</td>
        <td>右側</td>
        <td>Black/Black</td>
    </tr>
    <tr>
        <th>2</th>
        <td>250</td>
        <td>ID 2 : 右首 ピッチ軸</td>
        <td>左側</td>
        <td>ID 3 : 右膝下 ピッチ軸</td>
        <td>左側</td>
        <td>Black/Black</td>
    </tr>
    <tr>
        <th>3</th>
        <td>100</td>
        <td>ID 3 : 右膝下 ピッチ軸</td>
        <td>右側</td>
        <td>ID 4 : 右膝上 ピッチ軸</td>
        <td>左側</td>
        <td>Black/Black</td>
    </tr>
    <tr>
        <th>4</th>
        <td>200</td>
        <td>ID 4 : 右膝上 ピッチ軸</td>
        <td>右側</td>
        <td>ID 5 : 右付け根 ロール軸</td>
        <td>左側</td>
        <td>Black/Black</td>
    </tr>
    <tr>
        <th>5</th>
        <td>250</td>
        <td>ID 5 : 右付け根 ロール軸</td>
        <td>右側</td>
        <td>MainBoard</td>
        <td>赤色コネクタ</td>
        <td>Black/<b>Red</b></td>
    </tr>
    <tr>
        <th>6</th>
        <td>200</td>
        <td>MainBoard</td>
        <td>青色コネクタ</td>
        <td>ID 6 : 右付け根 ヨー軸</td>
        <td>右側</td>
        <td><b>Blue</b>/Black</td>
    </tr>
    <tr>
        <th>7</th>
        <td>250</td>
        <td>ID 6 : 右付け根 ヨー軸</td>
        <td>左側</td>
        <td>ID 7 : 右肩 ピッチ軸</td>
        <td>右側</td>
        <td>Black/Black</td>
    </tr>
    <tr>
        <th>8</th>
        <td>250</td>
        <td>ID 7 : 右肩 ピッチ軸</td>
        <td>左側</td>
        <td>ID 8 : 右肩 ロール軸</td>
        <td>左側</td>
        <td>Black/Black</td>
    </tr>
    <tr>
        <th>9</th>
        <td>100</td>
        <td>ID 8 : 右肩 ロール軸</td>
        <td>右側</td>
        <td>ID 9 : 右肘 ピッチ軸</td>
        <td>左側</td>
        <td>Black/Black</td>
    </tr>
    <tr>
        <th>10</th>
        <td>150</td>
        <td>ID 10 : 左首 ロール軸</td>
        <td>右側</td>
        <td>ID 11 : 左首 ピッチ軸</td>
        <td>左側</td>
        <td>Black/Black</td>
    </tr>
    <tr>
        <th>11</th>
        <td>250</td>
        <td>ID 11 : 左首 ピッチ軸</td>
        <td>右側</td>
        <td>ID 12 : 左膝下 ピッチ軸</td>
        <td>右側</td>
        <td>Black/Black</td>
    </tr>
    <tr>
        <th>12</th>
        <td>100</td>
        <td>ID 12 : 左膝下 ピッチ軸</td>
        <td>左側</td>
        <td>ID 13 : 左膝上 ピッチ軸</td>
        <td>右側</td>
        <td>Black/Black</td>
    </tr>
    <tr>
        <th>13</th>
        <td>200</td>
        <td>ID 13 : 左膝上 ピッチ軸</td>
        <td>左側</td>
        <td>ID 14 : 左付け根 ロール軸</td>
        <td>右側</td>
        <td>Black/Black</td>
    </tr>
    <tr>
        <th>14</th>
        <td>250</td>
        <td>ID 14 : 左付け根 ロール軸</td>
        <td>左側</td>
        <td>MainBoard</td>
        <td>緑色コネクタ</td>
        <td>Black/<b>Green</b></td>
    </tr>
    <tr>
        <th>15</th>
        <td>200</td>
        <td>MainBoard</td>
        <td>黄色コネクタ</td>
        <td>ID 15 : 左付け根 ヨー軸</td>
        <td>左側</td>
        <td><b>Yellow</b>/Black</td>
    </tr>
    <tr>
        <th>16</th>
        <td>250</td>
        <td>ID 15 : 左付け根 ヨー軸</td>
        <td>右側</td>
        <td>ID 16 : 左肩 ピッチ軸</td>
        <td>左側</td>
        <td>Black/Black</td>
    </tr>
    <tr>
        <th>17</th>
        <td>150</td>
        <td>ID 16 : 左肩 ピッチ軸</td>
        <td>左側</td>
        <td>ID 19 : 首 ヨー軸</td>
        <td>右側</td>
        <td>Black/Black</td>
    </tr>
    <tr>
        <th>18</th>
        <td>300</td>
        <td>ID 19 : 首 ヨー軸</td>
        <td>左側</td>
        <td>ID 17 : 左肩 ロール軸</td>
        <td>右側</td>
        <td>Black/Black</td>
    </tr>
    <tr>
        <th>19</th>
        <td>100</td>
        <td>ID 17 : 左肩 ロール軸</td>
        <td>左側</td>
        <td>ID 18 : 左肘 ピッチ軸</td>
        <td>右側</td>
        <td>Black/Black</td>
    </tr>
</table>