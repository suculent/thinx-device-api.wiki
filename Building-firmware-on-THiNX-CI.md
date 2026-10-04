# Dockerized Builders

In THiNX CI, Dockerized builders provide build support for various languages and platforms, and allow for extending THiNX server with support for any other platform.

### How it works

* Pre-builder performs a git repository pre-fetch, infers platform and performs basic code style check (lint)
* Builder enters the git repository (and respective platform project folder if needed)
* Builder starts Docker builder for given platform and fetches artefacts from `./build` directory in the git repository.
* Builder calls to Notifier in order to let users and devices know of new firmware update available.

Each platform can be configured by its set of parameters in `thinx.yml` file:

> Values in `thinx.yml` are read literally; they are never evaluated as shell code.

## Arduino

Place the `thinx.yml` next to your .ino file. Example contents:

```
arduino:
  platform: esp8266
  arch: esp8266
  board: d1_mini
  flash_ld: eagle.flash.4m1m.ld
  f_cpu: 80000000L
  flash_size: 4M
  libs:
    - THiNX
    - PubSubClient
    - WiFiManager
    - ArduinoJSON
```

This example configuration will build using Arduino IDE (1.8.x) from the command line, extended with support for ESP8266.

The `platform` attribute is a directory name inside the `Arduino/hardware` folder.

The `arch` attribute is a directory name inside the platform folder.

The `board` attribute is a board name from respective `boards.txt` file for given `platform:arch` combination.

The `flash_ld` attribute attaches `board.flash_ld` parameter to the end `boards.txt` in order to fix internal Arduino UI dependency. Allows for adjusting required SPIFFS size/memory partitioning using standard LD files.

The `libs` attribute is a list of dependencies - libraries, that should be fetched by _Arduino Library Manager_ prior to build. Every listed library is installed (by name, optionally as `name:version`). Without `libs`, THiNX is installed as the default library.

The `f_cpu` attribute is in Hz. ESP32 uses different values than ESP8266 (e.g. `platform: espressif`, `arch: esp32`, `flash_size: 4MB`); see the [arduino-docker-build](https://github.com/suculent/arduino-docker-build) README.

The optional `environment: target:` attribute names the header (a path relative to the repository, e.g. `src/environment.h`) that receives the device's environment variables; without it, the first `environment.h` in the repository is used.


## Microphython

Place the `thinx.yml` into your project root. Example contents:

```
micropython:
  platform: esp8266
  modules:
    - _boot.py
    - apa102.py
    - boot.py
    - dht.py
    - ds18x20.py
    - flashbdev.py
    - inisetup.py
    - neopixel.py
    - ntptime.py
    - onewire.py
    - port_diag.py
    - upip.py
    - upip_utarfile.py
    - webrepl.py
    - webrepl_setup.py
    - websocket_helper.py
```

The `micropython` currently following attributes:

The `platform` is a name of the variant folder inside [Micropython Firmware](https://github.com/micropython/micropython). Only `esp8266` (the default) is built; any other value fails the build.

The `modules` is an optional array list of modules in `micropython/[:platform:]/modules` folder to be kept. Anything unlisted except for `_boot.py`, `flashbdev.py` and `inisetup.py` will be deleted. Without `modules`, all of them are kept.


## NodeMCU

Place the `thinx.yml` into your project root. Example contents:

```
nodemcu:
  modules:
    c:
      - coap
      - crypto
      - driver
      - esp-gdbstub
      - fatfs
      - http
      - include
      - libc
      - lua
      - lwip
      - mapfile
      - misc
      - modules
      - mqtt
      - net
      - platform
      - pm
      - sjson
      - spiffs
      - swTimer
      - task
      - websocket
    lua:
      - thinx
```

The `modules` attribute has two sections: `c` and `lua` which by default lists all firmware modules available in the [NodeMCU Firmware](https://github.com/nodemcu/nodemcu-firmware).
Builder takes this list and deletes everything that is not included in the list before building the firmware.

## PlatformIO

The `thinx.yml` file is optional. Example contents:

```
platformio:
  environment: esp8266-release

environment:
  target: src/environment.h
```

The `environment` attribute under `platformio` selects the `[env:...]` section of `platformio.ini` to build. It is required when `platformio.ini` declares more than one environment; otherwise the build is refused.

The optional `environment: target:` attribute names the header (a path relative to the repository) that receives the device's environment variables; without it, the first `environment.h` in the repository is used.


## MongooseOS

The `thinx.yml` file is not supported, because it's not required so far.
