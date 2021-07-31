The library has been developed to be used in Arduino, but it can also be used easily in [PlatformIO](https://platformio.org/).

1. Create a new PlatformIO Project.

2. Update the platformio.ini file in the root of the project:

```
[platformio]
description = A2DP Example
default_envs = esp32dev

[env:esp32dev]
platform = espressif32
board = esp32dev
framework = arduino
lib_deps = https://github.com/pschatzmann/ESP32-A2DP
build_flags = -DCORE_DEBUG_LEVEL=5
monitor_speed = 115200
```
3. Add your desired Arduino sketch into the __src directory__ e.g.
```
#include "BluetoothA2DPSink.h"

BluetoothA2DPSink a2dp_sink;

void setup() {
  a2dp_sink.start("MyMusic");  
}

void loop() {
}
```

The file name  does not matter - you could use e.g. simple.ino or main.cpp. You could take e.g. any sketch from the samples directory.

4. Compile the project

5. Upload the binary

6. Open a new Platformio Terminal

You should see some log messages.

7. Make adjustments
- You can extend the sketch with your own logic
- After you confirmed that everything is working you should consider to lower the lower the debug level in platformio.ini

### Final Comments
I was using the lib_deps functionality. As an alternative you could remove the ```lib_deps = https://github.com/pschatzmann/ESP32-A2DP``` and do a git clone ```https://github.com/pschatzmann/ESP32-A2DP``` into the __lib folder__ 



 

