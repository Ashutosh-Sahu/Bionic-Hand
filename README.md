# Wireless Bionic Hand

A bionic hand that copies human finger movements over Wi-Fi. Five flex sensors on the wearer's fingers are read by one ESP8266, which sends the values to a second ESP8266 that drives five servos, one per finger.

## Highlights

- 5 flex sensors controlling 5 servos, one per finger
- 2 ESP8266 boards linked directly over Wi-Fi, with no router or internet needed
- 4 sensors read through an external I2C ADC, and the fifth through the ESP8266's own analog pin
- Separate bend threshold for each finger, so each sensor can be calibrated on its own

## How it works

```mermaid
flowchart LR
    F1["Flex sensors 1-4"] --> ADC["I2C ADC<br/>address 0x48"]
    ADC -->|I2C| S["ESP8266 station<br/>(glove side)"]
    F2["Flex sensor 5"] -->|A0| S
    S -->|"Wi-Fi, TCP port 80"| AP["ESP8266 access point<br/>(hand side)"]
    AP -->|PWM| SV["5 servos"]
```

1. The hand-side ESP8266 creates its own Wi-Fi network and runs a TCP server on port 80.
2. The glove-side ESP8266 joins that network and reads all five sensors about once per second.
3. It sends the readings as one comma-separated line, for example `150,120,240,90,60`.
4. The hand side splits the line and compares each value with that finger's threshold.
5. At or above the threshold the servo moves to 180°. Below it, the servo moves to 0°.

## Repository structure

| File | Runs on | Purpose |
|------|---------|---------|
| `station_code.ino` | Glove-side ESP8266 | Reads the flex sensors and sends the values |
| `access_point_code.ino` | Hand-side ESP8266 | Hosts the Wi-Fi network, receives the values and drives the servos |

## Hardware

- 2 × ESP8266 development boards with `D1`-`D6` pin labels (NodeMCU style)
- 5 × flex sensors, each with a fixed resistor to form a voltage divider
- 1 × 4-channel I2C ADC at address `0x48` (the code uses PCF8591-style commands)
- 5 × servo motors
- Separate 5 V supply for the servos

## Wiring

**Glove side (station)**

| Signal | ESP8266 pin |
|--------|-------------|
| ADC SDA | D2 |
| ADC SCL | D1 |
| Flex sensor 5 | A0 |

Flex sensors 1-4 connect to the four analog inputs of the ADC.

**Hand side (access point)**

| Servo | ESP8266 pin | Closes when reading is |
|-------|-------------|------------------------|
| 1 | D2 | ≥ 145 |
| 2 | D3 | ≥ 245 |
| 3 | D4 | ≥ 230 |
| 4 | D5 | ≥ 210 |
| 5 | D6 | ≥ 210 |

> Power the servos from their own supply rather than from the ESP8266, and connect all grounds together.

## Getting started

1. Install the [Arduino IDE](https://www.arduino.cc/en/software) and add ESP8266 board support through the Boards Manager. The `ESP8266WiFi`, `Servo` and `Wire` libraries come with it.
2. Clone this repository:
   ```bash
   git clone https://github.com/Ashutosh-Sahu/Bionic-Hand.git
   ```
3. Change the `ssid` and `password` in **both** files. They must match.
4. Upload `access_point_code.ino` to the hand-side board and power it on first.
5. Upload `station_code.ino` to the glove-side board.
6. Open the Serial Monitor at 115200 baud. The glove side prints `WiFi connected`, then each line it sends.

The Arduino IDE needs each sketch in a folder with the same name. It offers to create the folder when you open the file.

## Calibration

Every flex sensor and resistor pair reads differently, so the thresholds need tuning:

1. Watch the `Sent:` lines on the glove side's Serial Monitor.
2. Note each finger's value when straight and when bent.
3. Set the matching threshold in `access_point_code.ino` to a value between the two.

Use the values shown in the `Sent:` lines, not raw ADC readings. `station_code.ino` trims the last character of the line before sending, so the fifth value arrives without its final digit.

## Current limitations

- Fingers are either fully open or fully closed, with no positions in between.
- Readings are sent about once per second, so the hand follows with a short delay.
- Thresholds are fixed in the code and need a re-upload to change.

## Possible improvements

- Map sensor values to servo angles for proportional finger movement
- Keep one connection open and send readings faster
- Add automatic calibration at startup

## Author

**Ashutosh Sahu** · [GitHub](https://github.com/Ashutosh-Sahu) · [LinkedIn](https://www.linkedin.com/in/ashutosh-sahu-756080288/)
