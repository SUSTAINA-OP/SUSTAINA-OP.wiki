This page introduces the production environment for parts made with the FDM 3D printer used in SUSTAINA-OP.

<h1>3D Printer</h1>

<h2>FLASHFORGE Creator3</h2>

All of SUSTAINA-OP's 3D printed parts are fabricated using FLASHFORGE Creator3.

<small>* Creator3 is not a 3D printer owned by CIT Brains, but a personal possession of the designer.</small>

Information about FLASHFORGE Creator3 here :  <a href="https://www.flashforge-eu.com/flashforge-3d-printers/flashforge-creator-3">English</a>, <a href="https://flashforge.jp/product/creator3/">Japanese</a>

<img src="https://flashforge.jp/wp/wp-content/themes/flashforge/images/page/product-single/img13.png" width="160px">

For SUSTAINA-OP part fabrication, the following are desirable: high XYZ accuracy, build plate bending, easy leveling, and direct feed extruder.

<dl>
	<dt>High XYZ accuracy</dt>
	<dd>To fabricate parts with high modeling accuracy, the 3D printer itself must also have high accuracy. In addition, when using a support material, the higher the modeling accuracy, the easier it is to peel off the support material.</dd>
	<dt>Build plate bending</dt>
	<dd>If the build plate is fixed to the main body of the 3D printer and cannot be removed, the build plate itself will be subjected to load when the model is removed, resulting in scratches and loss of accuracy. Therefore, a build plate that can be detached and bent is desired.</dd>
	<dt>Easy leveling</dt>
	<dd>The most important aspect of modeling is leveling. If the leveling is not done, the stacking will not be done well. Leveling must be performed each time the build plate is removed and attached, and each time the build plate is formed. If all leveling is done manually, the leveling process may vary from operator to operator, or may be unbalanced. Therefore, it is desirable to have a 3D printer that is fully automatic or has a function to assist the operator.</dd>
	<dt>Direct feed extruder</dt>
	<dd>Direct feed extruder is a method in which the extruder that extrudes the filament is directly attached to the print head. In this case, the extruder and print head are as close as possible, facilitating the output of soft filaments such as TPU.</dd>
</dl>

<h1>Slicer software</h1>

Slicer software converts STL and other 3D data into data for 3D printers.

In order for a 3D printer to recognize 3D data, it must be converted to G-code format.

This G-code contains information on how the 3D printer is to be operated.

<h2>FlashPrint</h2>

Since SUSTAINA-OP uses FLASHFORGE's 3D printer "Creator3", the slicer software "FlashPrint" provided by the same manufacturer is used.

<img src="https://flashforge.jp/wp/wp-content/themes/flashforge/images/page/flashprint5/ui_design_img.jpg" width="240px">

Information about FlashPrint5 here : <a href="https://www.flashforge.com/product-detail/FlashPrint-slicer-for-flashforge-fdm-3d-printers">English</a>, <a href="https://flashforge.jp/flashprint5/">Japanese</a>

3D data (STL) and profiles of 3D printed parts used in SUSTAINA-OP can be found in the SUSTAINA-OP repository.

Data Hierarchy : <code>$ [SUSTAINA-OP](https://github.com/citbrains/SUSTAINA-OP)/[3Dprint](https://github.com/citbrains/SUSTAINA-OP/tree/master/3Dprint)/</code>

<h1>Other environments</h1>

<h2>Filament Dryer</h2>

Filament dryers are used to dry and regenerate filaments that have absorbed moisture. Filaments are sensitive to moisture absorption, and when filaments absorb moisture, they can cause adverse effects, such as molding defects caused by air bubbles and thread pulling.

For this reason, filaments are dried before and during 3D printing in an environment where there is no variation in drying.

It is also important to store the filaments in an airtight container with desiccant to prevent them from drying out.

SUSTAINA-OP is equipped with the following two filament dryers.

<h3>SUNLU FilaDryer Box S1</h3>

<img src="https://cdn.shopify.com/s/files/1/0152/6507/1190/products/sunlu-filadryer-s1-3d-filament-dryer-box-235036.jpg?v=1657272749" width="160px">

Information about SUNLU FilaDryer Box S1 here : <a href="https://www.sunlu.com/collections/sunlu-summer-sale/products/sunlu-filament-dryer-s1">English</a>

<h3>SUNLU FilaDryer Box S2</h3>

<img src="https://cdn.shopify.com/s/files/1/0152/6507/1190/products/new-version-sunlu-filadryer-s2-filament-dryer-released-on-kickstarter-563508.jpg?v=1657272801" width="160px">

Information about SUNLU FilaDryer Box S2 here : <a href="https://www.sunlu.com/collections/sunlu-summer-sale/products/new-version-sunlu-filadryer-s2">English</a>

<h2>Industrial dryer</h2>

Industrial dryers are used after fabrication to prepare the surface condition of parts from which raft and support materials have been removed.

HAKKO Industrial dryer <a href="https://www.hakko.com/english/products/hakko_fv300.html">FV-300</a> and Nozzle Holder N70-05 are used in combination.

<img src="http://www.hakko.com/english/products/hakko_fv300/imgs/fv300_4.jpg" width="160px"> 

Information about HAKKO FV-300 here : <a href="https://www.hakko.com/english/products/hakko_fv300.html">English</a>, <a href="https://www.hakko.com/japan/products/hakko_fv300_feature.html
">Japanese</a>

<h1>Materials</h1>

Information on materials used in 3D printing here : https://github.com/citbrains/SUSTAINA-OP/wiki/Material