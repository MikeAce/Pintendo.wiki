# Pintendo - the next generation gaming console! :smile:

## Some Help with Git
* Selection of [GUIs](http://www.git-scm.com/downloads/guis) for Git
* The Git [GettingStarted](http://git-scm.com/book/en/v2/Getting-Started-Git-Basics) Guide

## Wiring
An adapter board can be found in _adapter/_.

### RPi2 Header

       Connection |   Name   | Pin | Pin |   Name    | Connection
-----------------:|:--------:|:---:|:---:|:---------:|:----------
                  |      3V3 |   1 |   2 | 5V        |
                  |  I2C_SDA |   3 |   4 | 5V        |
                  |  I2C_SCL |   5 |   6 | GND       | GND
               STB|   GPIO04 |   7 |   8 | TXD       | SNES_DATA0
                  |      GND |   9 |  10 | RXD       | SNES_DATA1
               CLK|   GPIO17 |  11 |  12 | GPIO18    | OE_N
           [1] G0 |   GPIO27 |  13 |  14 | GND       |
                A |   GPIO22 |  15 |  16 | GPIO23    | B
                  |      3V3 |  17 |  18 | GPIO24    | C
           [1] B1 | SPI_MOSI |  19 |  20 | GND       |
           [1] G1 | SPI_MISO |  21 |  22 | GPIO25    | D
           [1] R0 |  SPI_CLK |  23 |  24 | SPI_CE0_N | R1 [1]
                  |      GND |  25 |  26 | SPI_CE1_N | B0 [1]
                  |    ID_SD |  27 |  28 | ID_SC     |
           [2] G0 |   GPIO05 |  29 |  30 | GND       |
           [2] B0 |   GPIO06 |  31 |  32 | GPIO12    | R0 [2]
           [2] G1 |   GPIO13 |  33 |  34 | GND       |
           [2] R1 |   GPIO19 |  35 |  36 | GPIO16    | SNES_CLK
       SNES_LATCH |   GPIO26 |  37 |  38 | GPIO20    | B1 [2]
                  |      GND |  39 |  40 | GPIO21    | 


### HUB75 connector

Name | Pin | Pin | Name
----:|:---:|:---:|:----
  R0 |   1 |   2 | G0
  B0 |   3 |   4 | GND
  R1 |   5 |   6 | G1
  B1 |   7 |   8 | GND
   A |   9 |  10 | B
   C |  11 |  12 | D
 CLK |  13 |  14 | STB
OE_N |  15 |  16 | GND


### SNES Controller

This is the 10 Pin header on the adapter board.  
Connected are two SNES controller [0] and [1].  
Pin 10 may be soldered to the metal casing of a D-SUB 9 connector.

     Name | Pin | Pin | Name
---------:|:---:|:---:|:--------
  [0] 3V3 |   1 |   2 | CLK [0]
[0] LATCH |   3 |   4 | DATA [0]
  [1] 3V3 |   5 |   6 | CLK [1]
[1] LATCH |   7 |   8 | DATA [1]
     GND  |   9 |  10 | (Shield)

The plug of the controller has the following layout (wire colors of controller and extension cord are of course not identical):  
![](http://rn-wissen.de/wiki/images/f/f6/Snes_controller_pinout.jpg)



 Function | Pin | Controller | Extension
 --------:|:---:|:----------:|:---------
      3V3 |  1  | white      | green
      CLK |  2  | green      | yellow
    LATCH |  3  | orange     | white
     DATA |  4  | red        | red
      N/C |  5  |            |
      N/C |  6  |            |
      GND |  7  | black      | black

[More controller related stuff](http://rn-wissen.de/wiki/index.php?title=SNES_Controller)