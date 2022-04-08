<h1 id="b3m-sc-1170-a">B3M-SC-1170-A</h1>

Product page is [here](https://kondo-robot.com/product/03092).

<img src="https://kondo-robot.com/w/wp-content/uploads/B3M_SC_1170_A_M1.jpg" width="320px">

<h1 id="b3m-sc-1040-a">B3M-SC-1040-A</h1>

Product page is [here](https://kondo-robot.com/product/03090).

<img src="https://kondo-robot.com/w/wp-content/uploads/B3M_SC_1040_A_M1.jpg" width="320px">

<h1 id="spec">Specification</h1>

<table>
	<tr>
		<td></td>
		<td>B3M-SC-1170-A</td>
		<td>B3M-SC-1040-A</td>
	</tr>
	<tr>
		<td>動作電圧[V]</td>
		<td colspan="2">6~12</td>
	</tr>
	<tr>
		<td>動作環境温度[℃]</td>
		<td colspan="2">0~40</td>
	</tr>
	<tr>
		<td>待機電流[mA]</td>
		<td colspan="2">68</td>
	</tr>
	<tr>
		<td>ストール電流[A]</td>
		<td>5.4</td>
		<td>3.6</td>
	</tr>
	<tr>
		<td>最大トルク[Nm]</td>
		<td>7.6</td>
		<td>4.6</td>
	</tr>
	<tr>
		<td>無負荷回転数[rpm]</td>
		<td>46</td>
		<td>54</td>
	</tr>
	<tr>
		<td>減速比</td>
		<td>362.88：1</td>
		<td>381.2：1</td>
	</tr>
	<tr>
		<td>制御分解能</td>
		<td colspan="2">12bit/1round（0～4095）</td>
	</tr>
	<tr>
		<td>最大動作角度</td>
		<td colspan="2">±320[degree]（±327.67[degree]）<br>※位置制御モード時</td>
	</tr>
	<tr>
		<td>動作方式</td>
		<td colspan="2">位置制御、速度制御</td>
	</tr>
</table>

<h1 id="control method">Control method</h1>

<blockquote>

- 位置制御時：PID制御
- 速度制御時：PI制御
- モーター：コアレスDCモーター
- 通信方式：RS-485(半二重通信)
- 角度センサー：12 [bit]磁気式エンコーダー使用
- 各種リミッター：ロック検知、モーター過電流、動作角度制限、温度制限、動作電圧制限など
- ゲインプリセット機能：PIDゲインを最大３つのプリセットから選択可能
- 各種システムエラー検知：各エラー発生時に本体にエラー内容を保持します。
- エラー内容に合わせてステータスLEDが点滅します
- コマンド：シンプルな６種類のコマンドを持ちます
  - 【Load】Flashメモリーに保存されているデータをRAM（メモリーマップ）へ書き出す
  - 【Save】RAM（メモリーマップ）上のデータをFlashメモリーへ保存する
  - 【Read】メモリーマップドIOからアドレス指定でデータを読み取る
  - 【Write】メモリーマップドIOにアドレス指定でデータを書き込む
  - 【Position】複数台のサーボモーターを軌道生成しながら同時に動かす
  - 【Reset】時間を指定してシステムを再起動する

- パラメーター保存機能：本体のFlash ROM領域に各種パラメーターを保存できます
- リセット機能：外部よりリセットを時間指定で掛けることができます
- シングル・マルチキャスト命令：個別のサーボだけでなく、全体あるいは一部に一斉に命令を送ることができる（制限有り）

</blockquote>

<h1 id="documents">Documents</h1>

- [B3M_SoftwareManual1.2.0.3 (ja)](https://kondo-robot.com/w/wp-content/uploads/B3M_SoftwareManual1.2.0.3.pdf)
- [B3M_SoftwareManual1.2.0.3 (en)](https://kondo-robot.com/faq/b3m-series-software-manualenglish)
- [B3Mシリーズ マニュアル　Ver1.13 ](https://kondo-robot.com/w/wp-content/uploads/2014-B3M_series_manual_Ver.1.1.3.pdf)
- [B3M Managerソフトウェア](https://kondo-robot.com/faq/b3m-manager-software-2)
- [RS485USB/シリアル変換アダプター　製品マニュアル](https://kondo-robot.com/w/wp-content/uploads/rs485usb_20190327.pdf)
- [B3MのIDがわからなくなった時の対処法](https://kondo-robot.com/faq/b3midunknown)
- [B3MシリーズPC用ライブラリセット](https://kondo-robot.com/faq/b3m-pclibset)
- [B3M-10xxシリーズ　寸法図](https://kondo-robot.com/faq/b3m10xx-series-draw)
- [B3M-11xxシリーズ　寸法図](https://kondo-robot.com/faq/b3m-11xxdimensions)