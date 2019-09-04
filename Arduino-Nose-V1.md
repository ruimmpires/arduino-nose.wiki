Only 2 gas sensors and a temperature sensor, surely not enough to do much.
I've however connected a relay board to the digital outputs.
![](https://github.com/ruimmpires/arduino-nose/blob/master/arduino_nose_v1.jpg)
## Code in git
In this first version it only reads the sensors, calculates the Sensor resistance (Rs), and then, for easier analysis, calculates the % of the change compared to the maximum. Note that maximum resistance of these sensors is met at "clean" conditions.
## Sensor data
The sensor resistance (Rs) is constantly evaluated in order to get the maximum (R0) and then calculate its change as Rs/R0.
As described in the sensor data sheets, Rs=(Vc-Vl)*Rl/Vl=(VcRl)/Vl-Rl.
As I used Vc=Vh=5v and Rl=10k, Rs=5000/Vl-1000.
Here, Vl is the voltage at the Rl, which is measured by arduino in its ADC inputs.
With this I could get some data, e.g. via Arduino Serial Plotter when the nose detected some different gases.
![Screenshot of Arduino Serial Plotter when the nose detected some gas.](https://github.com/ruimmpires/arduino-nose/blob/master/Screenshot%20of%20Arduino%20Serial%20Plotter%20when%20the%20nose%20detected%20some%20gas.png)
Whenever the arduino is restarted, the new R0 is calculated, as if these are the new "clean" air conditions.
![](https://github.com/ruimmpires/arduino-nose/blob/master/serial_plotter_arduino_restart.jpg)
## Data samples
https://github.com/ruimmpires/arduino-nose/blob/master/DATALOG_3Sept2019.CSV
## next steps:
* v2 collect data in csv file on local sdcard
* v3 display some messages such as "nasty smell"
* v4 identify some gases
* v5 do some actions, possibly using current relay boards

