# objectives 
Learn, analyse gas sensors.

# architecture
![](https://github.com/ruimmpires/arduino-nose/blob/master/architecture.png)
## The Nose
...code functions ...

## InfluxDB
Running as a container from here: https://hub.docker.com/_/influxdb  
`docker pull influxdb`  
`docker run -d -p 8086:8086 \`  
    `-v $PWD:/var/lib/influxdb \`  
    `influxdb`  
full instructions here https://thenewstack.io/how-to-setup-influxdb-telegraf-and-grafana-on-docker-part-1/  
http://0.0.0.0:8086/  
config:  /etc/influxdb/influxdb.conf  

## Grafana
Running as a container from here: https://hub.docker.com/_/grafana
docker pull grafana/grafana
docker run -d -p 3000:3000 grafana/grafana  
http://0.0.0.0:8086/  admin/*******

### MQTT
http://mqtt.org/

## Python part
### Visualization
https://github.com/d3/d3/wiki/Gallery
