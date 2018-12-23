### broadlink-rm

This plugin allows you to control your RM Mini and RM Pro with HomeKit using the Home app and Siri.

 + [ npm ](https://www.npmjs.com/package/homebridge-broadlink-rm)
 + [ github ](https://github.com/lprhodes/homebridge-broadlink-rm#readme)
 + [ Documentation ](https://lprhodes.github.io/slate/)

To be used with:
 
 + [RM mini 3](http://www.ibroadlink.com/rmMini3/)
 + [RM Pro ](http://www.ibroadlink.com/rmPro/)


### gpio-device

Homebridge GPIO device expose several HomeKit accessories interacting with GPIO

 + [ github ](https://github.com/dubocr/homebridge-gpio-device#readme)
 + [ npm ](https://www.npmjs.com/package/homebridge-gpio-device)

To be used with:

 + [Ultrasonic Distance Sensor](https://thepihut.com/collections/raspberry-pi-hats/products/ultrasonic-distance-sensor-hcsr04?variant=1054704288)
 + [PIR Motion Sensor Module](https://thepihut.com/products/pir-motion-sensor-module)
 + [relais modul](https://www.amazon.de/8-Kanal-Optokoppler-8-Channel-Arduino-Raspberry/dp/B00AEIDWXK)


### dht 

Supports integration of a DHT11/DHT21/DHT22/DHT33/DHT44 Temperature/Humidity Sensor into hombridge via the pigpio library on a Raspberry PI. I have tried numerous other interface methods for the DHT22, and found that this was least problematic. Also includes optional reporting of the RaspBerry PI CPU Temperature. This latest version splits the temperature and humidity into separate sensors, so they are readable from the home screen icon. Historical display of temperature data is available via HomeKit apps thats support graphing.


 +[ npm ](https://www.npmjs.com/package/homebridge-dht)
 +[ github ](https://github.com/NorthernMan54/homebridge-dht#readme)
 +[ Documentation ](https://www.instructables.com/id/RPIHomeBridge-TemperatureHumidity-Sensor/)

To be used with:

 + [temperature-humidity sensor](https://thepihut.com/products/adafruit-dht22-temperature-humidity-sensor-extras)


### script2

Execute custom scripts via homekit apps.

 + [ github ](https://github.com/pponce/homebridge-script2#readme)
 + [ npm ](https://www.npmjs.com/package/homebridge-script2)

To be used with:
  
 #!/bin/sh

### platform-maxcube

Homebridge plugin to bring the eq-3 Max! Cube to Apples HomeKit. Automatically registers all configured devices so that you should instantly be able to control your home heating through Siri & HomeKit.

 + [ github ](https://github.com/normen/homebridge-platform-maxcube#readme)
 + [ npm ](https://www.npmjs.com/package/homebridge-platform-maxcube)

To be used with:

 + [ eQ-3 MAX!](https://www.eq-3.com/products/max/max-house-solution.html)
