The ESP32 only supports either Bluetooth or WIFI, but not both at the same time. So if you use A2DP, you will not be able to use any functionality which depends on WIFI (e.g. FreeRTOS queues).

So please do not file [any new issue](https://github.com/pschatzmann/ESP32-A2DP/issues/19) when this is not working!