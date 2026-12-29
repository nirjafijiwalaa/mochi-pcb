# Mochi 

A custom 2-layer ESP32 PCB for an AI desk robot, designed in KiCad 9.

![Mochi PCB, front](images/front.png)

**Status:** PCB design complete. Breadboard testing, fabrication, assembly and firmware are next.

## What it's designed to do

- Hold a spoken conversation over Wi-Fi
- Show expressions on an OLED screen
- Blush when you touch its cheeks
- Notice when you come close
- React when it's shaken

## Board specs

| Spec | Value |
|---|---|
| Size | 80 × 99 mm |
| Layers | 2 |
| Components | 38 |
| Controller | ESP32 DevKit V1 (30-pin) |
| Power | 5 V over USB |

## Hardware

| Block | Part | Interface |
|---|---|---|
| Display | 0.96" OLED | I2C |
| Motion | MPU6050 | I2C |
| Distance | VL53L0X | I2C |
| Microphone | I2S MEMS module | I2S |
| Speaker amplifier | MAX98357A | I2S |
| Touch | 2 × TTP223-BA6 with copper cheek pads | GPIO |
| Cheek lights | 4 × pink LEDs, switched by 2 × AO3400A | GPIO |

## Pin map

| Signal | ESP32 pin |
|---|---|
| SDA / SCL | D4 / D15 |
| MIC_SD / MIC_WS / MIC_SCK | D32 / D25 / D26 |
| AMP_DIN / AMP_LRC / AMP_BCLK | D33 / D27 / D14 |
| TOUCH_L / TOUCH_R | D34 / D35 |
| CHEEK_L / CHEEK_R | D18 / D23 |

## Design notes

- **The PCB is the touch sensor.** The cheeks are bare copper pads connected to the touch chips, with the ground pour kept away from them.
- **Antenna keepout.** There are no tracks, vias or copper pour under the ESP32's antenna.
- **Speaker protection.** The amplifier is set to 3 dB gain to suit an 8 Ω, 0.5 W speaker.
- **Removable modules.** The ESP32, display, sensors, microphone and amplifier plug into sockets.
- **Checks.** ERC and DRC are clean, with DRC run against a manufacturer's limits.

## Images

| Back | Layout |
|---|---|
| ![Back](images/back.png) | ![Layout](images/layout.png) |

![Schematic](images/schematic.png)

## Planned for v2

- Move I2C to D21 and D22
- Move the bulk capacitor closer to the amplifier
- Route the LED tracks further from the touch pads
- Add ground via stitching

## Roadmap

- [x] Schematic
- [x] PCB layout
- [ ] Breadboard test
- [ ] Fabrication
- [ ] Assembly
- [ ] Firmware

Designed by Nirja Fijiwala
