# next steps:
v2 collect data in csv file on local sdcard
v3 display some messages such as "nasty smell"
v4 identify some gases
v5 do some actions, possibly using current relay boards

# v2 collect data in csv file on local sdcard
Here it is, easier than thought, although had weird bad contacts in the breadboard.
https://github.com/ruimmpires/arduino-nose/blob/master/arduino_nose2.ino
I've used a micro-SD card holder which uses the SPI interface: 
https://www.arduino.cc/en/reference/SPI
![](https://github.com/ruimmpires/arduino-nose/blob/master/Micro_TF_Card_Module_SPI_Arduino.jpg)
I've bough this one here: https://www.banggood.com/Micro-TF-Card-Memory-Shield-Module-SPI-Micro-Storage-Card-Adapter-For-Arduino-p-919914.html?cur_warehouse=CN

More info about the card and how to use the libraries:
https://www.arduino.cc/en/Tutorial/Datalogger
https://www.arduino.cc/en/Reference/SDCardNotes

# data exported to python
![](https://github.com/ruimmpires/arduino-nose/blob/master/Figure_2.png)