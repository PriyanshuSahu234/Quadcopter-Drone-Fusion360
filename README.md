# Quadcopter Drone with Tilting Shaft Mechanism
### IIT Mandi Summer Internship Project | June – July 2025

A plus-shaped quadcopter drone featuring a novel tilting shaft mechanism 
designed to decouple rotational and translational motion for improved 
thrust vectoring and maneuverability.

Designed under the guidance of **Mr. Pushkar Kumar**,  
Center of Artificial Intelligence and Robotics (C.A.I.R), IIT Mandi.

---

## Demo

![Drone Full Render](images/drone_full_render.png)

---

## Project Overview

Traditional quadcopters control flight by varying motor speeds, which 
couples rotational and translational motion. This design integrates a 
**tilting shaft mechanism** on each arm, allowing motors to physically 
tilt and redirect thrust — enabling independent control of rotation 
and translation.

---

## Key Features

- **Plus-shaped (+) frame** for mechanical simplicity and stable hover
- **Tilting shaft mechanism** with servo actuation for thrust vectoring
- **Structural and modal analysis** validated in Fusion 360
- **IMU damping system** using elastomeric isolation for clean sensor data
- **Modular central hub** housing all electronics with optimized weight distribution

---

## Tilting Shaft Mechanism

![Tilting Shaft](images/tilting_shaft_mechanism.png)

The mechanism is integrated into each arm and allows the motor to 
pivot about a horizontal axis. Key components:

- **Servo Motors** — centrally placed to actuate tilt motion
- **Bearing Assemblies** — ensure smooth rotation with minimal friction
- **Custom Linkages and Mounts** — transfer tilt motion reliably without backlash

---

## Electronics & Components

| Component | Purpose |
|---|---|
| STM32F4 Nucleo | Main flight controller |
| Raspberry Pi 5 | High-level processing |
| ICM20948 IMU | Inertial measurement with custom damping |
| PX4 Flow | Optical flow for position estimation |
| FSFX-NO1-30 | Wind sensor for flight control |
| FS-IA6B | RC receiver for remote control input |
| Buck Converters | Power regulation |

---

## Structural Analysis

All critical components were validated using Fusion 360 simulation tools.

### Material
- **Polystyrene** (properties similar to PLA)
- Young's Modulus: 3200 MPa
- Yield Strength: 43.40 MPa

### Static Analysis Results

![Safety Factor](images/safety_factor_analysis.png)
*Safety Factor — Min: 0.00, Max: 8.00*

![Von Mises Stress](images/von_mises_stress.png)
*Von Mises Stress — Max: 0.521 MPa (well below yield strength)*

![Displacement](images/displacement_analysis.png)
*Total Displacement — Max: 0.001 mm (negligible deformation)*

### Modal Analysis
- First natural frequency confirmed above motor/servo vibration range
- Low risk of resonance
- IMU placement structurally stable under dynamic conditions

---

## Design Tools

| Tool | Purpose |
|---|---|
| Fusion 360 | 3D modeling, assembly, simulation |
| MATLAB | Kinematic modeling (RR & RRR manipulators) |
| ANSYS/Fusion Sim | Structural and modal analysis |

---

## Kinematics Work (Part of Same Internship)

As part of this internship, forward and inverse kinematic models of 
**RR and RRR planar manipulators** were developed using MATLAB and 
the **Denavit–Hartenberg (DH) convention** — including transformation 
matrices, end-effector path tracing, and workspace visualization.

---

## Folder Structure
├── fusion360/ # Fusion 360 design files (.f3d)
├── stl/ # 3D printable STL files
├── step/ # STEP files for CAD interchange
├── images/ # Renders and analysis screenshots
└── demo/ # Animation and simulation videos


---

## Internship Details

- **Institution:** IIT Mandi, Himachal Pradesh
- **Lab:** Center of Artificial Intelligence and Robotics (C.A.I.R)
- **Mentor:** Mr. Pushkar Kumar
- **Duration:** 6th June 2025 – 21st July 2025
- **Full report available upon request**
