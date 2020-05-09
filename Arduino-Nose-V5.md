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
Not a very good solution as I need time and headers!




