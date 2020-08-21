Welcome to the Indoor-Localization-TinyML Wiki!

I'm working with Heltec ESP32 OLED Wifi Kit. 

A nice introduction can be found at:
https://www.youtube.com/watch?v=dk-01OpKYuQ

To enable BLE on the ESP32, downloaded the sketch (.ino) from:
https://github.com/Heltec-Aaron-Lee/WiFi_Kit_series/blob/master/esp32/libraries/BLE/examples/BLE_iBeacon/BLE_iBeacon.ino

Important tips:
* Change upload speed on Arduino INE to 115200 (check pic below)
* Select Wifi Kit 32 Arduino INE

* Before uploading to the board, you need to do the following:
	1. Press and hold RESET
	2. Press and release BOOT
	3. Release the RESET
        Start programming.
* Change iBEACON rate to 1 sec:
        #define GPIO_DEEP_SLEEP_DURATION     1  // sleep x seconds and then wake up


 ![](https://github.com/sstanislava/Indoor-Localization-TinyML/blob/master/esp32.png)
