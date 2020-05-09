Draft presentation
https://docs.google.com/presentation/d/1_IJIpkb6G8Ft4mhlvQkERTyRq_qtCSearUf48gGLszA/edit?usp=sharing

# Using MQ sensors
https://www.banggood.com/9Pcs-MQ2-MQ-3-MQ-4-MQ-5-MQ-6-MQ-7-MQ-8-MQ-9-MQ-135-Gas-Sensor-Module-For-Arduino-p-1005800.html?rmmds=myorder&cur_warehouse=CN

For the sake of simplicity, the selected sensors are only MQ2, MQ3, MQ4, MQ5, MQ6, MQ8
MQ2 - gas fuel
MQ3 - alcohol
MQ4 - methane
MQ5 - natural gas
MQ6 - LNG
MQ8 - industrial pollutants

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
`home/nose 00:21:02,228,0,265,233,271,0`
`home/nose 00:21:02,230,0,262,236,259,0`
`home/nose 00:21:02,188,0,233,207,231,0`
`home/nose 00:21:03,194,0,237,208,225,0`








