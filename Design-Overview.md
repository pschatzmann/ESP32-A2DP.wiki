

- The current code is purely dependent on the __ESP-IDF__ framework (which is also provided by the Arduino ESP32 core). 
There are no other dependencies and this includes the Arduino API!
- All __state__ is managed with __class variables__ and there should not be any need for any global variables.
- The method names are using the [snake_case convention](https://en.wikipedia.org/wiki/Snake_case).
- The A2DP Sink and the A2DP Source are provided as __C++ classes__ and all methods have been defined as virtual. So if you have some project specific requirements that can not be resolved by using callbacks you can easily __create your own Subclass and overwrite the method__ that you want to change or extend and there is no need to change basic code. Perfect candidates for this are
  - get_volume_factor
  - adjust_audio_data_for_volume
  - audio_data_callback
- If you extend the functionality please share your work with the community by __submitting a pull request__.
