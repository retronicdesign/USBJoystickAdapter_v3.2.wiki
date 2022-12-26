![image](https://user-images.githubusercontent.com/18539931/209449451-48fbc8da-5057-491f-8848-10dcc14040e6.png)

# Atari Paddles pinout
![image](https://user-images.githubusercontent.com/18539931/209577270-55b55127-8072-48f5-a07c-bdf7477a049b.png)

<html>
<body>
<!--StartFragment-->

PIN | FUNCTION |   |   |  
-- | -- | -- | -- | --
1 | NC |   |   |  
2 | NC |   |   |  
3 | PADDLE 1 BUTTON |   |   |  
4 | PADDLE 2 BUTTON |   |   |  
5 | PADDLE 2 POT |   |   |  
6 | NC |   |   |  
7 | +5V |   |   |  
8 | GND |   |   |  
9 | PADDLE 1 POT |   |   |  

<figcaption role="textbox" aria-multiline="true" aria-label="Table caption text" class="block-editor-rich-text__editable wp-element-caption rich-text" contenteditable="true" style="box-sizing: border-box; color: rgb(102, 102, 102); font-size: 13px; text-align: left; font-family: Georgia, serif; margin-bottom: 1.625em; max-width: calc(100% - 18px); padding: 3px 0px 5px 40px; position: relative; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 300; letter-spacing: normal; orphans: 2; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial; white-space: pre-wrap; min-width: 1px;">﻿</figcaption><!--EndFragment-->
</body>
</html>	﻿

# Atari Paddles principle of operation
Atari style paddles were used on Atari 2600 consoles and Commodore 64. There is a noticeable difference between these two models; Atari uses a 1MΩ variable resistor while Commodore a 460kΩ.  This change the transfer curve to be read and thus different values has to be put in the firmware.

Because paddles are analog controllers, they are read in a very different fashion that numeric controllers like joysticks. Original design of these controllers was made in mid '70 and were meant for rather slow 8-bit computers with limited I/O functionality. Don't even think about analog to digital converters! They were complex and expensive. The value of the variable resistor was measure by an RC circuitry controlled by the CPU on a simple TTL I/O port. Trick is to start a timer after forcing the capacitor to ground and fully discharge it. Then the port is released to high impedance thus [charging the capacitor at R times C rate](https://www.electronics-tutorials.ws/rc/rc_1.html). Once the TTL high level reached, timer is read. Value of the timer is directly proportional to the R value of the pot, corresponding the knob position. Formulae is τ=RC, where R is the pot resitance in Ohms plus the small resistance on the port, C is the capacitance in Farad and τ is the charge time ins seconds. Charging curve is almost linear, thus giving a linear control to the player.

## Charging curve diagram
![image](https://user-images.githubusercontent.com/18539931/209574743-a3fddba1-ec88-4492-9086-89ecf09b61c8.png)

## Circuit simulation
You can try this yourself with the simulation on the [Falstad Circuit Simulator Applet](https://www.falstad.com/circuit/circuitjs.html?ctz=CQAgjCAMB0l3BWEAmALNVA2AnGbBmZZTVIyVEBAdksskoFMBaMMAKACcUrlxtf8CXnl70wADjhtkkbN15EKyHiHzkoITNHHNxq2HDDIwqMJgSYi40XTYBzeavXKB+TBshswVCoOH8QLAoRcHB4eChobGwEcLj4CAAlBgBnAEsUgBcAQwA7AGMGNgB3R0VHEM9USD1sdxk9VD0GjQh6T2y+BRqQOpQeuTAkFiQweNV9BONTc0tkazDwkq6VlxXPRNW0FGqUbfbA+nwPSIQ2TZnwKndL1ht6XaQDmDOAe0DNCgfZOSeDOGw1wsyCeKA++DYQA). Use the resistor slider to change the pot postion and hit "Reset" then "Start" buttons to see the charge time.

![image](https://user-images.githubusercontent.com/18539931/209576284-a146e3e6-ea14-427e-8d7e-f857ef17c3ff.png)

## Schematic of the paddle circuitry of the Atari 2600 (1976)
![image](https://user-images.githubusercontent.com/18539931/209449546-a9820116-e5d4-4a3b-9ba1-8d846d1ef2b9.png)

If you look closely to our adapter's schematic, you'll see that we replicated this circuitry. This ensure that your hardware will react exactly as it was in 1976! Only difference is that we changed the RC values from 10kΩ, 220pF to 1.8kΩ and 68nF. 

## Analog reading section of the adapter
![image](https://user-images.githubusercontent.com/18539931/209576630-c0d29be5-cdb4-4418-b73a-2fc429ea9a93.png)

As you can see, pins 4, 5, 8 and 9 has a secondary RC section. These were added to support many type of paddles and analog joysticks that were once out there. Atari and C64 paddles uses pin 9 and 5 for controller 1 an 2 respectively.

