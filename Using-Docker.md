## Installation - Docker (recommended)

[View sofar2mqtt-python on Dockerhub](https://hub.docker.com/repository/docker/rpearce/sofar2mqtt-python)

```bash 
docker pull rpearce/sofar2mqtt-python:latest
docker run -d \
  --name sofar2mqtt \
  -e MQTT_HOST=192.168.0.x \
  -e CONFIG_FILE=sofar-hyd-ep.json \
  -e TTY_DEVICE=/dev/ttyUSB0 \
  --device=/dev/ttyUSB0
  rpearce/sofar2mqtt-python:latest
```

You can also use Docker compose:

```bash
 sofar2mqtt:
    container_name: sofar2mqtt
    image: rpearce/sofar2mqtt-python:latest
    restart: unless-stopped
    environment:
      - MQTT_HOST=192.168.1.0
      - MQTT_PORT=1883
      - MQTT_USERNAME=mqtt
      - MQTT_PASSWORD=redacted
      - TTY_DEVICE=/dev/ttyUSB0
    devices:
      - /dev/ttyUSB0:/dev/ttyUSB0
```
