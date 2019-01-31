# Testing

## Mosquitto_[pub|sub]

### port 1883
``mosquitto_pub -h 192.168.1.222  -t test -m "`date` Howdy It works!"``
### port 8883 TLS
``mosquitto_pub -h redacted.org -t test -m "`date` hello again" -p 8883 --capath /etc/ssl/certs/``
