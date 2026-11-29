# MiniOS-ESP32

A tiny OLED-based operating environment built for the ESP32.

MiniOS is an experimental embedded software project featuring an interactive OLED interface, physical button navigation, and a growing collection of planned applications and games.

## Current Version

**v0.3 — Six-button navigation upgrade**

Previous releases remain available in the `src/` directory.

| Version | Description |
|---|---|
| v0.2 | First public version with three-button navigation |
| v0.3 | Upgraded to six-button navigation |

## Hardware Requirements

- ESP32 DevKit V1
- 0.96-inch OLED display (128×64, SSD1306, I²C)
- 6 tactile push buttons
- Breadboard
- Jumper wires
- USB cable for programming and power

## Wiring

### OLED Display

| OLED Pin | ESP32 Pin |
|---|---|
| GND | GND |
| VCC | 3V3 |
| SCL | GPIO22 |
| SDA | GPIO21 |

### Buttons (v0.3)

| Button | ESP32 Pin |
|---|---|
| UP | GPIO18 |
| DOWN | GPIO19 |
| LEFT | GPIO16 |
| RIGHT | GPIO17 |
| SELECT | GPIO23 |
| BACK | GPIO25 |

Each button connects its assigned GPIO pin to GND when pressed. MiniOS uses the ESP32's internal pull-up resistors (`INPUT_PULLUP`).

## Software Requirements

- Arduino IDE
- ESP32 board support package
- Adafruit SSD1306 library
- Adafruit GFX Library

## Installation

1. Install Arduino IDE.
2. Install ESP32 board support.
3. Install the Adafruit SSD1306 and Adafruit GFX libraries.
4. Open the desired sketch from the `src/` directory:
   - `MiniOS_v0.2.ino`
   - `MiniOS_v0.3.ino`
5. Select **ESP32 Dev Module** as the board.
6. Connect your ESP32 and select its serial port.
7. Compile and upload the sketch.

## Controls

### v0.2

| Button | Function |
|---|---|
| UP | Move selection up |
| DOWN | Move selection down |
| SELECT | Open a menu item or return home |

### v0.3

| Button | Function |
|---|---|
| UP | Move selection up |
| DOWN | Move selection down |
| LEFT | Navigate left / go back |
| RIGHT | Navigate right / open selected item |
| SELECT | Select / confirm |
| BACK | Return to the previous screen |

## Current Features

- OLED boot screen
- Interactive home menu
- Physical button navigation
- System information screen
- Settings placeholder
- Applications placeholder
- About screen

## Roadmap

- [x] v0.1 — Initial OLED boot screen prototype
- [x] v0.2 — Interactive menu and three-button navigation
- [x] v0.3 — Six-button navigation upgrade
- [ ] Snake game
- [ ] Calculator
- [ ] Clock application
- [ ] Expanded
