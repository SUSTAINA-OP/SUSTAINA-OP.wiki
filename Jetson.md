<p>
　サッカーロボットは、頭部のカメラによりボールやゴールを認識してサッカーを行います。図2-3に認識するサッカーボールを示します。画像処理でボールを検出するには、かつては特徴量が必要でした。例えば、白という色であったり、色のヒストグラムであったり、円という形状であったり、様々な手掛かりを用いて「ボールである」ということを識別していました。ところが、最近の機械学習(深層学習)の発展により、とにかく多くの画像を集めて学習することで、ボールであることを自動的に認識することができるようになってきました。同じカメラを使用しても2mぐらいまでしか検出できなかったボールが3m以上も検出できるようになりました。ただし、深層学習を行うためには多大な計算能力が必要で、GankenKunのような小さなロボットに搭載することは、従来は不可能でした。ところが、GPUで有名なNVIDIAが名刺サイズのCUDAコアを256個搭載したJetson TX2などを提供するようになったことで、状況が変わっています。これにより、名刺サイズのコンピュータで深層学習を利用できるようになりました。ただし、小型であるためにJetson TX2はUSBなどのインターフェイスを持っていませんでしたので、GankenKunではインターフェイスを拡張するボードAuvidea J120-IMUを用いてサーボモータやスイッチなどの部品と通信するようにしています。J120-IMUはIMU(InvenSense社MPU-9250)を搭載していますので、ロボットの姿勢を検出することもできます。
</p>
  
<br>
<img src="https://lh3.googleusercontent.com/EQ81z0I7Z6Y9Bhyr973Wz1BuaHIrOqibA7Lv5esoreNI4uuv9uQAuzweoODPueJO-Kjors4oPET1I7jBQ903bjd6Ks-m8fldE5BaJGbj" width="480">
<br>
図2-3 認識するサッカーボール
<br />

<br>
<img src="https://lh5.googleusercontent.com/UW0nL3DjdNpJSCcU67a9fZnhhwA5mO-7qjWdoJSd3njFMaZUGAc4A4HOzsEPvHlZUz05-rMKn_iCggdFjvWL5xZ7on9CeaoKOlqSRpl0ZCW8OY0bQyjTKinSgTUI-xeLsTXqFLtu" width="620">
<br>
図2-4 深層学習によりリアルタイムにボールを検出している様子
<br />

<br>
<img src="https://lh3.googleusercontent.com/z6ipIfqMvMRkZ2QyOxVt9dgr-U7f-ZzL7yRUoH4qVmZ_YZb6zC6NreZcNIBAYf-ybr2att1rwCelqwqAKlQGSQu1iTw0ACSUwhnltlJb" width="480">
<br>
図2-5 実際に搭載しているJetson TX2
<br />

<br>
<img src="https://lh4.googleusercontent.com/d7ef6iNXyIvPOuLdimvCiMKa9ubd5CirWhX6Kd99ahFecnpGcOFc_b6gXQyGY5s__k4NHee2bZEvWLSJCLynIe_diFuSPXepwfPRvl-duXwHEw7EOYPjc1gcGZXFTAtVenTCAfMF" width="480">
<br>
図2-6 GankenKunに搭載しているカメラ <a href="https://www.shikino.co.jp/products/product-kbcr-s02mu.php">KBCR-S02MU</a>
