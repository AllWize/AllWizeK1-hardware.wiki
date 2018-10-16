The Allwize K1 Shield is an Arduino-compatible shield based on the RadioCrafts RC17001HP module. It also has a 40-pin connector compatible with Raspberry Pi latest modules.

* [Components](#components)
* [Connections](#connections)
* [Serial port selection](#serial-port-selection)
* [Supported boards](#supported-boards)

## Components

The radio module in the Allwize K1 Shield is a RadioCrafts RC1701HP-XXX. The module version available at the usual suppliers comes flashed with a Wireless-MBUS4 compatible firmware. Whilst the one in the Allwize K1 Shield v0.1 sports a revisited version that aims to fully support the Wize protocol.

The module is powered with 3V3 and has a UART port, a couple of GPIOs to drive status LEDs, a RESET and a CONFIG pins.

![RC1701HP radio module](images/pa/component_radio.jpg)

The Allwize K1 Shield v0.1 is meant to be compatible with a range of boards with the Arduino UNO form factor. But each host board has its own capabilities. In particular, the option to have more than one hardware serial port is key to be able to both communicate to the radio module and have serial output available (for debugging, data transfer,...).

This is why we have added a serial selector header to the board so the user can select what GPIOs will be connected to the radio RX/TX lines. The user can select them to be pins 0 & 1 (usually first hardware serial port on most boards) or 8 & 9 and use a user-defined USRAT (SAMD boards) or SoftwareSerial library (for Arduino UNO). Check the [serial port selection](#serial-port-selection) section below for more info.

![Serial selector](images/pa/component_serial_selector.jpg)

Of course, the board has an Arduino header. We have added a second row of holes to be able to do your own mods to the shield and use the prototyping zone to add custom components. See the table at the [connections](#connections) section for a full list of used pins.

![Arduino header](images/pa/component_arduino_header.jpg)
![Prototyping area](images/pa/component_prototyping.jpg)

The board also has a 40-pin header compatible with the latest Raspberry Pi boards. See the table at the [connections](#connections) section for a full list of used pins.

![Raspberry Pi header](images/pa/component_rpi_header.jpg)

We have added 3 Grove (TM) connectors to the board to use them with the plethora of Grove sensors and actuators available. These connectors are specialized (from left to right in the image below): I2C, Analog & Digital. See the table at the [connections](#connections) section for a full list of used pins.

To be able to use the I2C grove connector with an Arduino UNO board you have to add two 0Ohm resistors (or a solder jumper) to pads R7 and R8.

![Grove connectors](images/pa/component_grove.jpg)
![UNO I2C compatibility](images/pa/component_uno_i2c.jpg)

The Allwize K1 Shield v0.1 also has an onboard MCP9701 temperature sensor, so you can start reporting environment data right from the start.

![MCP9701 temperature sensor](images/pa/component_tmp.jpg)

The grove connectors can be powered either with 5V or 3V3. The J6 header allows you to select what voltage to use. Based on the image below, placing a jumper between the middle pin and the top pin will power the grove lines with 3V3. Placing it between the middle pin and the bottom pin selects the 5V option. **Please note** your host board digital and analog inputs must be 5V tolerant if you power your sensors with 5V.

![Power selector](images/pa/component_power_selector.jpg)

The antenna connector in the Allwize K1 Shield v0.1 is an SMA connector. There are few 90 degrees 169MHz antennas available in the market (we have just spotted 1 model) so it is meant to place a straight antenna on top of the shield. This means the shield must be a "top shield".

![SMA antenna connector](images/pa/component_sma.jpg)

## Connections

|Component|Arduino pins|Raspberry PI connector|Notes|
|---|---|---|---|
|Radio module RX|0 (RX) / 8|10 (GPIO15)||
|Radio module TX|1 (TX) / 9|8 (GPIO14)||
|Radio module RESET|7|7 (GPIO04)||
|Radio module DC|||Specific header J13|
|Radio module DD|||Specific header J13|
|Radio module RF|||50Z to SMA|
|Temperature sensor|A2||MCP9701|
|Grove I2C|SDA / SCL or A4 / A5 (with 0 Ohm pads)|3 (GPIO2) / 5 (GPIO3)|On board pull-ups R5 & R6|
|Grove Digital|5 / 6|11 (GPIO17) / 12 (GPIO18)||
|Grove Analog|A0 / A1|||

## Serial port selection

![Hardware serial](images/pa/serial_hard.jpg)
![Software serial](images/pa/serial_soft.jpg)

## Supported boards

| Board | Platform | Debug | Radio | Notes |
| --- | --- | --- | --- | --- |
|Arduino Uno|AVR|Serial|SoftwareSerial|R7 & R8 needed for I2C|
|Arduino Leonardo|AVR|Serial|HardwareSerial (Serial1)||
|Arduino Zero|SAMD|SerialUSB|HardwareSerial (Serial1)||
|Arduino MKRZero|SAMD|SerialUSB|HardwareSerial (Serial1)||
|Arduino M0|SAMD|SerialUSB|HardwareSerial (Serial1)||
|Arduino M0 Pro|SAMD|SerialUSB|HardwareSerial (Serial1)|See note below|
|Wemos D1|ESP8266|Serial|SoftwareSerial||

**Arduino M0 Pro**: Use the Native USB port to flash this board. If a "port is busy" message shows up in a Linux host try uninstalling the Modem Manager daemon (`apt purge modemamanger`)
