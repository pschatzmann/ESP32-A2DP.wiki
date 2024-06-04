This project can be used as component with the [Espressif IDF framework](https://docs.espressif.com/projects/esp-idf/en/latest/esp32/get-started/index.html). This has the advantage that you can use all the features with all the latest corrections that Expressive has made available.

I assume you have the IDF framework already installed and sourced (see the official [get started documentation](https://docs.espressif.com/projects/esp-idf/en/latest/esp32/get-started/) ).

Here is a quick summary on how to set up a new project using the ESP32-A2DP

- Create a new project (I used esp32-a2dp as project name)

```
idf.py create_project esp32-a2dp
cd esp32-a2dp
```
- set the Target Processor type (esp32)
```
idf.py set-target esp32
```

- Configure the Project

You can run ```idf.py menuconfig``` and activate Bluedroid and A2DP or add sdkconfig.defaults with the following content into the root of your project
```
CONFIG_BT_ENABLED=y
CONFIG_BTDM_CTRL_MODE_BLE_ONLY=n
CONFIG_BTDM_CTRL_MODE_BR_EDR_ONLY=y
CONFIG_BTDM_CTRL_MODE_BTDM=n
CONFIG_BT_BLUEDROID_ENABLED=y
CONFIG_BT_CLASSIC_ENABLED=y
CONFIG_BT_A2DP_ENABLE=y
CONFIG_BT_SPP_ENABLED=y
CONFIG_BT_BLE_ENABLED=n
```

- Add the "ESP32-A2DP" component to your project

```
mkdir components
cd components
git clone https://github.com/pschatzmann/ESP32-A2DP.git
```

- Define your main program component in the main project directory

First we need to convert the generated esp32-a2dp.c into a cpp file
```
cd main
mv esp32-a2dp.c esp32-a2dp.cpp
```

- Define the content of your main program esp32-a2dp.cpp. Example:
```
#include "BluetoothA2DPSink.h"

BluetoothA2DPSink a2dp_sink;

void setup(){
  a2dp_sink.start("MyMusic");  
}

void loop(){
   a2dp_sink.delay_ms( 500 );
}


extern "C" void app_main(void){
  setup();
  while(true){
    loop();
  }
}

```

- Correct the CMakeLists.txt in main to consist of the following line - we need to change the .c to .cpp!
```
idf_component_register(SRCS "esp32-a2dp.cpp" INCLUDE_DIRS ".")

```

- Check your project: It should have the following structure now

```
- esp32-a2dp
  - CMakeLists.txt
  - sdkconfig.defaults (and or sdkconfig)
  - main
    - CMakeLists.txt
    - esp32-a2dp.cpp
  - components
    - ESP32-A2DP

```


- Compile the project from the project root directory with
```
idf.py build
```

- Deploy the project to your device by calling ```idf.py -p PORT [-b BAUD] flash```

Example:
```
idf.py -p /dev/ttyUSB0 flash

```

- Monitor the project to your device by calling ```idf.py -p PORT [-b BAUD] monitor```

Example:
```
idf.py -p /dev/ttyUSB0 monitor

```

This [example can also be found on Github](https://github.com/pschatzmann/idf-example-a2dp.git)