![image](https://user-images.githubusercontent.com/18539931/210283607-25184193-d3e0-4af4-8b45-a38376199f7d.png)

# Sega Genesis gamepad pinout
![image](https://user-images.githubusercontent.com/18539931/209577270-55b55127-8072-48f5-a07c-bdf7477a049b.png)
<html>
<body>
<!--StartFragment-->

PIN | FUNCTION  
-- | --
1 | Up/Z Button  
2 | Down/Y Button  
3 | Left/X Button  
4 | Right/Mode Button  
5 | +5v  
6 | A/B Button  
7 | Select  
8 | Gnd  
9 | Start Button/C Button  
<figcaption role="textbox" aria-multiline="true" aria-label="Table caption text" class="block-editor-rich-text__editable wp-element-caption rich-text" contenteditable="true" style="box-sizing: border-box; color: rgb(102, 102, 102); font-size: 13px; text-align: left; font-family: Georgia, serif; margin-bottom: 1.625em; max-width: calc(100% - 18px); padding: 3px 0px 5px 40px; position: relative; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 300; letter-spacing: normal; orphans: 2; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial; white-space: pre-wrap; min-width: 1px;">﻿</figcaption><!--EndFragment-->
</body>
</html>

## 3-button operation mode (with retro-compatibility)
Sega Genesis gamepads comes in 3 or 6 buttons flavor. Method to read thoses controllers are different but retro-compatible. Our firmware can accept and auto-detect both type.

When connected in a Sega Genesis, pin 7 (Select) is used to switch pin functions; 

![image](https://user-images.githubusercontent.com/18539931/210284751-f3dc9d74-61f0-4377-8a08-e3775b1b27c9.png)

So by switching pin 7 and reading states of the buttons, it's possible to get all 4 buttons and all 4 directions.



## 6-button operation mode
	