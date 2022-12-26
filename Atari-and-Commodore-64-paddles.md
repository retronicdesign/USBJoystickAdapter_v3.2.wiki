![image](https://user-images.githubusercontent.com/18539931/209449451-48fbc8da-5057-491f-8848-10dcc14040e6.png)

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

## Analog reading section of the schematic of the adapter
![image](https://user-images.githubusercontent.com/18539931/209576630-c0d29be5-cdb4-4418-b73a-2fc429ea9a93.png)
As you can see, pins 4, 5, 8 and 9 has a secondary RC section. These were added to support many type of paddles and analog joysticks that were once out there. Atari and C64 paddles uses pin 5 and 9 for controller 1 an 2 respectively.