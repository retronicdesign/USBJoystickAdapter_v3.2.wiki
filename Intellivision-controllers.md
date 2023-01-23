![image](https://user-images.githubusercontent.com/18539931/210281762-19aac767-3159-4f27-b52e-7ca71e949dae.png)
# Pinout of Intellivision controller (Mattel original)
![image](https://user-images.githubusercontent.com/18539931/209577270-55b55127-8072-48f5-a07c-bdf7477a049b.png)


PIN | NAME  
-- | --
1 | ![image](https://placehold.co/15x15/8b4513/8b4513.png) Brown "Row1"  
2 | ![image](https://placehold.co/15x15/ffa500/ffa500.png) Orange "Disk2/Row2"  
3 | ![image](https://placehold.co/15x15/808080/808080.png) Grey "Row3"  
4 | ![image](https://placehold.co/15x15/000000/000000.png) Black "Row4"  
5 | ![image](https://placehold.co/15x15/FF0000/FF0000.png) Red (Ground) "Disk1/Gnd"  
6 | ![image](https://placehold.co/15x15/FFFF00/FFFF00.png) Yellow "Column1"  
7 | ![image](https://placehold.co/15x15/0000FF/0000FF.png) Blue "Column2"  
8 | ![image](https://placehold.co/15x15/FFFFFF/FFFFFF.png) White "Column3"  
9 | ![image](https://placehold.co/15x15/00FF00/00FF00.png) Green "Disc Button"  

# Pinout of Intellivision Flashback controller (AT Games version)
![image](https://user-images.githubusercontent.com/18539931/209577270-55b55127-8072-48f5-a07c-bdf7477a049b.png)

PIN | FUNCTION  
-- | --
1 | Black "Row4"  
2 | Yellow "Column1"  
3 | Red "Disk1/Gnd"  
4 | Orange "Disk2/Row2"  
5 | Green "Disk Button"  
6 | White "Column3"  
7 | Blue "Column2"  
8 | Grey "Row3"  
9 | Brown "Row1"  

# Pinout of Intellivision Flashback controller (Dollar General version)
![image](https://user-images.githubusercontent.com/18539931/209577270-55b55127-8072-48f5-a07c-bdf7477a049b.png)

PIN | FUNCTION  
-- | --
1 | Row1  
2 | Disk2/Row2  
3 | Row3  
4 | Row4  
5 | Disk1/Gnd  
6 | Column1  
7 | Column2  
8 | Column3  
9 | Disc Button  

# Principle of operation
This controller is using a diode operated Gray code encoding for its inputs. This shrinks needed wires to 8(+1) for a total of 31 input combination. See table below. This is a cleaver way of building a simple IC free controller while limiting number of wires. 

Note that the hardware lend also unofficial key combinations that can be decoded with specifically designed emulators. [JzIntv](http://intellivision.us/intvgames/jzintv/jzintv.php) is one of them.

Pin 5 is the ground and the rest of the pins are readed through the decoding scheme. Note that input pins has to be weak pulled-up to vcc. Output logic is negative.

Intellivision 1 and Intellivision 2 controllers uses the same pinout/ reading scheme.

# Intellivision controller decoding table

* Unlikely to other controllers/ joysticks, this controller has 16 directions instead of 8. Top Gray code of the table illustrate thoses combinations (D1 to D16). 
* Second "K" section are the keyboard buttons
* Third "S" section are the side buttons

![image](https://user-images.githubusercontent.com/18539931/214149885-c82f39d7-d697-47f0-b46d-547d0f8f5487.png)
![image](https://user-images.githubusercontent.com/18539931/214149950-45129a33-7d90-45cf-857c-82286963d121.png)


