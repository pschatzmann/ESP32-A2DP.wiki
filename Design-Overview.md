This page is for you if you want to understand how the library works, or if you want to adapt or extend it.

## Design Principles

- The core is only dependent on the __ESP-IDF__ framework (which is also provided by the Arduino ESP32 core). There are no other __mandatory__ dependencies, and this includes the Arduino API! The [AudioTools](https://github.com/pschatzmann/arduino-audio-tools) library is optional: it is recommended for the audio output and it is needed for the [custom codecs](https://github.com/pschatzmann/ESP32-A2DP/wiki/Custom-Codecs).
- All __state__ is managed with __class variables__, and there should not be any need for global variables.
- The method names use the [snake_case convention](https://en.wikipedia.org/wiki/Snake_case).
- All methods are __virtual__: if you have project specific requirements that can't be resolved with callbacks, you can __create your own subclass and override the method__ that you want to change or extend. There is usually no need to change the library code.

## Supported Frameworks

Because the core only depends on ESP-IDF, the library can be used with:

- Arduino
- [PlatformIO](https://github.com/pschatzmann/ESP32-A2DP/wiki/PlatformIO)
- [Espressif IDF](https://github.com/pschatzmann/ESP32-A2DP/wiki/Espressif-IDF-as-a-Component)

This restriction however limits the provided examples: most of them use the AudioTools library for the audio output.

## Classes

| Class | Purpose |
|---|---|
| [BluetoothA2DPCommon](https://pschatzmann.github.io/ESP32-A2DP/html/class_bluetooth_a2_d_p_common.html) | Common base class: Bluetooth initialization, connection handling, auto reconnect, volume and the application task |
| [BluetoothA2DPSink](https://pschatzmann.github.io/ESP32-A2DP/html/class_bluetooth_a2_d_p_sink.html) | Receives audio (e.g. from a phone) and writes the PCM data to an output; AVRC metadata and commands |
| [BluetoothA2DPSinkQueued](https://pschatzmann.github.io/ESP32-A2DP/html/class_bluetooth_a2_d_p_sink_queued.html) | Sink which decouples the output with a ringbuffer and a separate output task |
| [BluetoothA2DPSource](https://pschatzmann.github.io/ESP32-A2DP/html/class_bluetooth_a2_d_p_source.html) | Sends audio to a speaker or headphones; device discovery and selection |
| [BluetoothA2DPOutput](https://pschatzmann.github.io/ESP32-A2DP/html/class_bluetooth_a2_d_p_output.html) | Output abstraction of the sink, with implementations for AudioTools, Arduino Print and the legacy I2S API |
| [A2DPVolumeControl](https://pschatzmann.github.io/ESP32-A2DP/html/class_a2_d_p_volume_control.html) | Volume curves, which can be replaced with your own implementation |
| [Codecs](https://pschatzmann.github.io/ESP32-A2DP/html/group__codecs.html) | Optional decoders (sink) and encoders (source) for AAC or your own SBC implementation |

## Callbacks and Tasks

The ESP-IDF Bluetooth stack reports its events with C callbacks. These are forwarded to the C++ objects with small `ccall_...` functions that use a static pointer to the active object. Therefore you can have only __one sink and one source object__ at a time.

The callbacks are called in the task of the Bluetooth stack, which must not be blocked. Most events are therefore copied into a queue and processed in a separate __application task__ (BtAppT): this is where the state machines, the user callbacks and the AVRC handling are executed. You can adjust this task with `set_event_queue_size()`, `set_event_stack_size()` and `set_task_priority()`.

Depending on the configuration, the following additional tasks are used:

- __BluetoothA2DPSinkQueued__: an output task (BtI2STask) that writes the audio from the ringbuffer to the output.
- __Sink with custom decoders__: a decode task that decodes the received encoded audio.
- __Source with custom encoders__: an encode task that reads the PCM data from your data callback, encodes it and sends it in real time.

## Audio Data Flow

__A2DP Sink__

- By default, ESP-IDF decodes the SBC data and provides the PCM data in a callback. The sink applies the volume, calls your stream reader callbacks and writes the data to the output.
- With [custom decoders](https://github.com/pschatzmann/ESP32-A2DP/wiki/Custom-Codecs), ESP-IDF provides the encoded data. The decode task decodes it and passes the PCM data on through the same path, so the output, the volume and the callbacks work as before.

The output is done with the help of the [output classes](https://pschatzmann.github.io/ESP32-A2DP/html/class_bluetooth_a2_d_p_output.html). Initially this project contained its own I2S logic: this has been deprecated in favor of the __AudioTools__ (see [Audio Output](https://github.com/pschatzmann/ESP32-A2DP/wiki/Audio-Output)). Alternatively you can use any Arduino Print, or [the data callback](https://github.com/pschatzmann/ESP32-A2DP/wiki/A2DP-Sink#accessing-the-sink-data-stream-with-callbacks) for a version independent, portable way to access the audio.

__A2DP Source__

- By default, ESP-IDF requests the PCM data with a callback and encodes it with its internal SBC encoder. The source gets the data from your data callback or Stream and applies the volume.
- With [custom encoders](https://github.com/pschatzmann/ESP32-A2DP/wiki/Custom-Codecs), the encode task requests the PCM data from the same data callbacks, encodes it and sends it to ESP-IDF.

## Configuration

The compile time settings are defined in [config.h](https://github.com/pschatzmann/ESP32-A2DP/blob/main/src/config.h). They all have a default and can be overridden with a compiler define:

| Define | Description |
|---|---|
| A2DP_I2S_AUDIOTOOLS | Output with the AudioTools: active when the AudioTools library is available |
| A2DP_LEGACY_I2S_SUPPORT | Legacy I2S API: only active for ESP-IDF < 5.0 |
| A2DP_SPP_SUPPORT | Serial Port Profile support |
| A2DP_MANAGED_DECODER_SUPPORTED | Custom decoders: ESP-IDF >= 5.5 with the AudioTools |
| A2DP_MANAGED_ENCODER_SUPPORTED | Custom encoders: ESP-IDF >= 5.5 with the AudioTools |

config.h also contains the settings of the decode and encode tasks (e.g. stack size and priority).

## Contributing

If you extend the functionality, please let me know and share your work with the community by __submitting a pull request__.
