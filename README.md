# rex-robo_dog 🐕

[![MIT License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![ROS2 Humble](https://img.shields.io/badge/ROS2-Humble-blue)](https://docs.ros.org/en/humble/)
[![Docker](https://img.shields.io/badge/Docker-Ready-2496ED?logo=docker)](docker/)
[![Raspberry Pi](https://img.shields.io/badge/Pi-4%2F5-C51A4A?logo=raspberry-pi)](https://www.raspberrypi.com/)
[![12-DOF](https://img.shields.io/badge/DOF-12-orange)](quad_ws/src/quad_main/)
[![PCA9685](https://img.shields.io/badge/PWM-PCA9685-purple)](quad_ws/src/quad_motors/)
[![Last commit](https://img.shields.io/github/last-commit/sam-black007/rex-robo_dog)](https://github.com/sam-black007/rex-robo_dog/commits)
[![Commit activity](https://img.shields.io/github/commit-activity/m/sam-black007/rex-robo_dog)](https://github.com/sam-black007/rex-robo_dog/graphs/commit-activity)

> **Status:** 🟡 Development — Frame v2.2 is being tested and nearly ready for replication.

A **12-DOF quadruped robot dog** running **ROS2 Humble in Docker** on a **Raspberry Pi 4/5**, teleoperated with a **PS4/PS5 controller**, walking with linked-leg inverse kinematics and Bezier-curve gaits — designed, printed, wired and sourced by our student team, and simulated in PyBullet before it ever touches the floor.

**12 DOF · 8 ROS2 packages · 74 Python files · ≈186 mm wheelbase · 91 mm track · 4 walking demos**

<p align="center">
  <img src="assets/walking.gif" width="720" alt="REX quadruped robot dog walking — real demo GIF">
</p>

<p align="center"><em>REX walking — real hardware demo (more demos below).</em></p>

### Contents

[Watch it walk](#watch-it-walk) · [Features](#features) · [Architecture](#architecture) · [Specs in pictures](#specs-in-pictures) · [Build journey](#build-journey) · [Quick start](#quick-start-raspberry-pi) · [ROS2 workspace](#ros2-workspace) · [Hardware & BOM](#hardware--bom) · [Contributors](#contributors) · [What's in the bundle](#whats-in-the-bundle) · [FAQ](#faq) · [Roadmap](#roadmap-planned--not-yet-shipped) · [License](#license) · [Contribute](#contribute)

---

## Watch it walk

Real walking demos from the team — GIFs inline, full-quality MP4s linked:

| Walking demo 1 | Walking demo 2 |
|:---:|:---:|
| ![rex-robo_dog walking](assets/walking.gif) | ![rex-robo_dog walking 2](assets/walking-2.gif) |

| Walking demo 3 | Walking demo 4 |
|:---:|:---:|
| ![rex-robo_dog walking 3](assets/walking-3.gif) | ![rex-robo_dog walking 4](assets/walking-4.gif) |

🎥 Full-quality videos: [demo 1 (MP4)](assets/walking.mp4) · [demo 2 (MP4)](assets/walking-2.mp4) · [demo 3 (MP4)](assets/walking-3.mp4) · [demo 4 (MP4)](assets/walking-4.mp4)

> 💡 Adding your own demo? Drop an MP4 at `assets/walking-N.mp4` (plus a GIF) and link it here.

---

## Features

| Feature | Description |
|:---|:---|
| 🦾 **12-DOF Actuation** | 3 RC servos per leg (hip, upper, lower) driven by a **PCA9685** I2C PWM driver at `0x40`, 50 Hz, 500–2500 µs pulses |
| 🧠 **Inverse Kinematics** | Linked-leg IK for Spot-Mini-Mini-style quadruped kinematics |
| 🦶 **Bezier Gaits** | Smooth walking gaits generated with Bezier curves |
| 🎮 **Gamepad Control** | PS4/PS5 teleoperation (USB or Bluetooth) via `sensor_msgs/Joy` |
| 🔧 **Servo Calibration** | Per-servo calibration tool with YAML persistence — every build calibrates before it walks |
| 🖥️ **PyBullet Simulation** | Physics simulation + Gym interface (`quad_simulation`) — develop gaits with no hardware |
| 📦 **Dockerized** | ROS2 Humble in Docker on a Raspberry Pi OS host; one compose file to build and run |
| 🔋 **Custom Hardware** | Team-designed expansion board + custom 8×18650 battery board with onboard BMS |
| 🖨️ **Team-built frame** | CAD-designed, 3D-printed frame (v2.2 in test) — see Contributors |

---

## Architecture

```mermaid
flowchart TD
    PAD["🎮 PS4 / PS5 controller<br/>(USB or Bluetooth)"]
    GP["quad_gamepad<br/>publishes /joy"]
    MAIN["quad_main<br/>commander · inverse kinematics<br/>Bezier gait generation"]
    MOT["quad_motors<br/>PCA9685 driver · 0x40<br/>50 Hz PWM · calibration"]
    LEGS["🦿 12 servos<br/>4 legs × hip / upper / lower<br/>DS3218SSG-class RC servos"]
    SIM["quad_simulation<br/>PyBullet + Gym<br/>(same IK, no hardware)"]
    URDF["quad_urdf<br/>zuko.urdf · RViz"]
    SENS["quad_sensors<br/>IMU & foot sensors"]
    OUT["quad_output<br/>LED / NeoPixel feedback"]

    PAD --> GP --> MAIN
    MAIN -->|" /joint_angles<br/>quad_interfaces/JointAngles "| MOT --> LEGS
    MAIN -. gait development .-> SIM
    URDF -. robot description .-> SIM
    SENS -. feedback .-> MAIN
    MAIN -. status lights .-> OUT
```

End-to-end flow: **gamepad → `/joy` → commander + IK + Bezier gaits → `/joint_angles` → PCA9685 (I2C `0x40`) → 12 servos.** The same kinematics run in PyBullet, so you can tune a gait in simulation before risking hardware.

![REX ROS 2 architecture diagram](docs/assets/ros2-architecture.png)

---

## Specs in pictures

![Leg kinematics from the URDF](docs/assets/leg-kinematics.png)

*Side-view leg geometry generated from the actual `zuko.urdf` joint origins: 100 mm lower link, ±45.5 mm hip offset (91 mm track), ≈186 mm wheelbase.*

![Servo PWM specification](docs/assets/servo-pwm.png)

*PCA9685 drive spec from `quad_motors`: I2C address `0x40`, 50 Hz (20 ms frame), 500 µs min / 2500 µs max pulse (DS3218SSG Pro), 12-bit counters — always run the calibration tool before walking.*

![Servo channel map](docs/assets/servo-map.png)

*Joint → PCA9685 PIN map from the calibrated `config/servo_parameters.yaml` (2026-02-01): right-side servos are inverted for mirrored mounting — handled in the calibration profile.*

---

## Build journey

How this robot dog got here — the honest path, in stages:

1. **Spot-Mini-Mini lineage** — simulation, kinematics, Bezier curves and the linked-leg design build on the open-source [spot_mini_mini](https://github.com/OpenQuadruped/spot_mini_mini) project (MIT, © Maurice Rahme).
2. **ROS1 → ROS2 Humble migration** — the stack was ported to ROS2 and containerised with Docker so it runs reproducibly on a Pi.
3. **Pi 3 → Pi 4/5 upgrade** — compute upgraded for smoother control loops and build times.
4. **Team hardware programme** — frame redesigned in CAD, parts 3D-printed and fabricated, custom expansion + 8×18650 BMS boards wired, components sourced and assembled by the team (see [Contributors](#contributors)).
5. **Frame v2.2 in test** — current printed frame under validation; walking demos above are from the real hardware.

---

## Quick start (Raspberry Pi)

> 🧪 **No Pi yet? Simulate first.** The PyBullet simulation (`quad_simulation`) and standalone tests in `scripts/kinematics-simulation/` let you verify IK and gaits on a laptop before buying hardware.

### 1. Install Raspberry Pi OS

Install **Raspberry Pi OS (Bookworm, 64-bit)** and enable I2C:

```bash
sudo raspi-config   # Interfacing Options → I2C → Enable
```

Verify the PCA9685 is detected at `0x40`:

```bash
sudo i2cdetect -y 1
```

### 2. Install Docker

```bash
sudo apt update
curl -fsSL https://get.docker.com | sh
sudo usermod -aG docker $USER   # log out and back in
sudo apt install -y docker-compose-plugin
```

### 3. Clone and build

```bash
git clone --filter=blob:none --sparse https://github.com/sam-black007/rex-robo_dog.git
cd rex-robo_dog && git sparse-checkout set quad_ws scripts docker
docker compose -f docker/docker-compose.yml build
docker compose -f docker/docker-compose.yml run --rm rex-robo_dog-ros2 \
  bash -c "source /opt/ros/humble/setup.bash && cd /workspace/quad_ws && colcon build"
```

### 4. Run

Connect the PCA9685, servos, power, and a PS4/PS5 controller (USB or Bluetooth), then:

```bash
docker compose -f docker/docker-compose.yml run --rm rex-robo_dog-ros2
```

The `docker/run.sh` script sources ROS2, builds the workspace if needed, and launches `quad_main quad_live.launch.py`.

### 5. Servo calibration (required before walking)

```bash
docker compose -f docker/docker-compose.yml run --rm rex-robo_dog-ros2 \
  bash -c "source /opt/ros/humble/setup.bash && cd /workspace/quad_ws/src/quad_motors/quad_motors && ./servo_calibration.py"
```

Calibration results are written to `quad_ws/src/quad_motors/config/servo_parameters.yaml` (persisted on the host).

### Running without Docker

See `quad_ws/dev-notes/ros2-setup.txt` and `ros2-commands.txt` for a native ROS2 Humble setup on desktop or the Pi. No hardware? Start with the PyBullet simulation in `quad_simulation` and the standalone kinematics tests in `scripts/kinematics-simulation/`.

---

## ROS2 workspace

| Package | Purpose |
|:---|:---|
| `quad_main` | Commander, inverse kinematics, Bezier/dingo gaits, joystick interpretation |
| `quad_motors` | Servo control node, PCA9685 driver, calibration tool |
| `quad_gamepad` | Gamepad node publishing `sensor_msgs/Joy` |
| `quad_interfaces` | Custom messages: `JointAngles`, `Outputs` |
| `quad_simulation` | PyBullet physics simulation + Gym environment |
| `quad_urdf` | URDF/Xacro robot description + RViz config |
| `quad_sensors` | IMU & foot-sensor handling |
| `quad_output` | LED / NeoPixel output control |

![Package sizes](docs/assets/package-stats.png)

_Code size per package, counted in this repo (70 Python files in `quad_ws/src`; `quad_interfaces` defines messages only, hence 0 `.py`)._

### Key topics

| Topic | Message type | Description |
|:---|:---|:---|
| `/joy` | `sensor_msgs/Joy` | Gamepad input |
| `/joint_angles` | `quad_interfaces/JointAngles` | Joint angle commands |

### Repository structure

```
rex-robo_dog/
├── assets/                          # Walking demo GIFs + MP4s
├── docker/                          # Dockerfile, compose file, run script
├── quad_ws/
│   ├── dev-notes/                   # ROS2 setup + command notes
│   └── src/                         # 8 ROS2 packages (quad_main … quad_output)
├── scripts/kinematics-simulation/   # Forward/inverse kinematics tests
├── docs/assets/                     # Spec charts (leg kinematics, servo PWM)
├── LICENSE
└── README.md
```

---

## Hardware & BOM

| Component | Specification |
|:---|:---|
| **Computer** | Raspberry Pi 4 (4 GB / 8 GB) or Raspberry Pi 5 |
| **Actuators** | 12× RC servos via PCA9685 I2C PWM driver (`0x40`) — DS3218SSG Pro profile in code |
| **Controller** | PS4/PS5 gamepad (USB or Bluetooth) |
| **Power** | Custom 8×18650 battery board with onboard BMS |
| **Boards** | Custom team-designed expansion board |
| **Frame** | CAD-designed, 3D-printed (Frame v2.2 in test) |

> ⚠️ 18650 packs store real energy: use matched cells, keep the BMS in circuit, and never charge unattended.

### Bill of materials (from this repo — no prices, source what fits your budget)

| Component | Qty | Purpose |
|:---|---:|:---|
| Raspberry Pi 4 (4/8 GB) or Pi 5 | 1 | Onboard ROS2 compute |
| PCA9685 I2C PWM driver (`0x40`) | 1 | Drives all 12 servos |
| DS3218SSG-class RC servos | 12 | Hip abduction + upper/lower leg per corner |
| 18650 cells + BMS board | 8 + 1 | Robot power pack with protection |
| Custom expansion board | 1 | Team-designed wiring/signal board |
| PS4/PS5 gamepad | 1 | Teleoperation via `/joy` |
| Printed frame parts (Frame v2.2) | set | CAD-designed, team-fabricated structure |

---

## Contributors

**rex-robo_dog is a team project** — hardware, electronics and software built together by our robotics team.

<table>
<tr>
<td align="center" width="50%">
<a href="https://github.com/sam-black007"><img src="https://github.com/sam-black007.png" width="96" alt="Sam Joseph Thimothy"></a><br>
<b><a href="https://github.com/sam-black007">Sam Joseph Thimothy</a></b><br>
<b>Hardware · Electronics · Fabrication</b><br>
Hardware Designing (CAD) team · Electronic team<br>
3D Printing & Fabrication · Component Sourcing<br>
<sub>Frame/PCB design work, board bring-up, printed parts, sourcing the BOM and getting rex walking.</sub>
</td>
<td align="center" width="50%">
<img src="https://img.shields.io/badge/VS-2b6cb0?style=for-the-badge&logo=visualstudiocode&logoColor=white" alt="Vimaladhithyan S"><br>
<b>Vimaladhithyan S</b><br>
<b>Core Software Contributor</b><br>
Robotics software · ROS2 packages<br>
<sub>Largest contributor by commits (72) — ROS2 workspace, kinematics and control software.</sub>
</td>
</tr>
</table>

---

## What's in the bundle

| Part | You get |
|:---|:---|
| 🐕 **Robot software** | 8 ROS2 packages — commander, IK, Bezier gaits, gamepad, motors, sensors |
| 🦿 **Simulation** | PyBullet + Gym environment and standalone kinematics tests (no hardware needed) |
| 📐 **Robot description** | `zuko.urdf` in `quad_simulation` + `quad_urdf` packages, RViz-ready |
| 🐳 **Deployment** | ROS2 Humble Docker image + compose for Pi 4/5 (`docker/`) |
| 🔧 **Calibration** | Servo calibration tool with YAML persistence |
| 🎬 **Media** | 4 walking-demo GIFs + MP4s in `assets/` |
| 📄 **Docs** | Docker README, dev-notes, this flagship README |

---

## FAQ

**Do I need the physical robot to run this?**
No. `quad_simulation` (PyBullet + Gym) and `scripts/kinematics-simulation/` run the same kinematics with no hardware. You only need the Pi + PCA9685 + servos for the real dog.

**Why calibrate servos?**
No two servos share identical pulse ranges. The calibration tool measures each servo and stores limits in `servo_parameters.yaml`; skipping it means crooked legs and a dog that falls over.

**Pi 4 or Pi 5?**
Both are supported (Docker image targets Pi OS Bookworm ARM64). Pi 5 has more headroom; Pi 4 works.

**Is this a from-scratch design?**
The kinematics, simulation and gait approach build on the open-source **Spot-Mini-Mini / SpotMicroAI** lineage (credited below); the frame revision, electronics, printing and sourcing are this team's work (see Contributors).

**Safety first?**
Treat the 8×18650 pack with respect — matched cells, BMS always connected, charge supervised. Keep fingers clear of linkages while servos are powered.

---

## Roadmap (planned — not yet shipped)

- [ ] Frame v2.2 replication pack: final CAD, print settings and full BOM with sourcing notes
- [ ] IMU + foot-sensor fusion in the gait loop (`quad_sensors` is present; closed-loop balance is future work)
- [ ] Simulation-to-hardware gait parity tests (same trajectory, sim vs real)
- [ ] Battery telemetry from the BMS board into ROS2 topics

_Status today: Frame v2.2 in test — planned items above are **not** implemented yet._

---

## License

MIT — see [LICENSE](LICENSE). Copyright holders: Maurice Rahme (2020, upstream), MrTheMech (2026, upstream) and Sam Joseph Thimothy (2026, this team's contributions).

The simulation, kinematics, Bezier curves and machine learning are largely based on **[spot_mini_mini](https://github.com/OpenQuadruped/spot_mini_mini)** (MIT, © 2020 Maurice Rahme), in turn based on [SpotMicroAI](https://spotmicroai.readthedocs.io/en/latest/). Frame/leg-linkage design was inspired by [Baris Alp's Kangel robot dog](https://grabcad.com/library/diy-quadruped-robot-1).

---

## Communities

- **SpotMicroAI Discord:** https://discord.gg/m5fsENhT
- **Quadrupedalism:** https://quadrupedalism.com/

---

**rex-robo_dog** — a 12-DOF quadruped robot dog. ROS2 Humble in Docker on a Raspberry Pi 4/5 (upgraded from Pi 3, migrated from ROS1). A joint hardware & software team project. 🐕

---

## Contribute

Building your own? We'd love to see it:

1. **Simulate first** — run `quad_simulation` and the kinematics tests; gait bugs are cheaper in PyBullet than in PLA.
2. **Open an issue** using the templates (board, servo and calibration details help enormously for hardware bugs).
3. **Print, wire, walk, share** — replication photos and demo clips are the best contributions this project can get.

---

⭐ **Star this repo** if rex inspired your build — and credit the upstream [spot_mini_mini](https://github.com/OpenQuadruped/spot_mini_mini) project that made it possible.
