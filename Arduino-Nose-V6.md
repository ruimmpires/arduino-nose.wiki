# objectives 
Learn, analyse gas sensors.

# architecture
![](https://github.com/ruimmpires/arduino-nose/blob/master/architecture.png)
## The Nose
...code functions ...

## InfluxDB
Running as a container from here: https://hub.docker.com/_/influxdb  
`docker pull influxdb`  
docker run -d -p 8086:8086 --user 969:963 --name=influxdb -v /etc/influxdb/influxdb.conf:/etc/influxdb/influxdb.conf -v /var/lib/influxdb:/var/lib/influxdb influxdb -config /etc/influxdb/influxdb.conf  
full instructions here https://thenewstack.io/how-to-setup-influxdb-telegraf-and-grafana-on-docker-part-1/  
http://0.0.0.0:8086/  
config:  /etc/influxdb/influxdb.conf  
**issues:**  
1. influxdb web gui does not start but seems to answer correcly to a curl  
`curl -G http://localhost:8086/query --data-urlencode "q=SHOW DATABASES"`  
`{"results":[{"statement_id":0,"series":[{"name":"databases","columns":["name"],"values":[["weather"]]}]}]}
`  
Interesting [info in this link](https://docs.influxdata.com/influxdb/v1.5/tools/web_admin/):  
_As of version 1.3, the web admin interface is no longer available in InfluxDB. The interface does not run on port 8083 and InfluxDB ignores the [admin] section in the configuration file if that section is present. Chronograf replaces the web admin interface with improved tooling for querying data, writing data, and database management._  
2. log error:  
`docker container logs -f --since 10m influxdb`  
`ts=2020-05-10T23:16:30.001070Z lvl=info msg="failed to store statistics" log_id=0MhCI55G000 service=monitor error="database not found: _internal"`  
`ts=2020-05-10T23:16:40.000709Z lvl=info msg="Failed to create storage" log_id=0MhCI55G000 service=monitor db_instance=_internal error="open /var/lib/influxdb/meta/meta.dbtmp: permission denied"`  

**Check:**  
`docker exec -it influxdb /bin/bash`  
`influx`  
`Connected to http://localhost:8086 version 1.8.0`  
`InfluxDB shell version: 1.8.0`  
`> SHOW USERS`  
`user  admin`  
`----  -----`  
`admin true`  
`There was an error writing history file: open /.influx_history: permission denied`  
`> SHOW DATABASES`  
`name: databases`  
`name`  
`----`  
`weather`  
`There was an error writing history file: open /.influx_history: permission denied`  


## Grafana
Running as a container from here: https://hub.docker.com/_/grafana
docker pull grafana/grafana
docker run -d -p 3000:3000 grafana/grafana  
http://0.0.0.0:8086/  admin/*******

## Telegraph
config file: /etc/telegraf/telegraf.conf  
connects to influxdb with admin/admin123  
docker run -d --user 968:962 --name=telegraf \
      --net=container: \
      -e HOST_PROC=/host/proc \
      -v /proc:/host/proc:ro \
      -v /etc/telegraf/telegraf.conf:/etc/telegraf/telegraf.conf:ro \
      telegraf

### MQTT
http://mqtt.org/

## Python part
### Visualization
https://github.com/d3/d3/wiki/Gallery
