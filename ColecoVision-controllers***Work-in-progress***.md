![image](https://user-images.githubusercontent.com/18539931/210285524-12507467-5239-4ea0-8841-c1c88702ece4.png)

## Pinout of ColecoVision controllers
![image](https://user-images.githubusercontent.com/18539931/209577270-55b55127-8072-48f5-a07c-bdf7477a049b.png)
<html>
<body>
<!--StartFragment-->

PIN | FUNCTION  
-- | --
1 | Up/Keypad decoder Column 1 (brown)  
2 | Down/Keypad decoder Column 2 (red)  
3 | Left/Keypad decoder Column 3 (orange)  
4 | Right/Keypad decoder Column 4 (yellow)  
5 | Select sub-controller 2, active low (green)  
6 | Fire button/Arm button (blue)  
7 | nc  
8 | Select sub-controller 1, active low (grey)  
9 | nc  
<figcaption role="textbox" aria-multiline="true" aria-label="Table caption text" class="block-editor-rich-text__editable wp-element-caption rich-text" contenteditable="true" style="box-sizing: border-box; color: rgb(102, 102, 102); font-size: 13px; text-align: left; font-family: Georgia, serif; margin-bottom: 1.625em; max-width: calc(100% - 18px); padding: 3px 0px 5px 40px; position: relative; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 300; letter-spacing: normal; orphans: 2; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial; white-space: pre-wrap; min-width: 1px;">﻿</figcaption><!--EndFragment-->
</body>
</html>

## Pinout of ColecoVision Flashback controllers
![image](https://user-images.githubusercontent.com/18539931/209577270-55b55127-8072-48f5-a07c-bdf7477a049b.png)
<html>
<body>
<!--StartFragment-->

PIN | FUNCTION  
-- | --
1 | Select sub-controller 1, active low (grey)  
2 | Up/Keypad decoder Column 1 (brown)  
3 | Select sub-controller 2, active low (green)  
4 | nc  
5 | Down/Keypad decoder Column 2 (red)  
6 | Left/Keypad decoder Column 3 (orange)  
7 | Right/Keypad decoder Column 4 (yellow)  
8 | Fire button/Arm button (blue)  
9 | nc  
<figcaption role="textbox" aria-multiline="true" aria-label="Table caption text" class="block-editor-rich-text__editable wp-element-caption rich-text" contenteditable="true" style="box-sizing: border-box; color: rgb(102, 102, 102); font-size: 13px; text-align: left; font-family: Georgia, serif; margin-bottom: 1.625em; max-width: calc(100% - 18px); padding: 3px 0px 5px 40px; position: relative; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 300; letter-spacing: normal; orphans: 2; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial; white-space: pre-wrap; min-width: 1px;">﻿</figcaption><!--EndFragment-->
</body>
</html>

## Principle of operation
This controller is using a diode operated Gray code encoding of button inputs. This shrinks needed wires to 7 for a total of 18 input combination. See schematic below. This is a cleaver way of building a simple IC free controller while limiting number of wires.

- As an example, if you press `*` while appling a weak pull-up on pin 5 (green), you will see that same pin go low if you apply a low state to either pin 2 (red) or 4 (yellow). Pin 1,2,3 and 4 are constantly scanned by going from high to low while observing pin 5. Combination of trigger readed gives which button is pressed on the keypad. Arm button is also read during this phase via pin 6 (blue).
- To read the joystick section, a low state is applied on pin 8 (grey) while weak pull-up is applied to pin 1,2,3 and 4.  If a direction is selected, it will make pin 1,2,3 or 4 to go low. During this phase, pin 5 (green) is disconnected (high-Z) to not interfere with direction reading. Fire button is also read during this phase via pin 6 (blue).

## The Coleco Super Action controller
![image](https://user-images.githubusercontent.com/18539931/210288021-32a2b966-a185-4630-86a4-c24c566221ca.png)

The Coleco Super Action controller added two buttons and a spinner to the original controller. Using pin 7 and pin 9 as a [quadrature two-input A-B](https://github.com/retronicdesign/USBJoystickAdapter_v3.2/wiki/Amiga,-Atari-and-Mac-Classic-Mouse#theory-of-operation) for the spinner and another combination of diodes for purple and blue triggers.  Note that on this controller, arm button is now yellow fire and fire button is red fire button.

## Schematic of a Coleco Vision controller
![image](https://user-images.githubusercontent.com/18539931/210285570-0ba91526-7285-4ba8-8bcd-4314bcf7ce86.png)
