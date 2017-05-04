# The ILI9341 240x320 TFT board SD card reader connect with minibal board SPI bus.
![ConnectSDCard](https://github.com/bekeband/images/blob/master/ConnectSDCard.JPG?raw=true)

Connections:

Port
Function
Display function (ILI 9341)
Touch control function (XPT2046)
SD card connector SPI port
3.3 V
+ 3.3 V
VCC
VCC
VCC
GND
GND
GND
GND
GND
PA4 SPI1_NSS
Out
CS
-
-
PA3
Out
Reset
-
-
PA1
Out
D/C
-
-
PA7 SPI1_MOSI
Out
SDI (MOSI)
-
-
PA5 SPI1_SCK
Out
SCK
-
-
PA6 SPI1_MISO
In
SDO (MISO)
-
-
PB0
TRAN
LED
-
-
PB10
In
-
T_IRQ
-
PB14 SPI2_MISO
In
-
T_DO
SD_MISO
PB15 SPI2_MOSI
Out
-
T_DIN
SD_MOSI
PB13 SPI2_SCK
Out
-
T_CLK
SD_SCK
PB12 SPI2_NSS
Out
-
T_CS
-
PB11
Out
-
-
SD_CS

