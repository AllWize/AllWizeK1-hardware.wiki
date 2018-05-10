# Allwize Shield

The Allwize Shield is an Arduino-compatible shield based on the RadioCrafts RC17001HP module. It also has a 40-pin connector compatible with Raspberry Pi latest modules.

* [Components](#components)
* [Usage](#usage)
* [Supported boards](#supported-boards)

## Components

![RC1701HP radio module](images/component_radio.jpg)
![Serial selector](images/component_serial_selector.jpg)
![Arduino header](images/component_arduino_header.jpg)
![Raspberry Pi header](images/component_rpi_header.jpg)
![Grove connectors](images/component_grove.jpg)
![Power selector](images/component_power_selector.jpg)
![Prototyping area](images/component_prototyping.jpg)
![SMA antenna connector](images/component_sma.jpg)
![MCP9701 temperature sensor](images/component_tmp.jpg)

## Usage

![Hardware serial](images/serial_hard.jpg)
![Software serial](images/serial_soft.jpg)

## Supported boards

| Board | PLatform | Debug | Radio | Notes |
| --- | --- | --- | --- | --- |
|Arduino Uno|AVR|Serial|SoftwareSerial|R7 & R8 needed for I2C|
|Arduino Leonardo|AVR|Serial|HardwareSerial (Serial1)||
|Arduino Zero|SAMD|SerialUSB|HardwareSerial (Serial1)||
|Arduino MKRZero|SAMD|SerialUSB|HardwareSerial (Serial1)||
|Arduino M0|SAMD|SerialUSB|HardwareSerial (Serial1)||
|Arduino M0 Pro|SAMD|SerialUSB|HardwareSerial (Serial1)|See note below|
|Wemos D1|ESP8266|Serial|SoftwareSerial||

**Arduino M0 Pro**: Use the Native USB port to flash this board. If a "port is busy" message shows up in a Linux host try uninstalling the Modem Manager daemon (`apt purge modemamanger`)