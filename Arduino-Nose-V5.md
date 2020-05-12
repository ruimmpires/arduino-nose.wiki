Draft presentation
https://docs.google.com/presentation/d/1_IJIpkb6G8Ft4mhlvQkERTyRq_qtCSearUf48gGLszA/edit?usp=sharing

# Using MQ sensors
https://www.banggood.com/9Pcs-MQ2-MQ-3-MQ-4-MQ-5-MQ-6-MQ-7-MQ-8-MQ-9-MQ-135-Gas-Sensor-Module-For-Arduino-p-1005800.html?rmmds=myorder&cur_warehouse=CN

For the sake of simplicity, the selected sensors are only MQ2, MQ3, MQ4, MQ5, MQ6, MQ8
* MQ2 - gas fuel
* MQ3 - alcohol
* MQ4 - methane
* MQ5 - natural gas
* MQ6 - LNG
* MQ8 - industrial pollutants

# Hardware
The above sensors connected to a ESP32, in a box with a fan.
![](https://github.com/ruimmpires/arduino-nose/blob/master/nose_hw_1.jpg)
![](https://github.com/ruimmpires/arduino-nose/blob/master/nose_hw_2.jpg)


# Code
Check release v5 in the code section.

# Data collection

## simple MQTT to file
Via mosquitto in another laptop:  
mosquitto_sub -v -h 192.168.1.201 -t 'home/nose' >> log  
Using a simple script named mqtt_log_v5.sh  
Example output:  
`home/nose time,MQ2,MQ3,MQ4,MQ5,MQ6,MQ8`  
`home/nose 00:20:59,189,0,236,205,247,0`  
`home/nose 00:20:59,189,0,229,208,247,0`  
`home/nose 00:21:00,197,0,236,207,247,0`  
`home/nose 00:21:00,187,0,227,202,242,0`  
`home/nose 00:21:00,188,0,227,204,246,0`  
`home/nose 00:21:00,187,0,231,204,240,0`  
`home/nose 00:21:00,198,0,233,203,244,0`  
`home/nose 00:21:01,219,0,263,240,271,0`  
`home/nose 00:21:01,217,0,255,234,272,0`  
`home/nose 00:21:01,197,0,235,202,238,0`  
`home/nose 00:21:01,219,0,263,240,274,0`  
`home/nose 00:21:01,221,0,259,233,284,0`  
`home/nose 00:21:01,227,0,266,239,270,0`  
`home/nose 00:21:02,219,0,262,234,271,0`  


## Visualization and data analysis
### Raw data
There is too much noise
![](https://github.com/ruimmpires/arduino-nose/blob/master/python_log_visualization_raw.png)

### Smoothing with moving average
Looks better now.
![](https://github.com/ruimmpires/arduino-nose/blob/master/python_log_visualization_smoothing.png)

### Normalization
Some sensors react a lot while others don't, so let's normalize to 0-1 range.
Looks much better now.
![](https://github.com/ruimmpires/arduino-nose/blob/master/python_log_visualization_normalized.png)

### Correlation
![](https://github.com/ruimmpires/arduino-nose/blob/master/python_log_visualization_seaborn1.png)
![](https://github.com/ruimmpires/arduino-nose/blob/master/python_log_visualization_seaborn_correlation.png)
	MQ2	MQ3	MQ4	MQ5	MQ6	MQ8  
MQ2	1.000000	0.139328	0.954727	0.963763	0.713534	0.236020  
MQ3	0.139328	1.000000	0.174298	0.178184	0.530747	0.031651  
MQ4	0.954727	0.174298	1.000000	0.885716	0.778636	0.254080  
MQ5	0.963763	0.178184	0.885716	1.000000	0.735975	0.270280  
MQ6	0.713534	0.530747	0.778636	0.735975	1.000000	0.530268  
MQ8	0.236020	0.031651	0.254080	0.270280	0.530268	1.000000  
Seems some sensors may be a bit unuseful, but I only tried 3 gases. I expect they will behave differently.

All done in a python script name log_visualization.py
import pandas as pd
`df = pd.read_csv("log/anose-2020-05-12.csv")`  
`#clean-up the "home/nose "`  
`#df1 = df.replace({'home/nose':None})`  
`#didn't work, so I am removing the column 1`  
`df1 = df.drop("home/nose time", axis=1)`  
`#Moving average window of 20`  
`df2 = df1.rolling(window=20).mean()`  
`#normalization 0-1`  
`df4=(df2-df2.min())/(df2.max()-df2.min())`  
`df4.to_csv(r'/home/rpires/git/arduino_nose/log/anose-2020-05-12_normalized.csv', index = False)`  
To be improved:  
* normalized logs stored in other folder, as a parameter
* the script goes through all logs in the log folder, as a parameter


