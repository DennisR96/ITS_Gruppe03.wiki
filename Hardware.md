**Controller: Teensy 4.1**

![Teensy Pins](https://www.pjrc.com/teensy/card11a_rev3_web.png) 

**Display: ILI9341**
https://www.pjrc.com/store/display_ili9341_touch.html
| PIN        | #           |  Note|
| ------------- |:-------------:| -----:|
| VCC      | VIN |  Power: 3.6 - 5.5 V|
| GND     | GND      |    |
| CS     | 10      |    |
| RESET | +3.3V     |      Alternative: 9, 15, 20, 21|
| D/C | 9      |     |
| SDI (MOSI) | 11      |      Alternative: 10, 15, 20, 21|
|SDO (MISO) | 12 (DIN) | 12 |
| SCK  | 13 (SCK)      |      |
| LED  | VIN      |     Resistor: 100 Ω|
| T_CLK | 13 (SCK)      |     |
| T_CS | 8      |     |
| T_DIN | 11 (DOUT)      |     |
| T_DO | 12 (DIN)      |      |
| T_IRQ | 2      |     |

**Audio Shield**
https://www.pjrc.com/store/teensy3_audio.html
| Pin | # | Function |
|-----|---|----------|
| MCLK | 23 | Audio Master Clock, 11.29 MHz |
| BCLK | 21 | Audio Bit Clock, 1.41 or 2.82 MHz |
| LRCLK | 20 | Audio Left/Right Clock, 44.1 kHz |
| DIN | 7 | Audio Data from Teensy to Audio Shield |
| DOUT | 8 | Audio Data from Audio Shield to Teensy |
| SCL | 19 | Control Clock (I2C) |
| SDA | 18 | Control Data (I2C) |