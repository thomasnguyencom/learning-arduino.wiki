[Using the ESP8266 WiFi Module with Arduino Uno publishing to ThingSpeak](https://medium.com/@cgrant/using-the-esp8266-wifi-module-with-arduino-uno-publishing-to-thingspeak-99fc77122e82)

* https://thingspeak.com/channels/549493
* https://api.thingspeak.com/update?api_key=HGJMCPW0VQO2B3ZG&enabled=test

---------------------
| C | RXD   (RX)  | VCC   (5V) |
| H | GPIO0 (-)   | RST   (?) |
| I | GPIO2 (-)   | CH_PD (5V) |
| P | GND   (GND) | TXD   (TX) |
---------------------

ESP8266 | Arduino 
-----------------
     RX | RX 
 GPIO 0 | None 
 GPIO 2 | None
    GND | GND
-----------------
    VCC | 5v 
    RST | GND
  CH_PD | 5v 
     TX | TX 
AT+CWJAP=”gorideabike”,”tomisthebomb”
EOL