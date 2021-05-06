**Controller: Teensy 4.1**

![Teensy Pins](https://www.pjrc.com/teensy/card11a_rev3_web.png) 

**Display: ILI9341**
https://www.pjrc.com/store/display_ili9341_touch.html
| PIN        | STANDARD           | BENUTZT  | NOTIZ|
| ------------- |:-------------:| -----:| -----:|
| VCC      | VIN | VIN | 3.6 - 5.5 V|
| GND     | GND      |   N/A|  |
| GND     | CS      |   N/A|  |
| RESET | +3.3V     |    N/A |  Alternative Pins: 9, 15, 20, 21|
| D/C | 9      |    N/A |  |
| SDI (MOSI) | 11      |    N/A |  Alternative Pins: 10, 15, 20, 21|
| SCK  | 13 (SCK)      |    N/A |  |
| LED  | VIN      |    VIN |  Widerstand: 100 Ω|
| T_CLK | 13 (SCK)      |    N/A |  |
| T_CS | 8      |    N/A |  |
| T_DIN | 11 (DOUT)      |    N/A|  |
| T_DO | 12 (DIN)      |    N/A|  |
| T_IRQ | 2      |    N/A|  |

**Audio Shield**
https://www.pjrc.com/store/teensy3_audio.html
| Pin | # | Funktion |
|-----|---|----------|
| MCLK | 23 | Audio Master Clock, 11.29 MHz |
| BCLK | 21 | Audio Bit Clock, 1.41 or 2.82 MHz |
| LRCLK | 20 | Audio Left/Right Clock, 44.1 kHz |
| DIN | 7 | Audio Data from Teensy to Audio Shield |
| DOUT | 8 | Audio Data from Audio Shield to Teensy |
| SCL | 19 | Control Clock (I2C) |
| SDA | 18 | Control Data (I2C) |