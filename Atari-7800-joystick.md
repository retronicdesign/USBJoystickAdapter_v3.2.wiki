![image](https://user-images.githubusercontent.com/18539931/210258797-7537d6d0-a2da-48d2-945c-7459b094dee1.png)
# Atari 7800 joystick pinout
![image](https://user-images.githubusercontent.com/18539931/209577270-55b55127-8072-48f5-a07c-bdf7477a049b.png)

<html>
<body>
<!--StartFragment-->

PIN | FUNCTION  
-- | --
1 | Forward  
2 | Back  
3 | Left  
4 | Right  
5 | Right button  
6 | Button common  
7 | +5V  
8 | Gnd  
9 | Left button  

<figcaption role="textbox" aria-multiline="true" aria-label="Table caption text" class="block-editor-rich-text__editable wp-element-caption rich-text" contenteditable="true" style="box-sizing: border-box; color: rgb(102, 102, 102); font-size: 13px; text-align: left; font-family: Georgia, serif; margin-bottom: 1.625em; max-width: calc(100% - 18px); padding: 3px 0px 5px 40px; position: relative; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 300; letter-spacing: normal; orphans: 2; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial; white-space: pre-wrap; min-width: 1px;">﻿</figcaption><!--EndFragment-->
</body>
</html>	

# Theory of operation

The Atari 7800 joystick has the only difference from its predecessor, the 2600 joystick, that it has 2 buttons instead of one. The Atari 7800 engineers wanted to have a retro compatibility with one button joysticks on 7800 and 2600 machines and vice-versa. This was done by using the two remaining pins of the 2600 standard as button one and button two in positive logic. These pins (9 and 5) are normally use for the pot end of the paddle controllers. Since they are TTL inputs, they can be used as button inputs.  Pin 6 (normal one button pin), can be put in 5 volts pull-up mode to enable the two buttons mode in a 7800 console. Thus, this will push a 5 volts on either pin 9 or 5 if button one or two are pressed.

This joystick in a 2600 machine will act as a one button device, having both buttons grounding pin 6.  Yup, it's that easy.

# Schematic of the 7800 joystick

![image](https://user-images.githubusercontent.com/18539931/210259008-8d12ba15-bdac-4b4b-ba2b-e3c4ea5b258a.png)

With a 2600 joystick, only what in the dashed box exists. Pin 9 and 5 are thus ignored.
