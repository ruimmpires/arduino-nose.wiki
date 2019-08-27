# Welcome to the arduino-nose wiki!

Using Pychart + Arduino IDE
http://samclane.github.io/Pycharm-Arduino/

Using Fritzing 
http://fritzing.org/home/
launching as /home/rpires/fritzing/fritzing-0.9.3b.linux.AMD64/Fritzing

## The original project
This project is based on a 1998 project which was able to detect gas patterns with a few sensors. This new project reuses some scrapped sensors.
![](https://github.com/ruimmpires/arduino-nose/blob/master/IMG_20190731_004009.jpg)
The main concept is that we don't need expensive and specific sensor per gas type. If we have enough gas sensors that respond in a different way to each gas, we can get and anaçlyze a matrix of values per gas.
![](https://github.com/ruimmpires/arduino-nose/blob/master/gas_spectrum.jpg)
In this project we used about 14 different sensors from Tamagushi, such as the TGS family.
![](https://github.com/ruimmpires/arduino-nose/blob/master/tgs2281_diagram.jpg)
![](https://github.com/ruimmpires/arduino-nose/blob/master/tgs2600_diagram.jpg)
Built a small box with a fan, connect to a ADC PC-card.
![](https://github.com/ruimmpires/arduino-nose/blob/master/sniffer_prototype_sensors.jpg)
![](https://github.com/ruimmpires/arduino-nose/blob/master/sniffer_prototype.jpg)
Then tested the response to specific gases, with a program writen in C
![](https://github.com/ruimmpires/arduino-nose/blob/master/gas_recognition_methods.jpg)
And assessed the different algorithms with what we didn't at the time, training data.
![](https://github.com/ruimmpires/arduino-nose/blob/master/gas_response.jpg)

## This project, V1
Only 2 gas sensors and a temperature sensor, surely not enough to do much.
![](https://github.com/ruimmpires/arduino-nose/blob/master/arduino_nose_v1.jpg)
## Data sample
07:53:57.174 -> 33.00C,4.98V,93.00%,80.00%,85.00%,56.93k,53.21k,502.00k,399.60k,282.57k,239.76k,
Screenshot of Arduino Serial Plotter when the nose detected some gas.
![Screenshot of Arduino Serial Plotter when the nose detected some gas.](https://github.com/ruimmpires/arduino-nose/blob/master/Screenshot%20of%20Arduino%20Serial%20Plotter%20when%20the%20nose%20detected%20some%20gas.png)
## Code in git
In this first version it only reads the sensors, calculates the Sensor resistance (Rs), and then, for easier analysis, calculates the % of the change compared to the maximum. Note that maximum resistance of these sensors is met at "clean" conditions.