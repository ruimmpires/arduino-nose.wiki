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
**issues: **  
1. influxdb web gui does not start but seems to answer correcly to a curl  
2. log error:  
`docker container logs -f --since 10m influxdb`  
`ts=2020-05-10T23:16:30.001070Z lvl=info msg="failed to store statistics" log_id=0MhCI55G000 service=monitor error="database not found: _internal"`  
`ts=2020-05-10T23:16:40.000709Z lvl=info msg="Failed to create storage" log_id=0MhCI55G000 service=monitor db_instance=_internal error="open /var/lib/influxdb/meta/meta.dbtmp: permission denied"`  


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
