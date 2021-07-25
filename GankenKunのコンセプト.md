<p>
　図1-1にCIT Brainsが開発している自律型サッカーヒューマノイドロボットGankenKunを紹介します．GankenKunは，オープンプラットフォームとして開発をしていて，できるだけ情報を公開するようにしています．メカニズムなどハードウェアに関してはすでに公開していますが，歩行を含めた身体制御のソフトウェアに関しても公開する予定です．特徴はその頑健さであり，硬い床で100回以上の転倒を繰り返しても壊れないことを確認しています．仕様を表１－１に示しますが，関節は19関節で，歩行，シュート，起き上がりなどができます．また，頭に搭載したカメラで，ボール，ゴールを検出したり，自分の位置を推定します．さらに，無線LANで仲間のロボットと通信しながら役割を決定します．ボールを見つけると近づいて，ゴール方向へシュートします．また，キーパーロボットはボールの軌道を予測して，キャッチします．これらの機能によって，10分間人の手を借りること無くサッカーを行います．このロボットに関して，メカニズム，制御回路，プログラムに分けて，主な仕組みを解説していきます．
</p>
<br>
<img src="https://user-images.githubusercontent.com/53966307/120929537-60b29b00-c724-11eb-9277-c33cfeede41b.jpg" width="640">

図1-1 GankenKunの構成

<br>

<table border="1">
  <tr>
    <th>名前</th>
    <th>GankenKun</th>
  </tr>
  <tr>
    <td>重さ</td>
    <td>4.4kg (バッテリーを含む)</td>
  </tr>
  <tr>
    <td>高さ</td>
    <td>620mm</td>
  </tr>
  <tr>
    <td>歩行速度</td>
    <td>0.4 m/s（最高速度）</td>
  </tr>
  <tr>
    <td>歩行</td>
    <td>全方向移動</td>
  </tr>
  <tr>
    <td>コンピュータ，キャリアボード</td>
    <td>NVIDIA Jetson TX2<br>Auvidea J120</td>
  </tr>
  <tr>
    <td>OS</td>
    <td>Linux (Ubuntu 16.04)</td>
  </tr>
  <tr>
    <td>インターフェイス</td>
    <td>Ethernet,USB,Switch,etc...</td>
  </tr>
  <tr>
    <td>サーボモータ</td>
    <td>Kondo B3M-SC-1040-A x 9<br>Kondo B3M-SC-1170-A x 10</td>
  </tr>
  <tr>
    <td>バッテリ</td>
    <td>LiPo 3S (11.1V, 2600mAh)</td>
  </tr>
</table>
表1-1 GankenKunの仕様

<br>
<br>

<p>
　自律型サッカーヒューマノイドの研究・開発を効率的に進めるには，ある程度共通のプラットフォームがあることが望まれるため，GankenKunはオープンプラットフォームにすることを前提に研究・開発してきた．

　ロボットの開発において，現在までに得られた知見から，特に以下の点に配慮してメカニズムの設計を行った．
</p>

<ol>
  <li>高剛性・高耐久であり，故障しにくいメカニズム</li>
  <li>サーボモータの交換が容易</li>
  <li>30分間の歩行を許容するバッテリとサーボモータ</li>
  <li>2足歩行に適した機構の配置</li>
  <li>比較的入手しやすい素材，パーツの使用</li>
</ol>

　5.に関しては，オープンプラットフォームという条件を満たすための配慮である．なお，本ロボットは公開された設計データに基づいて各自がCNCなどを使用して製作することを前提としている．その観点からも部品の入手性は重要な要素となる．

　なお，ロボカップは，衝突や転倒などを繰り返しながら，サッカーを行うという性格上，強度や故障したときのメンテナンス性なども一般的なヒューマノイドロボットに較べて重要な要素となる．

<img src="https://user-images.githubusercontent.com/53966307/120929570-80e25a00-c724-11eb-9ae7-cea5a7649746.png" width="640">

動画 
テクニカルチャレンジ-High Jump  
[![テクニカルチャレンジ-High Jump](https://img.youtube.com/vi/yErFJKHcalQ/maxresdefault.jpg)](https://youtu.be/yErFJKHcalQ)
[![テクニカルチャレンジ-Push Recovery](https://img.youtube.com/vi//maxresdefault.jpg)](https://youtu.be/yErFJKHcalQ)
