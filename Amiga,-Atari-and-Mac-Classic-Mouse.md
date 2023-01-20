![image](https://user-images.githubusercontent.com/18539931/213538073-edfc9acc-7f24-4f0d-b3bc-41031d9f4f6e.png)
![image](https://user-images.githubusercontent.com/18539931/213539179-5ffc458f-7e73-413a-bc08-bab9d181123c.png)
![image](https://user-images.githubusercontent.com/18539931/213539381-18a96590-e773-4923-aa97-b6b3194ca4d3.png)
# Amiga Mouse pinout
![image](https://user-images.githubusercontent.com/18539931/209577270-55b55127-8072-48f5-a07c-bdf7477a049b.png)
<html>
<body>
<!--StartFragment-->

PIN | FUNCTION  
-- | --
1 | V-Pulse  
2 | H-Pulse  
3 | VQ-Pulse  
4 | HQ-Pulse  
5 | Button 3 (M) *some 3rd party models  
6 | Button 1 (L)  
7 | +5v  
8 | Gnd  
9 | Button 2 (R)  
<figcaption role="textbox" aria-multiline="true" aria-label="Table caption text" class="block-editor-rich-text__editable wp-element-caption rich-text" contenteditable="true" style="box-sizing: border-box; color: rgb(102, 102, 102); font-size: 13px; text-align: left; font-family: Georgia, serif; margin-bottom: 1.625em; max-width: calc(100% - 18px); padding: 3px 0px 5px 40px; position: relative; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 300; letter-spacing: normal; orphans: 2; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial; white-space: pre-wrap; min-width: 1px;">﻿</figcaption><!--EndFragment-->
</body>
</html>

# Atari Mouse pinout
![image](https://user-images.githubusercontent.com/18539931/209577270-55b55127-8072-48f5-a07c-bdf7477a049b.png)
<html>
<body>
<!--StartFragment-->

PIN | FUNCTION  
-- | --
1 | X1-Pulse  
2 | X2-Pulse  
3 | Y1-Pulse  
4 | Y2-Pulse  
5 | Button 3 (M) *some 3rd party models  
6 | Button 1 (L)  
7 | +5v  
8 | Gnd  
9 | Button 2 (R)  
<figcaption role="textbox" aria-multiline="true" aria-label="Table caption text" class="block-editor-rich-text__editable wp-element-caption rich-text" contenteditable="true" style="box-sizing: border-box; color: rgb(102, 102, 102); font-size: 13px; text-align: left; font-family: Georgia, serif; margin-bottom: 1.625em; max-width: calc(100% - 18px); padding: 3px 0px 5px 40px; position: relative; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 300; letter-spacing: normal; orphans: 2; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial; white-space: pre-wrap; min-width: 1px;">﻿</figcaption><!--EndFragment-->
</body>
</html>

# Mac Classic Mouse pinout*
![image](https://user-images.githubusercontent.com/18539931/213541349-dd54cb23-099d-41b3-b281-97ad4ede2b95.png)
<html>
<body>
<!--StartFragment-->

PIN | FUNCTION  
-- | --
1 | Chassis Gnd  
2 | +5v  
3 | Gnd  
4 | X2-Pulse  
5 | X1-Pulse  
6 | nc  
7 | Button  
8 | Y2-Pulse  
9 | Y1-Pulse  
<figcaption role="textbox" aria-multiline="true" aria-label="Table caption text" class="block-editor-rich-text__editable wp-element-caption rich-text" contenteditable="true" style="box-sizing: border-box; color: rgb(102, 102, 102); font-size: 13px; text-align: left; font-family: Georgia, serif; margin-bottom: 1.625em; max-width: calc(100% - 18px); padding: 3px 0px 5px 40px; position: relative; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 300; letter-spacing: normal; orphans: 2; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial; white-space: pre-wrap; min-width: 1px;">﻿</figcaption><!--EndFragment-->
</body>
</html>
*Need a D-SUB 9 gender changer to operate

# Theory of operation
Our D-SUB 9 joystick adapter can also operate as an HID standard mouse. These 3 mices despite their different pinouts have a common operation method. They all use rotary encoder outputs to feed the host computer their delta displacement horizontaly and vertically from the ball movement. 

Rotary encoders in their minimal configuration require 3 elements;
* A rotating disk with slots punched at regular interval on the outer edge. Slots shoud be placed at an interval the same lenght as their opening size. (50% duty-cycle) The more the slots, higher will be the movement reading precision.
* Two sensors (installed half the lenght of a slot from each other (90 degrees in phase)
* Two light sources coupled with each sensor to "see" the slot opening.

Let's name one sensor A and the other one B. Because each are installed half the lenght of a slot from the other, first sensor to change its status will determine the direction the disk is rotating. To calculate displacement, each change in A and B gives 1/2 the lenght of a slot width. This is called a quadrature output. Note that sensibility can be adjusted via software to increment/decrement the delta displacement for each detected movement.

![image](https://user-images.githubusercontent.com/18539931/213548369-8909ab82-7183-408d-af56-d46187f586b9.png)
![image](https://user-images.githubusercontent.com/18539931/213545526-3e4088c3-12ab-4e18-89d4-c7e064ba9bd6.png)

There are two assemblies like this in a mouse, one for the horizontal and one for the vertical displacement of the ball. 

![image](https://user-images.githubusercontent.com/18539931/213562094-8bf4fc2d-da15-4114-960e-9ddb91724cd4.png)

# Real-time software decoding technique
To simplify and accelerate delta calculations in software, a 4x4 state change table is used:
<html xmlns:v="urn:schemas-microsoft-com:vml"
xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">
<link id=Main-File rel=Main-File
href="file:///C:/Users/Francis/AppData/Local/Temp/msohtmlclip1/01/clip.htm">
<link rel=File-List
href="file:///C:/Users/Francis/AppData/Local/Temp/msohtmlclip1/01/clip_filelist.xml">
<!--table
	{mso-displayed-decimal-separator:"\.";
	mso-displayed-thousand-separator:" ";}
@page
	{margin:.75in .7in .75in .7in;
	mso-header-margin:.3in;
	mso-footer-margin:.3in;}
tr
	{mso-height-source:auto;}
col
	{mso-width-source:auto;}
br
	{mso-data-placement:same-cell;}
td
	{padding-top:1px;
	padding-right:1px;
	padding-left:1px;
	mso-ignore:padding;
	color:black;
	font-size:11.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:Calibri, sans-serif;
	mso-font-charset:0;
	mso-number-format:General;
	text-align:general;
	vertical-align:bottom;
	border:none;
	mso-background-source:auto;
	mso-pattern:auto;
	mso-protection:locked visible;
	white-space:nowrap;
	mso-rotate:0;}
.xl63
	{text-align:center;
	border:.5pt solid windowtext;}
.xl64
	{font-weight:700;
	text-align:center;
	border:.5pt solid windowtext;}
-->
</head>

<body link="#0563C1" vlink="#954F72">



  | 0 | 1 | 2 | 3
-- | -- | -- | -- | --
0 | 0 | 1 | -1 | X
1 | -1 | 0 | X | 1
2 | 1 | X | 0 | -1
3 | X | -1 | 1 | 0



</body>

</html>

To use this state table, you have to combine A and B readings in a 2 bit value. LSB is A and MSB, B.
Columns represent the actual value of the 2-bit readings while lines are the previous 2-bit reading state. For example, if you had A and B low (0) and you currently read A low and B high (2), delta displacement is -1. Note that X are impossible state change.

Our software uses state change interrupts to trigger this table pointing routine. Result is obtained in minimal CPU cycles. We store the displacement in  delta accumulators so at the next USB polling, movements captured are transmitted to the host computer. Real-time capture combined with asychroneous data transmission.

