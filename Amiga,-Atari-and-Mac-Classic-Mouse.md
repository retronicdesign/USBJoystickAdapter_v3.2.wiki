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
Our D-SUB 9 joystick adapter can also operate as an HID standard mouse. These 3 mices despite their different pinouts have a common operation method. They all use rotary encoders output to feed the host computer their delta displacement horizontaly and vertically. 

Rotary encoders in their minimal configuration require 3 elements;
* A rotating disk with holes punched at regular intervals on the outer edge
* Two sensors (installed half the lenght of an hole from each other (90 degrees in phase)
* Two light sources coupled with each sensor.

![image](https://user-images.githubusercontent.com/18539931/213548369-8909ab82-7183-408d-af56-d46187f586b9.png)
![image](https://user-images.githubusercontent.com/18539931/213545526-3e4088c3-12ab-4e18-89d4-c7e064ba9bd6.png)


