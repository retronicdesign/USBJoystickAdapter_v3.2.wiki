![image](https://user-images.githubusercontent.com/18539931/210289287-8b41e6c9-41a2-496b-be1f-7550c0d0a3c6.png)

# Commodore CD32 gamepad pinout
![image](https://user-images.githubusercontent.com/18539931/209577270-55b55127-8072-48f5-a07c-bdf7477a049b.png)
<html>
<body>
<!--StartFragment-->

PIN | FUNCTION  
-- | --
1 | Up  
2 | Down  
3 | Left  
4 | Right  
5 | Load/Shift  
6 | Red Button/Clock  
7 | +5v  
8 | Gnd  
9 | Blue Button/Serial data  
<figcaption role="textbox" aria-multiline="true" aria-label="Table caption text" class="block-editor-rich-text__editable wp-element-caption rich-text" contenteditable="true" style="box-sizing: border-box; color: rgb(102, 102, 102); font-size: 13px; text-align: left; font-family: Georgia, serif; margin-bottom: 1.625em; max-width: calc(100% - 18px); padding: 3px 0px 5px 40px; position: relative; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 300; letter-spacing: normal; orphans: 2; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial; white-space: pre-wrap; min-width: 1px;">﻿</figcaption><!--EndFragment-->
</body>
</html>

# Theory of operation
The Commodore CD32 controller was intended for the CD32 game console released in the mid '90. This controller use a serial shifting method to read its extra buttons via existing pins/buttons of the standard Atari style controller pinout scheme. This is no surprise for Commodore to use this technique in order to be backward compatible with the Atari standard.  In fact, this controller would work on an Atari 2600/Commodore 64/Amiga using only its red button for trigger.

This "modern" controller uses a serial shifting method to read its extra buttons, mostly like Nintendo did. This method is invoked by clearing and starting the shift register via pin 5 (load/shift) low-high-low.  Then, pulse pin 6 (clock) low-to-high to shift button inputs through the serial data pin 9.  Buttons are stored in an 8-bit register that reads as follow:
<html>
<body>
<!--StartFragment-->

BIT | FUNCTION  
-- | --
0 | Blue button  
1 | Red button  
2 | Yellow button  
3 | Green button  
4 | Right shoulder  
5 | Left shoulder  
6 | Pause button  
7 | always 1      
<figcaption role="textbox" aria-multiline="true" aria-label="Table caption text" class="block-editor-rich-text__editable wp-element-caption rich-text" contenteditable="true" style="box-sizing: border-box; color: rgb(102, 102, 102); font-size: 13px; text-align: left; font-family: Georgia, serif; margin-bottom: 1.625em; max-width: calc(100% - 18px); padding: 3px 0px 5px 40px; position: relative; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 300; letter-spacing: normal; orphans: 2; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial; white-space: pre-wrap; min-width: 1px;">﻿</figcaption><!--EndFragment-->
</body>
</html>

Reading sequence looks like this:
![image](https://user-images.githubusercontent.com/18539931/210291159-6725f49b-f140-4c9d-a720-563219228084.png)
Note: Allow around 100μs for the 74LS165 to read a change of state on its inputs. 
# Schematic of the gamepad
![image](https://user-images.githubusercontent.com/18539931/210289393-9fc9f821-b7da-41af-b60a-e29408fe7525.png)

