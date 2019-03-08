# Resources
## Mqtt Overview
### Security
* [MQTT Security Fundamentals](https://rodaw.me/2SgfNhu) From HiveMQ 
* [OpenSSL Certificate Authority](https://jamielinux.com/docs/openssl-certificate-authority/) from jamielinux.com
* [How to: Create Your Own Test Certificate](https://docs.microsoft.com/en-us/previous-versions/msp-n-p/ff699202(v=pandp.10)) Microsoft Docs

## Clients
* [MqttClient Constructor (String, Int32, Boolean, MqttSslProtocols, RemoteCertificateValidationCallback, LocalCertificateSelectionCallback)](https://www.eclipse.org/paho/clients/dotnet/api/html/edd74122-b9d2-deaf-4905-06af5e03364c.htm) Investigate this for possible letsencrypt use.
* [mohaqeq fork of M2Mqtt](https://github.com/mohaqeq/paho.mqtt.m2mqtt) See [XamarinFormsMqttSample/MqttSample.Console/](https://github.com/jhalbrecht/XamarinFormsMqttSample/tree/master/MqttSample.Console) in this (my) repository
* [M2MqttClientDotnetCore 1.0.1](https://www.nuget.org/packages/M2MqttClientDotnetCore/) Another M2Mqtt rooted project
* [xamarin/mqtt](https://github.com/xamarin/mqtt)
* [ctacke/mqtt](https://github.com/ctacke/mqtt)
* [chkr1011/MQTTnet](https://github.com/chkr1011/MQTTnet) See; [Chkr1011MQTTnet.ConsoleApp](https://github.com/jhalbrecht/XamarinFormsMqttSample/tree/master/Chkr1011MQTTnet.ConsoleApp) in my repository.
  * [chkr1011/MQTTnet/wiki/Client](https://github.com/chkr1011/MQTTnet/wiki/Client) has some examples
### Samples
[aws-samples/iot-dotnet-publisher-consumer](https://github.com/aws-samples/iot-dotnet-publisher-consumer)

## Servers
* [test.mosquitto.org](test.mosquitto.org)
* [iot.eclipse.org](iot.eclipse.org)
* [mqtt/mqtt.github.io public_brokers](https://github.com/mqtt/mqtt.github.io/wiki/public_brokers) A table of some public brokers.
## Self Signed certificates

[SSL/TLS Client Certs to Secure MQTT](http://rockingdlabs.dunmire.org/exercises-experiments/ssl-client-certs-to-secure-mqtt) from rockingdlabs

[Generating a self-signed certificate using OpenSSL](https://www.ibm.com/support/knowledgecenter/en/SSWHYP_4.0.0/com.ibm.apimgmt.cmc.doc/task_apionprem_gernerate_self_signed_openSSL.html) from IBM

#### Notes
* Create .pfx you will be prompted to create password `openssl pkcs12 -export -in consoleclient.crt -inkey consoleclient.key -out consoleclient.pfx -certfile ca.crt`
* Convert .crt to .pem `openssl x509 -in mycert.crt -out mycert.pem -outform PEM`
### openssl 

* [The Most Common OpenSSL Commands](https://www.sslshopper.com/article-most-common-openssl-commands.html) from sslshopper
* [openssl cookbook](https://www.feistyduck.com/books/openssl-cookbook/) free ebook from feisty duck

