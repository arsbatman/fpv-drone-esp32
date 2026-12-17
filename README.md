# 3D-Printed FPV Drone (5-inch)

5-inch FPV drone with a fully 3D-printed airframe, built from self-selected components. Controlled over Wi-Fi via ESP32 and configured in Betaflight.

![Drone photo](docs/drone.jpg) <!-- TODO: add a photo -->

Flight video: <!-- TODO: link -->

## Specs
- Frame: fully 3D-printed, model files in `cad/`
- Flight controller: <!-- TODO: model -->
- Control: ESP32 over Wi-Fi <!-- TODO: how ESP32 talks to the flight controller: UART/MSP/SBUS? -->
- Firmware / configuration: Betaflight <!-- TODO: version -->
- Size / class: 5-inch FPV
- Weight: <!-- TODO --> | Flight time: <!-- TODO -->

## Components (BOM)
| Part | Model | Notes |
|------|-------|-------|
| Motors | <!-- TODO --> | |
| ESCs | <!-- TODO --> | |
| Propellers | <!-- TODO --> | |
| Battery | <!-- TODO --> | |
| Camera / VTX | <!-- TODO --> | |

## 3D printing
- Printer: <!-- TODO -->, material: <!-- TODO: PETG / PLA / TPU -->
- Print settings: <!-- TODO: layer height, infill -->
- Files: `cad/` <!-- STL + source (Fusion 360) -->

## Betaflight setup
<!-- TODO: PID values, modes, config dump file in `config/` -->

## Repository structure
```
cad/       3D models and STL files
config/    Betaflight dump
firmware/  ESP32 code
docs/      photos, diagrams
```
