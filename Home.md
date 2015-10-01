# Welcome to the Pintendo wiki!

Git [GettingStarted](http://git-scm.com/book/en/v2/Getting-Started-Git-Basics) Guide

## Wiring

Connection |   Name   | Pin | Pin |   Name    | Connection
----------:|:--------:|:---:|:---:|:---------:|:----------
           |      3V3 |   1 |   2 | 5V        |
           |  I2C_SDA |   3 |   4 | 5V        |
           |  I2C_SCL |   5 |   6 | GND       | GND
        STB|   GPIO04 |   7 |   8 | TXD       |
           |      GND |   9 |  10 | RXD       |
        CLK|   GPIO17 |  11 |  12 | GPIO18    | OE_N
    [1] G1 |   GPIO27 |  13 |  14 | GND       |
         A |   GPIO22 |  15 |  16 | GPIO23    | B
           |      3V3 |  17 |  18 | GPIO24    | C
    [1] B2 | SPI_MOSI |  19 |  20 | GND       |
    [1] G2 | SPI_MISO |  21 |  22 | GPIO25    | D
    [1] R1 |  SPI_CLK |  23 |  24 | SPI_CE0_N | [1] R2
           |      GND |  25 |  26 | SPI_CE1_N | [1] B1
 SNES_DAT1 |     ID_SD|  27 |  28 | ID_SC     | SNES_DAT2
    [2] G1 |   GPIO05 |  29 |  30 | GND       |
    [2] B1 |   GPIO06 |  31 |  32 | GPIO12    | [2] R1
    [2] G2 |   GPIO13 |  33 |  34 | GND       |
    [2] R2 |   GPIO19 |  35 |  36 | GPIO16    | SNES_CLK
SNES_LATCH |   GPIO26 |  37 |  38 | GPIO20    | [2] B2
           |      GND |  39 |  40 | GPIO21    | 

An adapter board can be found in [adapter/](adapter/).