A2DP uses quite a lot of program memory, and the more recent the Arduino/IDF version, the more is needed.

Therefore it is critical that you select a __partition scheme__ that provides enough of it: if you select one with only 1.2 MB for the APP, the sketch will not fit and you get an error message!

- In __Arduino__ this setting can be found in the __Tools Menu__ (Partition Scheme): I suggest that you select e.g. __Huge APP__.
- In __PlatformIO__ you can define it in platformio.ini, e.g. `board_build.partitions = huge_app.csv`.
- In __ESP-IDF__ you select it with `idf.py menuconfig` (Partition Table).

If you need to reduce the RAM usage, have a look at the [Performance Optimizations](https://github.com/pschatzmann/ESP32-A2DP/wiki/A2DP-Sink-Optimizations).
