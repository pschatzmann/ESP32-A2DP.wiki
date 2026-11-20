Only the __regular ESP32__ microcontrollers are fully supported! The __ESP32-S31__ supports Classic Bluetooth, but it is not enabled in Arduino, so you will need to use IDF to make things work.

The esp32-s2, esp32-s3, esp32-c2, esp32-c3 and other variants do not support __Classic Bluetooth__ at all, so A2DP is not possible.

Please do not file any issues or discussions! 

If you have any doubt, check the __datasheet of your processor__ and verify that Classic Bluetooth is available.