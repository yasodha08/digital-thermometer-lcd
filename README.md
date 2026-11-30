# Digital Thermometer with LCD

A simple embedded systems project that measures temperature using a TMP36 sensor and displays it on a 16x2 LCD in Celsius and Fahrenheit.

## Components
- Arduino Uno
- TMP36 temperature sensor
- 16x2 LCD display
- 220 ohm resistor (LCD backlight)
- Jumper wires

## How It Works
1. The TMP36 gives an analog voltage proportional to temperature.
2. The Arduino reads it on pin A0.
3. The code converts the voltage to degrees Celsius and Fahrenheit.
4. The LCD shows both values and refreshes every second.

## Connections
| LCD Pin | Arduino Pin |
|---------|-------------|
| RS | D12 |
| E | D11 |
| DB4 | D5 |
| DB5 | D4 |
| DB6 | D3 |
| DB7 | D2 |
| VCC | 5V |
| GND, V0, RW, LED- | GND |
| LED+ | 5V (through 220 ohm resistor) |

| TMP36 Pin | Arduino Pin |
|-----------|-------------|
| Left (Vcc) | 5V |
| Middle (Vout) | A0 |
| Right (GND) | GND |

## Code
See `digital_thermometer.ino`.

## Simulation
Built and tested in Tinkercad Circuits. See the screenshots in this repository.

## Output


