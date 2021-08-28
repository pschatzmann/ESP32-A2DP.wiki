## Support for AVRC Commands starting from Release 1.0.6
I have added the following AVRC commmands, that you can use to 'control' your A2DP Source:

- play();
- pause();
- stop();
- next();
- previous();

## Support for AVRC Commands starting from Release 2.0.0

The Arduino ESP32 Release 2.0.0 is providing the ESP IDF 4.4 and therfore we have now access to the latest AVRC functionality. This has not been officially released yet and is only available as release candatate if you add the development url https://raw.githubusercontent.com/espressif/arduino-esp32/gh-pages/package_esp32_dev_index.json to your Board Manager URLs.

- set_volume()
- get_volume()

You can change the volume both from the ESP32 and from the Mobile Phone and the changes are dynamically update on both devices. Please note that this is only working if the phone supports volume change notification. Mostly older Android Devices do not support this.

If the phone does not support any volume change notification, the volume managed by the phone and the volume managed by the ESP32 are independent of each other!