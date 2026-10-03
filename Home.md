Welcome to the ESP32-A2DP wiki. The [README](https://github.com/pschatzmann/ESP32-A2DP) gets you started; the pages here cover the individual topics in more detail. Questions that come up often are answered in the [FAQ](https://github.com/pschatzmann/ESP32-A2DP/wiki/FAQ).

### Getting Started
- [Supported Hardware](https://github.com/pschatzmann/ESP32-A2DP/wiki/Supported-Hardware): which ESP32 variants support A2DP
- [Working with PlatformIO](https://github.com/pschatzmann/ESP32-A2DP/wiki/PlatformIO)
- [ESP-IDF as a Component](https://github.com/pschatzmann/ESP32-A2DP/wiki/Espressif-IDF-as-a-Component)
- [Program Memory & Partitions](https://github.com/pschatzmann/ESP32-A2DP/wiki/Program-Memory): what to do if the sketch is too big

### A2DP Sink (Receiver)
Use the ESP32 as a Bluetooth speaker that receives audio, e.g. from your phone.
- [Overview & Examples](https://github.com/pschatzmann/ESP32-A2DP/wiki/A2DP-Sink): output, pins, data callbacks
- [Audio Output & DACs](https://github.com/pschatzmann/ESP32-A2DP/wiki/Audio-Output): I2S, the internal DAC and wiring of popular DAC boards
- [Sample Rate](https://github.com/pschatzmann/ESP32-A2DP/wiki/Sample-Rate)
- [Volume Control](https://github.com/pschatzmann/ESP32-A2DP/wiki/Volume-Control)
- [AVRC: Controlling your Phone](https://github.com/pschatzmann/ESP32-A2DP/wiki/Controlling-your-Phone-with-AVRC-Commands): play, pause, next, volume...
- [Metadata & Notifications](https://github.com/pschatzmann/ESP32-A2DP/wiki/Metadata-and-Notifications): title, artist, playback status
- [Performance Optimizations](https://github.com/pschatzmann/ESP32-A2DP/wiki/A2DP-Sink-Optimizations): tasks, buffers and RAM

### A2DP Source (Sender)
Use the ESP32 to send audio to a Bluetooth speaker or headphones.
- [Overview & Examples](https://github.com/pschatzmann/ESP32-A2DP/wiki/A2DP-Source)
- [Providing Audio Data](https://github.com/pschatzmann/ESP32-A2DP/wiki/Providing-Audio-Data): callbacks, frames and Streams
- [Device Discovery & Selection](https://github.com/pschatzmann/ESP32-A2DP/wiki/Device-Discovery): which device to connect to

### Common Topics
- [Auto Reconnect](https://github.com/pschatzmann/ESP32-A2DP/wiki/Auto-Reconnect)
- [Custom Codecs: AAC and Custom Decoders/Encoders](https://github.com/pschatzmann/ESP32-A2DP/wiki/Custom-Codecs)
- [Access Protection / Authentication](https://github.com/pschatzmann/ESP32-A2DP/wiki/Access-Protection---Authentication)
- [WiFi and Bluetooth Coexistence](https://github.com/pschatzmann/ESP32-A2DP/wiki/WIFI-and-A2DP-Coexistence)

### Background
- [Design Overview](https://github.com/pschatzmann/ESP32-A2DP/wiki/Design-Overview): read this before you extend the library
- [Legacy I2S API](https://github.com/pschatzmann/ESP32-A2DP/wiki/Legacy-I2S-API): for Arduino ESP32 core 2.0.x

### Help
- [Frequently Asked Questions](https://github.com/pschatzmann/ESP32-A2DP/wiki/FAQ)
- [Reporting Bugs](https://github.com/pschatzmann/ESP32-A2DP/wiki/Reporting-Bugs)
- [Change History](https://github.com/pschatzmann/ESP32-A2DP/wiki/Change-History) and [Releases](https://github.com/pschatzmann/ESP32-A2DP/releases)
