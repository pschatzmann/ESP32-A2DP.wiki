For the time beeing only the __regular ESP32__ microcontrollers are supported.
The esp32-s2, esp32-s2 and esp32-c2 do not support classic bluetooth, so A2DP is not possible.
In theory the esp32-s3 should work but there are still issues:
- [Compile errors from ADF](https://github.com/espressif/arduino-esp32/issues/5771)
- A2DP is not activated in Arduino for the esp32-s3 - so it will not be supported in Arduino