下記のルールに従ってSUSTAINA-OPでは前後左右に4つのチームマーカを脱着することができます．

<blockquote>
(new) The robots must be marked with team markers. These markers are coloured red for one team and blue for the other team. The total visible area of all team markers (up to 20) on the robot’s arms, legs and chest combined must be at least 0.06 · Htop^2. The visible area of the one to ve largest team markers on each side (left, right, front and back) must be at least 0.015 · Htop^2. If both teams cannot agree, which team colour to use, a coin will be ipped an hour prior to the game to assign the team colours. In the virtual competition, the color teams play in is randomly assigned and announced in the game plan.
</blockquote>
<blockquote>
(new）ロボットはチームマーカーでマークする必要があります。 これらのマーカーは、一方のチームでは赤、もう一方のチームでは青に色分けされています。 ロボットの腕、脚、胸を合わせたすべてのチームマーカー（最大20）の合計表示領域は、少なくとも0.06・Htop^2である必要があります。 各側（左、右、前、後ろ）の1つから5つの最大のチームマーカーの表示領域は、少なくとも0.015・Htop^2である必要があります。 両方のチームがどちらのチームの色を使用するかについて合意できない場合は、ゲームの1時間前にコインを投げて、チームの色を割り当てます。 バーチャルコンペティションでは、参加するカラーチームがランダムに割り当てられ、ゲームプランで発表されます。
</blockquote>

[RoboCup Humanoid Leage Rule 2022 Final Version](http://humanoid.robocup.org/wp-content/uploads/RC-HL-2022-Rules-3.pdf)より引用

SUSTAINA-OP ver1.0のHTopは650.61[mm]であり，上記のルールでは少なくとも0.06 · Htop^2=0.06 · 650.61^2=25,397.602326[mm^2]のチームマーカを装着する必要がある．また，各側（左、右、前、後）の1つから5つの最大のチームマーカーの表示面積は、少なくとも0.015・Htop^2=0.015 · 650.61^2=6,349.4005815[mm^2]必要となる．

下図に示す計4つのチームマーカにより，合計29,433.739[mm^2]の表示面積を確保しています．

※29,433.739[mm^2] = 0.06 · Htop^2 : HTop = 700.402[mm]まで許容

<img src="https://user-images.githubusercontent.com/53966390/176229951-267a63f3-f493-46f7-978b-ae048b6b705a.png" width="640px">

<h1>Cockpit_front_frame_cloth</h1>

Cockpit_front_frame_clothは，7セグ表記の1~6の数字が切り取られた前方に装着するチームマーカです．

<img src="https://user-images.githubusercontent.com/53966390/176233342-79ae1743-afa8-4da6-b510-2bafd3965d64.png" width="320px">
<img src="https://user-images.githubusercontent.com/53966390/176233344-38a33886-fbcd-40ae-ae6d-36a4ec736a68.png" width="320px">
<img src="https://user-images.githubusercontent.com/53966390/176233352-f28173fc-02b9-4c0e-8260-0b10a80a4e98.png" width="320px">
<img src="https://user-images.githubusercontent.com/53966390/176233358-580e84cb-e771-486d-8532-b4a729426c07.png" width="320px">
<img src="https://user-images.githubusercontent.com/53966390/176233361-08180186-73b3-419d-84df-d21b86ccc49a.png" width="320px">
<img src="https://user-images.githubusercontent.com/53966390/176233340-16968def-0f4d-430b-b843-5dd9f984b3cc.png" width="320px">

- 装着イメージ

  <img src="https://user-images.githubusercontent.com/53966390/176235564-5a8805d2-3bd5-44a1-8a2e-3a5178b663c9.png" width="320px">

- 表示面積

  切り取られた面積が最大であるNo.6のCockpit_front_frame_clothの表示面積は，8432.067[mm^2] > 0.015・Htop^2=0.015 · 650.61^2=6,349.4005815[mm^2]です．

  <img src="https://user-images.githubusercontent.com/53966390/176234006-3be43b58-9ae8-4bdf-b84d-1cf5b8076def.png" width="320px">

<h1>Cockpit_back_frame_cloth</h1>

Cockpit_back_frame_clothは，後方に装着するチームマーカです．

<img src="https://user-images.githubusercontent.com/53966390/176232264-4319f469-05b5-4848-acf8-e414f0e61322.png" width="320px">

- 装着イメージ

  <img src="https://user-images.githubusercontent.com/53966390/176235555-5207cd79-2c99-40fa-8c76-9af9f6f69f8e.png" width="320px">

- 表示面積

  表示面積は，7340.142[mm^2] > 0.015・Htop^2=0.015 · 650.61^2=6,349.4005815[mm^2]です．

  <img src="https://user-images.githubusercontent.com/53966390/176235270-b88937aa-e98c-48b6-9f51-26bc4a6e0779.png" width="320px">

<h1>ForeArm_outside_cloth</h1>

ForeArm_outside_clothは，左右の前腕に装着するチームマーカです．

<img src="https://user-images.githubusercontent.com/53966390/176232275-17c8e040-2570-4b39-982e-cf9263cefd49.png" width="320px">

- 装着イメージ

  <img src="https://user-images.githubusercontent.com/53966390/176235569-ed2f05d7-84cc-46a4-85a2-e2f481ba0209.png" width="320px">
- 表示面積

  表示面積は，6830.765[mm^2] > 0.015・Htop^2=0.015 · 650.61^2=6,349.4005815[mm^2]です．

  <img src="https://user-images.githubusercontent.com/53966390/176234583-4b1c2ec7-2b1d-48ae-b184-022f1a51899b.png" width="320px">
