### WIFI and A2DP Coexistence
The ESP32 only supports either Bluetooth or WIFI, but not both at the same time. So if you use A2DP, you will not be able to use any functionality which depends on WIFI.

So please do not file [any new issue](https://github.com/pschatzmann/ESP32-A2DP/issues/19) when this is not working!

### BlueTooth Classic A2DP and BLE Coexistence

You can use both A2DP and BLE at the same time. The precondition however is, that you set the bluetooth mode to ESP_BT_MODE_BTDM.
[An example](https://github.com/pschatzmann/ESP32-A2DP/blob/main/examples/bt_music_receiver_and_BLE/bt_music_receiver_and_BLE.ino) can be found in the examples directory.