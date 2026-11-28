# 🖱️ Wearable Air Mouse

A wrist-worn, surface-independent **Bluetooth air mouse**. An **ESP32** reads wrist motion from an **MPU-6050** gyroscope/accelerometer and turns it into cursor movement over **BLE HID**, while **fingertip tactile switches** act as the mouse buttons (left-click, right-click, drag).

Course project for **PBCST504 – Microcontrollers**, B.Tech Computer Science and Engineering, **Albertian Institute of Science and Technology (AISAT), Kalamassery, Kochi**.

![ESP32](https://img.shields.io/badge/MCU-ESP32-red)
![IMU](https://img.shields.io/badge/Sensor-MPU--6050-blue)
![BLE](https://img.shields.io/badge/Wireless-BLE%20HID-0082FC)
![Arduino](https://img.shields.io/badge/Firmware-Arduino%20C%2B%2B-00979D)

---

## 🎥 Demo

[![Demo preview](docs/demo-preview.gif)](docs/demo.mp4)

▶️ **[Watch the full demo video](docs/demo.mp4)** (about 44 seconds) — shows the wrist pod, Bluetooth pairing as "Wrist Air Mouse", and moving the cursor, opening the right-click menu and browsing with the wearable.

---

## Table of Contents

- [Features](#features)
- [How it works](#how-it-works)
- [Hardware](#hardware)
- [Wiring](#wiring)
- [Controls](#controls)
- [Firmware](#firmware)
- [Getting started](#getting-started)
- [Prototype photos](#prototype-photos)
- [Status, limitations and future scope](#status-limitations-and-future-scope)
- [Team](#team)
- [Full report](#full-report)

---

## Features

- **Surface-independent** cursor control — no desk or mouse pad needed.
- **Wrist motion → cursor** using the MPU-6050 gyroscope, with start-up gyro calibration and a dead zone to ignore hand tremor.
- **Native Bluetooth Low Energy mouse** (BLE HID): pairs as *Wrist Air Mouse*, no dongle or driver.
- **Fingertip switches** for left-click, right-click and press-and-hold drag, with 25 ms debouncing.
- **Rechargeable**: 3.7 V Li-Po battery with a TP4056 Type-C charging board.
- Built from low-cost, off-the-shelf parts.

Possible uses: presentations and lectures, mobile workstations, interactive teaching, and exploring alternative or assistive input devices.

## How it works

![Block diagram](docs/images/block-diagram.jpg)

1. The **MPU-6050** measures wrist angular velocity and sends it to the **ESP32** over I²C.
2. The ESP32 subtracts the calibration offset, applies a dead zone, scales the rate by a sensitivity factor and converts it into relative X/Y movement.
3. Fingertip switches are read and debounced and converted to mouse-button states.
4. Movement and button reports are sent to the paired computer over **BLE HID**.

Operational sequence: power on → initialise I²C and MPU-6050 → calibrate gyro (keep the wrist still for about 2 seconds) → start BLE and wait for pairing → read sensor and switches → filter and map → send report → repeat.

## Hardware

| Part | Purpose |
|---|---|
| ESP32 development board | Main controller, runs the firmware and BLE HID |
| MPU-6050 (GY-521) | 3-axis accelerometer + 3-axis gyroscope (I²C) |
| 2 × tactile switches on fingertip rings | Index and middle finger buttons |
| 3.7 V Li-Po battery | Power source |
| TP4056 Type-C charging board | Battery charging |
| Wrist pod, strap and thin flexible wires | Enclosure and wiring along the fingers |

## Wiring

Pin assignments used in the firmware:

| Signal | ESP32 pin |
|---|---|
| MPU-6050 SDA | GPIO 21 |
| MPU-6050 SCL | GPIO 22 |
| Index-finger switch | GPIO 25 (input with pull-up) |
| Middle-finger switch | GPIO 26 (input with pull-up) |

Each switch connects its GPIO to GND (pressed = LOW). The MPU-6050 is detected at I²C address `0x68` (falls back to `0x69`).

> ⚠️ Do not connect the Li-Po directly to an unsuitable ESP32 pin; power the board through a proper regulated path.

## Controls

| Action | Result |
|---|---|
| Tilt / rotate the wrist | Moves the cursor |
| **Tap** index finger switch | Left-click |
| **Press and hold** index switch (≥ 250 ms) while moving | Drag (left button held until release) |
| Press middle finger switch | Right-click |

## Firmware

Written in the Arduino framework for ESP32 (full listing in section 3.5 of the report). Key settings:

| Constant | Value | Meaning |
|---|---|---|
| `GYRO_LSB_PER_DPS` | 65.5 | Gyro scale (±500 °/s range) |
| `DEADZONE_DPS` | 1.2 | Ignore rotation below this rate |
| `SENSITIVITY` | 11.5 | Cursor speed multiplier |
| `X_DIRECTION` / `Y_DIRECTION` | -1 / -1 | Axis direction flips |
| `DEBOUNCE_MS` | 25 | Switch debounce time |
| `HOLD_TO_DRAG_MS` | 250 | Hold time before a press becomes a drag |

Calibration averages 400 gyro samples at start-up; if the sensor is not found or the readings are unreliable, the firmware prints an error on the serial monitor (115200 baud) instead of moving the cursor.

## Getting started

1. Install the **Arduino IDE** with **ESP32 board support**.
2. Install a **BLE mouse library for ESP32** that provides `BleMouse.h` (for example *ESP32 BLE Mouse*).
3. Wire the components as in [Wiring](#wiring).
4. Open the firmware sketch, select your ESP32 board and port, and upload.
5. Open the serial monitor at **115200 baud** and keep the wrist still while it calibrates.
6. On your computer, open Bluetooth settings and pair with **"Wrist Air Mouse"**.
7. Move your wrist and use the fingertip switches.

## Prototype photos

| Pairing and browsing | Cursor control and right-click menu |
|:--:|:--:|
| ![Pairing](docs/images/pairing-and-browsing.jpg) | ![Cursor and right click](docs/images/cursor-and-right-click.jpg) |

| Wrist pod internals | Wire exit |
|:--:|:--:|
| ![Wrist pod open](docs/images/wrist-pod-open.jpg) | ![Wiring](docs/images/wrist-pod-wiring.jpg) |

## Status, limitations and future scope

The prototype pairs over Bluetooth and moves the cursor and clicks (see the demo above). Formal measurements (latency, accuracy, battery runtime) were **not recorded** in the report, so none are claimed here.

**Limitations**
- Cursor accuracy depends on calibration, filtering and sensitivity tuning.
- Natural wrist movement can move the cursor unintentionally; there is no clutch/activation gesture yet.
- Wires along the fingers affect comfort and durability.
- BLE HID behaviour depends on the ESP32 variant, library and host computer.
- Scrolling is described in the design but is not implemented in the current firmware.

**Future scope**
- Better filtering and configurable sensitivity profiles.
- A clutch/activation gesture to stop unintended movement.
- Wireless or more compact fingertip input instead of wires.
- Smaller, more comfortable 3D-printed enclosure.
- Battery-level indication and power management.
- Structured usability, response-time and endurance testing.

## Team

| Name | Roll No. |
|---|---|
| Chriz Ben Biju | AIK24CS043 |
| Ken Joe Augustine | AIK24CS074 |
| Afin T Sony | AIK24CS013 |
| Abin Binoy | AIK24CS007 |

**Department:** Computer Science and Engineering, AISAT, Kalamassery, Kochi – 682022 (2024–2028 batch)
**Faculty in charge:** Sweety Joy C
**Head of Department:** Dr. Jeswin Roy Dcouth
**Course:** PBCST504 Microcontrollers (B.Tech Semester V)

## Full report

📄 The complete project report is in this repository: [`Wearable_Air_Mouse_Report.pdf`](Wearable_Air_Mouse_Report.pdf).

## References

1. InvenSense, *MPU-6000 and MPU-6050 Product Specification*.
2. Espressif Systems, *ESP32 Series Documentation and Technical Reference Manual*.
3. Bluetooth SIG, *HID over GATT Profile (HOGP) Specification*.
4. Arduino documentation.
5. TP4056 charging-controller datasheet.
