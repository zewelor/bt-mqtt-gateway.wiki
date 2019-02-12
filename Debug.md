To run bt-mqtt-gateway in debug mode

`sudo ./gateway.py -d`

To check systemd service logs

`journalctl -xef -u bt-mqtt-gateway`

Viewing MQTT messages

`mosquitto_sub -h localhost -d -t '#'`