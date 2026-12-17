# Smart Glove: Gesture Interpretation Glove

A wearable glove that reads finger bends using flex sensors and an ESP32, and recognizes a few hand gestures as words (like "HELLO" and "YES"). It is a first step toward a sign-language translation aid.

## Overview

Sign language and hand gestures carry meaning through how the fingers bend. This project measures the bend of each finger, decides whether each finger is **bent** or **straight**, and matches that pattern to a known gesture. The result is printed on the Serial Monitor.

Built during my 2nd year of ECE as a hands-on project in sensor interfacing, calibration and embedded programming.

## How It Works

1. Each finger has one **flex sensor**. Its resistance changes when it bends.
2. Each sensor is paired with a resistor to form a **voltage divider**. This turns the bend into a voltage the ESP32 can read.
3. The ESP32 reads all 5 voltages with its 12-bit ADC (values from 0 to 4095).
4. If a reading is above the **bend threshold** (2200 in the code), that finger counts as **bent**.
5. The 5 bent/straight results are compared with the known gesture patterns.
6. When the recognized gesture changes, the word is printed over Serial.

## Recognized Gestures

| Word | Thumb | Index | Middle | Ring | Little |
|------|-------|-------|--------|------|--------|
| HELLO | straight | straight | straight | straight | straight |
| YES | bent | bent | bent | bent | bent |
| GOOD | bent | straight | straight | straight | straight |
| ONE | bent | straight | bent | bent | bent |
| PEACE | bent | straight | straight | bent | bent |

Anything else prints `GESTURE NOT RECOGNIZED`.

## Hardware

| Component | Quantity | Purpose |
|-----------|----------|---------|
| ESP32 development board | 1 | Reads sensors and runs the gesture logic |
| Flex sensor | 5 | One per finger, detects bending |
| Resistor | 5 | Voltage divider for each flex sensor |
| 9V battery | 1 | Portable power source |
| DC-DC buck converter module | 1 | Steps the 9V down to a safe voltage for the ESP32 |
| Glove | 1 | Holds the sensors |
| Wires, solder, tape | - | Connections and mounting |

### Pin Connections

| Finger | ESP32 GPIO |
|--------|-----------|
| Thumb | 34 |
| Index | 35 |
| Middle | 32 |
| Ring | 33 |
| Little | 36 |

All five pins are on ESP32's ADC1 group, so they work for analog reading.

### Power

The 9V battery feeds the buck converter, and the converter's output powers the ESP32. For programming and testing, the ESP32 can also be powered over USB.

## Software

- Language: C++ (Arduino framework)
- IDE: Arduino IDE
- Board: ESP32 (install the ESP32 board package in Arduino IDE)

### Setup

1. Open `smart_glove.ino` in the Arduino IDE.
2. Select your ESP32 board and COM port.
3. Upload the code.
4. Open the Serial Monitor at **115200 baud**.
5. Wear the glove and make a gesture.

### Calibration

Every sensor, resistor and glove behaves a little differently, so the bend threshold needs tuning:

1. Print `flexValues[i]` for each finger with the hand open and with the fingers fully bent.
2. Pick a value between the two readings for each finger.
3. Update the `bendThreshold[]` array in the code.

The default is `2200` for all fingers and is only a starting point.

## Sample Output

```
====================
 SMART GLOVE SYSTEM
====================
recognize gestures
Recognized Word: HELLO
Recognized Word: YES
Recognized Word: GOOD
```

## What I Learned

- Reading analog sensors with the ESP32 ADC
- Building voltage dividers for flex sensors
- Calibrating thresholds so readings are reliable
- Powering an embedded board from a battery with a buck converter
- Turning raw physical movement into meaningful output

## Future Improvements

- Per-finger calibration routine that runs at startup
- Display or speaker output instead of Serial text
- Wireless output over Bluetooth or Wi-Fi
- More gestures, and an accelerometer for hand motion

## Repository Structure

```
smart-glove/
├── smart_glove.ino
├── images/
│   └── glove.jpg
└── README.md
```

## Author

**Moulin**
ECE student, Sathyabama Institute of Science and Technology
