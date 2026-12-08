# Dual-Mode Surveillance Robot

A low-cost robot that patrols the floor on its own, climbs a smooth vertical surface with suction-based adhesion, and detects people with AI.

Personal Professional Project (Projet Professionnel Personnel), Robotics and Intelligent Systems, USTHB, 2026-2027.
Author: Meriem Medjber

## Project documents

| Document | Link |
|---|---|
| Cahier des charges (27 October 2026) | [Read online](docs/cahier-des-charges.md) or [PDF](docs/Cahier_des_Charges_Dual_Mode_Surveillance_Robot.pdf) |
| Architecture and design dossier | [PDF](docs/Architecture_Dossier_Dual_Mode_Surveillance_Robot.pdf) |
| CAD models (SolidWorks) | [cad/](cad/) |
| Technical journal | [docs/log.md](docs/log.md) |

## Overview

Surveillance robots usually work on floors only. This project asks whether a light, low-cost platform built from locally available parts can also move on a vertical surface and detect people, without an expensive onboard computer.

| Mode | What the robot does |
|---|---|
| Ground | Patrols the floor on its own and avoids obstacles with a distance sensor. |
| Wall | The operator places the robot on a smooth vertical panel. A fan pulls air out of a sealed chamber under the robot, which presses the wheels onto the wall. |
| AI surveillance | An ESP32-CAM streams video to a laptop, where YOLOv8 detects people and raises an alert. |

Design principle: the AI proposes and the controller applies safety. YOLOv8 only produces alerts. The ESP32 owns the motors and the fan and stops the robot safely if the Wi-Fi link is lost, the tilt is abnormal or the battery is low.

## Architecture

![Hardware architecture](docs/images/hardware.png)

![State machine](docs/images/states.png)

More diagrams (context, functional architecture) are in [docs/images](docs/images) and in the architecture dossier.

## Main components

| Part | Choice |
|---|---|
| Control | ESP32 DevKit |
| Camera | ESP32-CAM, linked to the control board by UART |
| AI | Laptop running Python and YOLOv8 |
| Fan | A2212 brushless motor with a 3-blade propeller in a sealed suction chamber |
| Drive | 4 N20 gear motors with printed wheels (PLA hub, TPU tire) |
| Sensors | MPU6050 IMU, VL53L0X distance sensor |
| Chassis | 3D-printed, modelled in SolidWorks |

## Status

- [x] Cahier des charges
- [x] Architecture and design dossier
- [x] CAD: wheel, plate, fan ring
- [ ] CAD: motor block, skirt, full assembly
- [ ] Parts ordered
- [ ] Suction bench test (go / no-go for wall mode)
- [ ] Firmware: ground mode and patrol
- [ ] Camera stream and YOLOv8 detection
- [ ] Wall mode with safety tether
- [ ] Simulation (drive model and adhesion margin)
- [ ] Final demonstration and report

## Repository structure

```
docs/       Cahier des charges, architecture dossier, diagrams, technical journal
cad/        SolidWorks models of the chassis, fan ring, wheels
firmware/   ESP32 control firmware and ESP32-CAM firmware
vision/     YOLOv8 detection scripts for the laptop
tests/      Test records and photos (suction, detection, ground mobility)
```

## References

- rjafari44, [Scorpius Wall-Climbing Robot](https://github.com/rjafari44/Scorpius-Wall-Climber-Robot): open-source radio-controlled suction climber used as a reference design. This project adds autonomous patrol, computer vision and a safety state machine.
- [GECO Wall Climbing Robot](https://www.instructables.com/GECO-Wall-Climbing-Robot) (Instructables).
- Ultralytics YOLOv8 documentation.
