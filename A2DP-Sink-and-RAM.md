Different Arduino/IDF versions are using up a different amount of RAM. The more recent the version the more RAM is needed.
With the latest change Espressif is also recommending to use a __separate ringbuffer and task__ to manage the output, so we follow that logic as well. You can try to fine tune the memory requirements by calling the following methods before the start():

- set_event_stack_size() - default value is 3K
- set_i2s_stack_size()  -default value is 2K
- set_i2s_ringbuffer_size() -default value is 4K

You can also use the legacy logic which is writing directly to I2S w/o using an additional buffer by using the [BluetoothA2DPSinkMinRAM](https://pschatzmann.github.io/ESP32-A2DP/html/class_bluetooth_a2_d_p_sink_min_r_a_m.html) class instead of the BluetoothA2DPSink. This way you should have 6K RAM more available. However this can potentially lead to some lost audio depending of the combination of number of volume changes, the selected log level and the source Operating System (e.g. IOS seems to be potentially a source of trouble here).
