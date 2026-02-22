## 01: Basics

This page contains the links and examples shown in my Shelly Pill videos. The introduction video explains the common topics that apply to the subsequent videos to get you started and get the Pill set-up for the serial communication.

[![Video](https://img.youtube.com/vi/khk10QXBE9E/0.jpg)](https://www.youtube.com/watch?v=khk10QXBE9E)

Link and useful resources in general:
- [Pill + SDS011](https://community.shelly.cloud/topic/12959-how-to-air-quality-monitor-with-the-pill-uart-sds011): connecting the Pill to an environment sensor.
- [XLoader](https://github.com/chayanforyou/xLoader): flash HEX firmware files to Arduino boards.

Example demo code:
- Basic UART receiver script: [uart_basic_receive.js](https://github.com/nygma2004/km/blob/main/shelly_pill_examples/uart_basic_receive.js)
- Basic Arduino Nano sketch: [nano_counter.ino](https://github.com/nygma2004/km/blob/main/shelly_pill_examples/nano_counter.ino)
- Basic Arduino Nano HEX firmware file: [nano_counter.ino.hex](https://github.com/nygma2004/km/blob/main/shelly_pill_examples/nano_counter.ino.hex)

Wiring:

![Nano wiring diagram](https://github.com/nygma2004/km/blob/main/shelly_pill_examples/pill_uart_nano.png)

## 02: I2C Sensors

This project connects two I2C sensors the Nano, and sends the readings over to the Pill to update the virtual sensors

[![Video](https://img.youtube.com/vi/Zv6vKcdnIRg/0.jpg)](https://www.youtube.com/watch?v=Zv6vKcdnIRg)

Example files:
- Shelly script: [uart_i2c_receive.js](https://github.com/nygma2004/km/blob/main/shelly_pill_examples/uart_i2c_receive.js)
- Arduino Nano sketch: [nano_SHT21_BH1750.ino](https://github.com/nygma2004/km/blob/main/shelly_pill_examples/nano_SHT21_BH1750.ino)
- Arduino Nano HEX firmware file: [nano_SHT21_BH1750.ino.hex](https://github.com/nygma2004/km/blob/main/shelly_pill_examples/nano_SHT21_BH1750.ino.hex)

Wiring:

![Wiring diagram](https://github.com/nygma2004/km/blob/main/shelly_pill_examples/pill_uart_nano_i2c.png)

## 03: FM Radio

This project uses a TEA5767 digital FM radio module that can be controlled from Shelly: turning the radio on/off and tuning into preset stations.

[![Video](https://img.youtube.com/vi/f7HhbaJ7V3I/0.jpg)](https://www.youtube.com/watch?v=f7HhbaJ7V3I)

Example files:
- Shelly script: [uart_radio.js](https://github.com/nygma2004/km/blob/main/shelly_pill_examples/uart_radio.js)
- Arduino Nano sketch: [nano_fm.ino](https://github.com/nygma2004/km/blob/main/shelly_pill_examples/nano_fm.ino)
- Arduino Nano HEX firmware file: [nano_fm.ino.hex](https://github.com/nygma2004/km/blob/main/shelly_pill_examples/nano_fm.ino.hex)

Wiring:

![Wiring diagram](https://github.com/nygma2004/km/blob/main/shelly_pill_examples/pill_uart_nano_fm.png)

