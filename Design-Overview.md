

- The current code is purely dependent on the __ESP-IDF__ framework (which is also provided by the Arduino ESP32 core). 
There are no other dependencies and this includes the Arduino API!
- All __state__ is managed with __class variables__ and there should not be any need for any global variables.
- The method names are using the [snake_case convention](https://en.wikipedia.org/wiki/Snake_case).
- The A2DP Sink and the A2DP Source are provided as __C++ classes__ and all methods have been defined as virtual. So if you have some project specific requirements that can not be resolved by using callbacks, you can easily __create your own Subclass and overwrite the method__ that you want to change or extend and there is usually no need to change basic code. A Perfect candidate for this is the audio_data_callback. For an example see [bt_music_receiver_32bit_ext](https://github.com/pschatzmann/ESP32-A2DP/tree/main/examples/bt_music_receiver_32bit_ext).
- I was getting some different requests to manage the volume. Therefore I decided to move this functionality into it's separate class, so that we can support different alternative implementations. 
- If you extend the functionality please let me know and share your work with the community by __submitting a pull request__.
