# Testing

## Public mqtt broker
* test.mosquitto.org at [mosquitto.org](https://mosquitto.org/)

## Mosquitto_[pub|sub]

`-d` debug `--insecure` if your hostname isn't listed in the .ca

For instance

`mosquitto_pub -h iot.eclipse.org -t xamtest -m "Date; `date` hello World" -p 8883 --cafile /etc/ssl/certs/ca-bundle.trust.crt -d --insecure`

### port 1883
``mosquitto_pub -h 192.168.1.222  -t xamtest -m "`date` Howdy It works!"``
### port 8883 TLS

I'm trying to get a uniform mosquitto_pub to work. Still researching. Meanwhile I've found that these work.

#### Debian
``mosquitto_pub -h iot.eclipse.org -t xamtest -m "`date` hello again" -p 8883 --capath /etc/ssl/certs/``
#### CentOS
``mosquitto_pub -h iot.eclipse.org -t xamtest -m "Date; `date` hello World" -p 8883 --cafile /etc/ssl/certs/ca-bundle.trust.crt``
