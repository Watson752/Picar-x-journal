<div align="center">

# 🚗 PiCar-X Journal

**Building a line-following, vision-enabled robot car, one session at a time.**

![Raspberry Pi 4](https://img.shields.io/badge/Raspberry%20Pi-4-C51A4A?logo=raspberrypi&logoColor=white)
![SunFounder PiCar-X](https://img.shields.io/badge/SunFounder-PiCar--X-0A66C2)
![Python](https://img.shields.io/badge/Python-3-3776AB?logo=python&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-vision-5C3EE8?logo=opencv&logoColor=white)
![Status](https://img.shields.io/badge/status-in%20progress-orange)

<!-- Add a photo of the finished car here: ![PiCar-X](media/car.jpg) -->

</div>

A build log for a [SunFounder PiCar-X](https://docs.sunfounder.com/projects/picar-x-v20/en/latest/)
on a Raspberry Pi 4, covering setup, wiring, calibration, line tracking and
computer vision. It includes the things that broke and how I fixed them.

**Contents:** [Progress](#-progress) · [How it fits together](#-how-it-fits-together) ·
[Hardware](#-hardware) · [Wiring](#-wiring) · [Software](#-software) ·
[Repo layout](#-repo-layout) · [Journal](#-journal) · [References](#-references)

---

## ✅ Progress

| Stage | Status |
| --- | :---: |
| Pi 4 running headless, reachable over SSH | ✅ |
| SunFounder libraries installed (robot-hat, vilib, picar-x) | ✅ |
| Camera working | ✅ |
| Car wired, servos and motors calibrated | ✅ |
| Grayscale module calibrated | ⬜ |
| Line tracking (grayscale sensors) | ⬜ |
| Color detection (vilib / OpenCV) | ⬜ |
| Camera-based line follower (OpenCV) | ⬜ |
| Obstacle avoidance (ultrasonic) | ⬜ |

## 🧩 How it fits together

```mermaid
flowchart LR
    Laptop["Laptop<br/>(SSH, scp)"] -- Wi-Fi --> Pi["Raspberry Pi 4<br/>Python + OpenCV"]
    Pi -- "40-pin header" --> HAT["Robot HAT V4"]
    Battery["2x 18650 battery"] --> HAT
    HAT --> Servos["3 servos<br/>(steer, pan, tilt)"]
    HAT --> Motors["2 drive motors"]
    HAT --> Gray["Grayscale module<br/>(line sensing)"]
    HAT --> Sonar["Ultrasonic module"]
    Camera["Camera"] -- "ribbon cable" --> Pi
```

## 🔧 Hardware

| Part | Notes |
| --- | --- |
| Raspberry Pi 4 | 64-bit Raspberry Pi OS (with desktop), microSD |
| SunFounder PiCar-X kit | Robot HAT V4, grayscale module, ultrasonic module, camera module |
| Power | 2x 18650 batteries, charged through the Robot HAT's USB-C CHARGE port |
| Laptop | CachyOS (Arch), fish shell, used to flash the card and SSH in |

## 🔌 Wiring

Robot HAT V4. Check against the paper manual that came with the kit.

| Part | Port |
| --- | --- |
| Camera pan servo | `P0` |
| Camera tilt servo | `P1` |
| Steering servo | `P2` |
| Drive motors | `MOTOR 1`, `MOTOR 2` |
| Grayscale module | `A0`, `A1`, `A2` |
| Ultrasonic module | `D2` (Trig), `D3` (Echo) |
| Camera | ribbon cable to the Pi's CAMERA port |

## 💾 Software

SunFounder libraries, installed in this order (current branches are on their
[install page](https://docs.sunfounder.com/projects/picar-x-v20/en/latest/python/install_all_modules.html)):

1. `robot-hat` (branch 2.5.x)
2. `vilib`
3. `picar-x` (branch 2.1.x)

<details>
<summary>Scripts I use from <code>~/picar-x/example</code></summary>

| Script | What it does |
| --- | --- |
| `1.cali_servo_motor.py` | Trim steering and camera servos, fix motor direction |
| `1.cali_grayscale.py` | Calibrate the line and cliff sensors |
| `6.line_tracking.py` | Follow a line of black tape |
| `7.computer_vision.py` | Color, face and QR detection, streamed to a browser |

</details>

## 📁 Repo layout

```
README.md
docs/       setup, wiring and troubleshooting notes
journal/    one short dated entry per session
code/       my own scripts, copied off the Pi
media/      photos of the wiring and test images
```

## 📓 Journal

| Date | What happened |
| --- | --- |
| 2026-12-04 | Camera working, wiring done, servos and motors calibrated. Next: grayscale calibration and the first line-tracking run. |

## 📚 References

- [SunFounder PiCar-X documentation](https://docs.sunfounder.com/projects/picar-x-v20/en/latest/)
- [picar-x](https://github.com/sunfounder/picar-x) · [robot-hat](https://github.com/sunfounder/robot-hat) · [vilib](https://github.com/sunfounder/vilib)

I link to SunFounder's code instead of copying it. Check each repo's license
before reusing anything from it.

> **Notes to self:** never commit Wi-Fi passwords or other credentials, and put
> the car on a box before running any motor or servo script.
