<div align="center">

# 🎯 Autonomous 2-Axis Target Acquisition & Fire-Control Turrent

**Sweep. Confirm. Lock. Fire.**

STM32F103 sentry turret design with a live 3D digital twin in your browser

![MCU](https://img.shields.io/badge/MCU-STM32F103C8T6-00ff88?style=for-the-badge)
![Core](https://img.shields.io/badge/ARM-Cortex--M3-38bdf8?style=for-the-badge)
![3D](https://img.shields.io/badge/Three.js-r128-ffaa00?style=for-the-badge)
![Type](https://img.shields.io/badge/CEP-Microprocessor%20Systems-ff2a4b?style=for-the-badge)

### [🚀 LIVE DEMO](https://astra-zombater.github.io/Autonomous-2-axis-target-acquisition-fire-control-turret/)

</div>

---

## ⚡ Overview

A two-axis turret that finds a target, confirms it, tracks it and marks it with a laser, with no human input. This repository holds the **3D digital twin**, which simulates the control logic and register behaviour of the design.

> The laser is a target designator that stands in for a fire command. The register values in the demo are simulated, not read from hardware.

## 🧠 How It Thinks

```
PATROL ──target in range──▶ VERIFY ──3 hits──▶ ENGAGE ──target down──▶ COOLDOWN
  ▲                           │                                           │
  └────────── miss ───────────┘                                           │
  ▲                                                                       │
  └───────────────────────────────────────────────────────────────────────┘
```

| State | Behaviour |
| --- | --- |
| 🟢 **PATROL** | Pan sweeps 15° to 165° |
| 🟡 **VERIFY** | Sweep stops, 3 consecutive detections required |
| 🔴 **ENGAGE** | Pan and tilt track the target, laser on |
| 🔵 **COOLDOWN** | Laser off, back to patrol |

## 🔥 Features

- Autonomous 2-axis tracking and manual override
- Live view of `TIM2`, `TIM3` and `GPIOB` values
- Ultrasonic radar scope and `USART1` serial console
- Adjustable engagement threshold (15 to 60 cm) and sweep speed
- Buzzer audio and target destruction effects
- **Project Briefing** mode: click any of 7 components to bring it forward with an explanation, or explode the whole turret

## 🛠️ Hardware Design

| Component | Role |
| --- | --- |
| STM32F103C8T6 (Blue Pill) + ST-Link V2 | Controller and debugger |
| Pan-tilt bracket + 2× SG90 servos | Azimuth and elevation |
| HC-SR04 ultrasonic sensor | Ranging |
| 5 V red laser diode module | Target designator |
| Piezo buzzer and indicator LEDs | Alerts and status |
| LM2596 buck converter or 5 V 2 A adapter | Servo power |
| USB-to-TTL (FTDI / CH340) | UART telemetry |

## 📐 Control Math

| Function | Formula |
| --- | --- |
| Pan pulse (µs) | `CCR1 = 1000 + (pan / 180) × 1000` |
| Tilt pulse (µs) | `CCR2 = 1500 + (tilt / 90) × 500` |
| Distance (cm) | `echo_time_µs / 58.2` |

Servo PWM runs at **50 Hz** and telemetry at **115200 baud**.

## 🎮 Run It

No build step. Open `index.html` in a modern browser with an internet connection (libraries load from CDNs).

| Input | Action |
| --- | --- |
| Drag the target | Move the intruder |
| `W` `A` `S` `D` / arrows | Move the intruder on the floor plane |
| `Q` / `E` | Lower or raise the intruder |
| Drag empty space | Orbit the camera |
| **Spawn Intruder** | Drop a new target into range |

## 👾 Alchemist

| Name | Roll Number |
| --- | --- |
| **Muzammil Maqsood** (ASTRA ZOMBATER) | 2024ee663 |


**Submitted to:** Engr. Osama bin Naeem<br>
**Course:** Microprocessor Systems, 5th Semester<br>
**University:** University of Engineering and Technology Lahore (Narowal Campus)

---

<div align="center">

**/// TARGET ACQUIRED ///**

⭐ Star the repo if it locked on to you

</div>
