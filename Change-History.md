Main

add volume control - thanks to tv4you2016
add set volume control (set_volume(uint8_t volume);)- thanks to tv4you2016
add get volume control (get_volume()) - thanks to tv4you2016
Additional functionality for latest IDF release (Not available for Arduino)
add callback bt_volumechange - thanks to tv4you2016
fix I2S_COMM_FORMAT_I2S_MSB - thanks to tv4you2016
setPinCode (int passkey) - thanks to tv4you2016
Avoiding noise in case of data unavailability - thanks to alexus2033
V1.3.0

provide get_connection_status() method
provide end() method to shut down bluetooth
add compile time switch for new ESP IDF
add additional flag in set_stream_reader to deactivate i2s
Remove includes of Arduino.h to highlight independence of Arduino API
New examples with LED and auto shut down on idle
Clean up compile warnings so that build with warnings ALL will succeed
Example with set_pin_config
Correction - Bluetooth devices with address starting 00 did not auto reconnect
provide set_discoverability() to change BT discovery mode (only for current ESP IDF) thanks to rbuehlma
Implement mono downmix thanks to rbuehlma
expand to 24 or 32 bits using i2s_config.bits_per_sample thanks to riraosan
Tracknumber and TrackCount added to Metadata thanks to alexus2033
Correction which allows restart after calling end() thanks to alexus2033
Add method to disconnect current connection thanks to ashthespy
V1.2.0

Metadata support with the help of a callback function - Thanks to JohnyMielony
AVRC command support thanks to PeterPark
Improved init_bluetooth checks, in case bluedroid was already initialized elsewhere - Thanks to Antonis Katzourakis
No auto reconnect after clean disconnect - Thanks to Bajczi Levente
The data is rescaled to when written to the internal DAC - Thanks to Martin Hron
Corrected wrong case of include to Arduino.h - Thanks to RyanDavis
Added callback to received packets - Thanks to Mishaux
Automatically reconnect to last source - Thanks to JohnyMielony
Support for data callback - Thanks to Mike Mishaux
Improved init_bluetooth checks, in case bluedroid was already initialized elsewhere Antonis Katzourakis
No auto reconnect after clean disconnect thanks to Bajczi Levente
Made all methods virtual to enable flexible subclassing
Error Corrections in BluetoothA2DPSource
Support for writeData in BluetoothA2DPSource
Support for multiple alternative BT names in BluetoothA2DPSource
Redesign to protect internal callbacks in BluetoothA2DPSink
Generate Documentation with the help of doxygen
V1.1.0

New functionality: BluetoothA2DPSource
Renamed project from 'esp32_bt_music_receiver' to 'ESP32-A2DP'
Corrected Spelling Mistake from Blootooth to Bluetooth in Class names: The correct class name is BluetoothA2DPSink!
The include h files are now called like the class names (e.g. BluetoothA2DPSink.h and BluetoothA2DPSource.h)
V1.0.0

Initial Release
