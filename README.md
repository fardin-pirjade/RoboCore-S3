<p align="center">
  <img src="./docs/assets/banner.svg" width="100%" alt="RoboCore S3: 4-layer ESP32-S3 robot controller with protected multi-rail power, motor, servo and sensor I/O"/>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Status-Design_Complete-bf8700?style=flat-square"/>
  <img src="https://img.shields.io/badge/ESP32--S3-E7352C?style=flat-square&logo=espressif&logoColor=white"/>
  <img src="https://img.shields.io/badge/KiCad-314CB0?style=flat-square&logo=kicad&logoColor=white"/>
  <img src="https://img.shields.io/badge/4--Layer_PCB-555?style=flat-square"/>
  <img src="https://img.shields.io/badge/Robotics-0f766e?style=flat-square"/>
</p>

<p align="center">
  <a href="#2--how-it-works">How It Works</a> ·
  <a href="#4--hardware">Hardware</a> ·
  <a href="#5--pin-map">Pin Map</a> ·
  <a href="#6--design-decisions">Design Decisions</a> ·
  <a href="https://github.com/fardin-pirjade">← Back to Profile</a>
</p>

<p align="center">
  <img src="./docs/assets/board-3d.jpg" width="90%" alt="3D render of the RoboCore S3 board"/>
</p>

### 1 · Overview

**RoboCore S3** is a 4-layer robot controller that puts everything a mobile robot needs on one board: a protected 12 V battery input, four regulated power rails, DC motor and servo outputs, current and motion sensing, user I/O and expansion ports, all controlled by an ESP32-S3.

- **Problem:** A typical robot build is a stack of separate modules, loose wiring and multiple power supplies. It's hard to debug, and power problems (brown-outs, reversed batteries, stalled servos) are the most common cause of failures.
- **Solution:** One integrated board with input protection, a dedicated rail for each load, per-port servo protection and built-in current monitoring, with every connector labelled.
- **Accessible by design:** All parts are through-hole components or ready-made modules, so the board is easy to assemble, repair and modify. The complex power and protection design is already done, which makes it suitable for teaching robotics as well as building robots.
- **Status:** Schematic and 4-layer PCB layout complete in KiCad. Not yet fabricated.

### 2 · How It Works

<p align="center"><img src="./docs/assets/architecture.svg" width="100%" alt="System architecture: sensors to ESP32-S3 to motors, servos, LEDs and display"/></p>

1. **Power in:** a 12 V LiPo connects through an **XT30** connector, passes a **10 A fuse**, an **IRF4905 reverse-polarity MOSFET** and an **SMBJ18A TVS diode**, and becomes the protected 12 V bus.
2. **Power rails:** the 12 V bus feeds the motor driver directly. Three **MP1584 buck converters** make **6.5 V** for servos, **5 V** for the ESP32-S3 board, RGB LEDs and encoders, and **3.3 V** for sensors and the I²C bus.
3. **Control:** the ESP32-S3 reads the IMU, current sensors, encoders, buttons and battery voltage, and talks over Wi-Fi or BLE.
4. **Actuate:** it drives DC motors through an external motor driver, four servos directly, two RGB LEDs, an OLED and a buzzer.

### 3 · Features

| Area | What's on the board |
|---|---|
| **Controller** | ESP32-S3 N16R8 dev board in sockets: Wi-Fi, BLE, 16 MB flash, 8 MB PSRAM |
| **Power Input** | 12 V LiPo via XT30, 10 A fuse, reverse-polarity protection (IRF4905), surge protection (SMBJ18A TVS) |
| **Power Rails** | 12 V motor rail · 6.5 V servo rail · 5 V logic rail · 3.3 V sensor rail, with an LED indicator on each |
| **DC Motors** | Motor driver header (2× PWM + DIR) and an MD+ / MD− screw terminal to power an external driver |
| **Servos** | 4 plug-in servo ports with power and signal, each protected by its own **polyfuse**. No external servo driver needed |
| **Current Sensing** | 2× INA219 to measure servo and motor-driver current |
| **Battery Monitor** | Voltage divider (68 kΩ / 10 kΩ) with filter capacitor to an ADC pin |
| **Motion Sensing** | MPU6050 accelerometer and gyroscope on board |
| **Encoders** | 2 encoder ports (A/B channels) |
| **Expansion** | 4× I²C ports · 2× UART ports · 1 analog port (2 ADC pins) |
| **User I/O** | I²C OLED · 2 chained WS2812B RGB LEDs on one GPIO · buzzer · 2 push buttons |
| **PCB** | 4-layer: signal on top and bottom, split power plane, solid ground plane |
| **Assembly** | Through-hole parts and plug-in modules, 4 mounting holes |

### 4 · Hardware

<table>
<tr>
<td width="50%"><img src="./docs/assets/schematic.png" width="100%" alt="Schematic"/><p align="center"><sub>Schematic</sub></p></td>
<td width="50%"><img src="./docs/assets/pcb-layout.png" width="100%" alt="PCB layout"/><p align="center"><sub>PCB layout</sub></p></td>
</tr>
</table>

**Design files:** [Schematic (PDF)](hardware/outputs/schematic.pdf) · [PCB layout (PDF)](hardware/outputs/pcb-layout.pdf)

**Layer stack-up**

| Layer | Use |
|---|---|
| L1 · Top | Signal routing and components |
| L2 · Inner | **Power plane, split into 12 V, 6.5 V, 5 V and 3.3 V zones** |
| L3 · Inner | Solid ground plane |
| L4 · Bottom | Signal routing |

**Main components**

| Part | Function | Qty |
|---|---|---|
| ESP32-S3 N16R8 dev board | Main controller with Wi-Fi and BLE | 1 |
| MP1584 buck module | 6.5 V servo, 5 V logic and 3.3 V sensor rails | 3 |
| IRF4905 P-channel MOSFET | Reverse-polarity protection | 1 |
| SMBJ18A TVS diode | Surge and spike protection on the 12 V input | 1 |
| 10 A fuse | Over-current protection on the battery input | 1 |
| Polyfuse | Per-port servo over-current protection | 4 |
| SS54 Schottky diode | On the servo rail output | 1 |
| INA219 module | Current sensing | 2 |
| MPU6050 module | 6-axis IMU | 1 |
| OLED (I²C) | Display | 1 |
| WS2812B RGB LED | Status LEDs, chained | 2 |
| Buzzer · push buttons | User feedback and input | 1 · 2 |
| XT30 connector · screw terminal | Battery input · motor driver power | 1 · 1 |

### 5 · Pin Map

| Function | ESP32-S3 GPIO |
|---|---|
| I²C SDA / SCL (OLED, MPU6050, INA219 ×2, 4 ports) | 4 / 5 |
| Servo 1 · 2 · 3 · 4 | 38 · 48 · 47 · 21 |
| Motor PWM1 / DIR1 | 14 / 13 |
| Motor PWM2 / DIR2 | 12 / 11 |
| Encoder 1 A / B | 6 / 7 |
| Encoder 2 A / B | 15 / 16 |
| UART 1 TX / RX | 17 / 18 |
| UART 2 TX / RX | 8 / 9 |
| Battery voltage | 10 |
| Analog port A1 / A2 | 1 / 2 |
| RGB LEDs (WS2812B data) | 40 |
| Buzzer | 39 |
| Button 1 / Button 2 | 41 / 42 |

### 6 · Design Decisions

- **4-layer stack-up with a split power plane:** each rail gets a wide, low-impedance copper zone on L2 instead of thin traces, and the solid ground plane on L3 gives every signal a short return path. This cuts voltage drop and noise from motor and servo currents.
- **Separate buck converter per rail:** servo and motor current spikes stay off the ESP32-S3 and sensor supplies, so the controller doesn't brown out and reset when a servo stalls.
- **P-MOSFET for reverse polarity instead of a diode:** an IRF4905 drops far less voltage than a series diode at motor currents, so less power is wasted as heat.
- **Fuse, TVS and per-port polyfuses:** the 10 A fuse protects the battery wiring, the SMBJ18A clamps voltage spikes from the motors, and each servo port has its own polyfuse, so one stalled servo can't take down the board.
- **6.5 V servo rail:** standard servos deliver more torque than at 5 V.
- **Two INA219 current sensors:** the firmware can see real power use and detect a stalled motor or servo from its current draw.
- **One shared I²C bus with 4 ports and chained WS2812B LEDs:** more devices for fewer GPIOs, leaving pins free for motors, servos and encoders.
- **Through-hole parts and modules:** easy to assemble, inspect and repair, and any damaged module can be swapped.

### 7 · Next Steps

- [x] Schematic and 4-layer PCB layout
- [ ] Fabricate and assemble Rev 1.0
- [ ] Bring-up: power rails, protection, every port
- [ ] Example firmware: motors, servos, IMU, OLED, Wi-Fi control
- [ ] Getting-started guide and example projects

### 8 · Repository Structure

```
├── hardware/
│   ├── outputs/        schematic.pdf · pcb-layout.pdf
│   └── kicad/          KiCad source (to be added)
├── firmware/           example sketches (planned)
├── docs/
│   ├── assets/         banner, diagrams, renders
│   └── project.json    banner and diagram content
└── tools/              make_assets.py
```

### 9 · License

Hardware design under [CERN-OHL-S-2.0](https://ohwr.org/cern_ohl_s_v2.txt).

---

<sub>Rev 1.0 · Fardin Pirjade · Embedded Systems, IoT &amp; Robotics Engineer · <a href="https://github.com/fardin-pirjade">github.com/fardin-pirjade</a> · 73 de VU27FP 📻</sub>
