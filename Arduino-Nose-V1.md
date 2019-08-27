Only 2 gas sensors and a temperature sensor, surely not enough to do much.
![](https://github.com/ruimmpires/arduino-nose/blob/master/arduino_nose_v1.jpg)
## Data sample
07:53:57.174 -> 33.00C,4.98V,93.00%,80.00%,85.00%,56.93k,53.21k,502.00k,399.60k,282.57k,239.76k,
Screenshot of Arduino Serial Plotter when the nose detected some gas.
![Screenshot of Arduino Serial Plotter when the nose detected some gas.](https://github.com/ruimmpires/arduino-nose/blob/master/Screenshot%20of%20Arduino%20Serial%20Plotter%20when%20the%20nose%20detected%20some%20gas.png)
## Code in git
In this first version it only reads the sensors, calculates the Sensor resistance (Rs), and then, for easier analysis, calculates the % of the change compared to the maximum. Note that maximum resistance of these sensors is met at "clean" conditions.