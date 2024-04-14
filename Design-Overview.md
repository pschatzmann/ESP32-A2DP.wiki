

- The current code is purely dependent on the __ESP-IDF__ framework (which is also provided by the Arduino ESP32 core). 
There are no other __mandatory__ dependencies and this includes the Arduino API!
- All __state__ is managed with __class variables__ and there should not be any need for any global variables.
- The method names are using the [snake_case convention](https://en.wikipedia.org/wiki/Snake_case).
- The [A2DP Sink](https://pschatzmann.github.io/ESP32-A2DP/html/class_bluetooth_a2_d_p_sink.html) and the [A2DP Source](https://pschatzmann.github.io/ESP32-A2DP/html/class_bluetooth_a2_d_p_source.html) are provided as __C++ classes__ and all methods have been defined as virtual. So if you have some project specific requirements that can not be resolved by using callbacks, you can easily __create your own Subclass and overwrite the method__ that you want to change or extend and there is usually no need to change basic code. 
- The output of audio is done with the help of [output classes](https://pschatzmann.github.io/ESP32-A2DP/html/class_bluetooth_a2_d_p_output.html) that can be defined in the sink. Initially this project contained the i2s logic to output the audio. This functionality has been depreciated in favor for the output functionality using the __Arduino AudioTools__: In order to send the output to I2S or other audio sinks, I recommend to use the [AudioTools library](https://github.com/pschatzmann/arduino-audio-tools). The other version independent, portable way to output audio is by using [the callback method](https://github.com/pschatzmann/ESP32-A2DP?tab=readme-ov-file#accessing-the-sink-data-stream-with-callbacks).

- If you extend the functionality please let me know and share your work with the community by __submitting a pull request__.
