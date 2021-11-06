The [BluetoothA2DPSink class](https://pschatzmann.github.io/ESP32-A2DP/html/class_bluetooth_a2_d_p_sink.html#set_volume) and the [BluetoothA2DPSource](https://pschatzmann.github.io/ESP32-A2DP/html/class_bluetooth_a2_d_p_source.html) provide the possibility to set the volume by calling the set_volume method. This is also used for adjusting the volume [via AVRC](https://github.com/pschatzmann/ESP32-A2DP/wiki/Controlling-your-Phone-with-AVRC-Commands).

We provide different implementations of the [VolumeControl](https://pschatzmann.github.io/ESP32-A2DP/html/class_volume_control.html) which have different properties:

![curve](https://pschatzmann.github.io/ESP32-A2DP/img/volume.png)

You can select an alternative implementation the following way:
```
#include "BluetoothA2DPSin.h"

BluetoothA2DPSink32 a2dp_sink;
SimpleExponentialVolumeControl vc;

void setup() {
  a2dp_sink.set_volume_control(&vc);  
  a2dp_sink.start("BTExpVolume");  
}

void loop() {
}

```

If you already have an Audio Pot, I suggest to use the [LinearVolumeControl](https://pschatzmann.github.io/ESP32-A2DP/html/class_linear_volume_control.html).

__Not happy__ with the provided volume profiles ? Do you want to build a __left and right balance control__? You can easily provide your own implementation by just subclassing the VolumeControl class!
