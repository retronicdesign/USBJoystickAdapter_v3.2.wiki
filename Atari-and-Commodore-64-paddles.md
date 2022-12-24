![image](https://user-images.githubusercontent.com/18539931/209449451-48fbc8da-5057-491f-8848-10dcc14040e6.png)

# Atari Paddles principle of operation
Atari style paddles were used on Atari 2600 consoles and Commodore 64. There is a noticeable difference between these two models; Atari uses a 1 mega Ohm variable resistor while Commodore a 460 kilo Ohm.  This change the transfer curve to be read and thus different values has to be put in the firmware.

Because paddles are analog controllers, they are read in a very different fashion that numeric controllers like joysticks. Original design of these controllers was made in early '70 and were meant for rather slow 8-bit computers with limited I/O functionality. Don't even think about analog to digital converters! They were complex and expensive. The value of the variable resistor was measure by an RC circuitry controlled by the CPU on a simple TTL I/O port. Trick is to start a timer after forcing the capacitor to ground that fully discharge it. Then the port is released to high impedance thus [charging the capacitor at R times C rate](https://www.electronics-tutorials.ws/rc/rc_2.html). Once the TTL one level reached, timer is read. Value of the timer is directly proportional to the R value of the pot, thus the knob position because we know the constant RC values connected to the port.  Because the resistance of the pot is a lot greater than the one use in the RC circuit (1 mega Ohm vs 1.8 kilo Ohm), charging curve is almost linear, thus giving a linear control to the player, from far clockwise to far counter-clockwise.

## Schematic of the paddle circuitry of the Atari 2600 (1976)
![image](https://user-images.githubusercontent.com/18539931/209449546-a9820116-e5d4-4a3b-9ba1-8d846d1ef2b9.png)

If you look closely to our adapter's schematic, you'll see that we replicated this circuitry. This ensure that your hardware will react exactly as it was in 1976!