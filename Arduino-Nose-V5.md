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


## MQTT monitoring in Zabbix
### How to install easily Zabbix in Fedora
Follow this [guide](https://www.hiroom2.com/2018/07/04/fedora-28-zabbix-en/)

### MQTT broker monitoring
It is possible to monitor the MQTT broker with Zabbix. This is still not working but I installed the [template](https://share.zabbix.com/cat-app/mqtt-emq) successfully. The installation is well documented in [github](https://github.com/viniciusbo/zabbix-emqtt). However I don't get any data.

### MQTT message logging in Zabbix
This would be great. Seems this is possible and well documented in [github](https://github.com/kylegordon/mqtt-zabbix). However I can't make the service to start. The documentation does no work in fedora, so I tweaked a bit.
`git clone https://github.com/pistolero/zbxsend /tmp/zbxsend`  
`cd /tmp/zbxsend`  
`sudo python setup.py install`  
`mkdir /etc/mqtt-zabbix/`  
`git clone git://github.com/lfsousa/mqtt-zabbix.git /usr/local/mqtt-zabbix/`  
`cp /usr/local/mqtt-zabbix/mqtt-zabbix.cfg.example /etc/mqtt-zabbix/mqtt-zabbix.cfg`  
`cp /usr/local/mqtt-zabbix/mqtt-zabbix.init /etc/init.d/mqtt-zabbix`  
`update-rc.d mqtt-zabbix defaults`  HERE this fails and I replaced with sudo chkconfig --add mqtt-zabbix  
`cp /usr/local/mqtt-zabbix/mqtt-zabbix.default /etc/default/mqtt-zabbix`  
`## Edit /etc/default/mqtt-zabbix, /etc/mqtt-zabbix/mqtt-zabbix.cfg to suit`  
`cp /usr/local/mqtt-zabbix/keys.csv.example /etc/mqtt-zabbix/keys.csv`  
`## Edit /etc/mqtt-zabbix/keys.csv to suit. Be sure to avoid spaces, and keep it as one key per topic`  
`/etc/init.d/mqtt-zabbix start`  HERE i replaced with systemctl status mqtt-zabbix.service  

Anyway I get the message that the service fails:  
`mqtt-zabbix.service - LSB: mqtt-zabbix daemon start/stop script`  
   `Loaded: loaded (/etc/rc.d/init.d/mqtt-zabbix; generated)`  
   `Active: failed (Result: exit-code) since Tue 2020-05-12 23:16:17 WEST; 15min ago`  
     `Docs: man:systemd-sysv-generator(8)`  
  `Process: 18763 ExecStart=/etc/rc.d/init.d/mqtt-zabbix start (code=exited, status=1/FAILURE)`  
      `CPU: 4ms`  

##MQTT messages into SQL
Trying this guide using python: [Logging MQTT Sensor Data to SQL DataBase With Python](http://www.steves-internet-guide.com/logging-mqtt-sensor-data-to-sql-database-with-python/)
Other ideas:
* https://www.instructables.com/id/Store-Messages-From-Mosquitto-MQTT-Broker-Into-SQL/
* https://iotbytes.wordpress.com/store-mqtt-data-from-sensors-into-sql-database/
Also has failed.

##Using python to create a nice csv with date, values and show them in an HTML file
###MQTT collection  
Using the script **mqtt_log_v5.sh** that  will collect all MQTT data to a file.  
###Python script running every 5 minutes
This python script:
* looks for the latest log
* collects the latest data of the required MQTT topic
* stores the data in a new csv file along with the date and time
* 