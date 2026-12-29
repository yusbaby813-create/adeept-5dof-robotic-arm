# 5-DOF Arduino Robotic Arm & Fusion 360 CAD Assembly

A 5-degree-of-freedom (5-DOF) servo-driven robotic arm modeled and kinematically simulated in Autodesk Fusion, upgraded with a custom 3D-printed gripper and ultrasonic object detection, and paired with custom C++ trajectory control in the Arduino IDE.

![5-DOF Robotic Arm CAD Render](./Adeept-5DOF-ArmSensor.png)

## Project Overview
* **Mechanical Design & Kinematics:** Modeled as a multi-component assembly (`01_Pedestal_Base`, `02_Electronics`, `03_Arm_Links`, `04_Wrist_Gripper_Ball`, `05_Cable_Harness`) with constrained Revolute Joints (`J1_BaseYaw` through `J5_Gripper`) and a geared motion link (`MotionLink_GripperGears`) to simulate realistic range of motion and prevent mechanical interference.
* **Embedded Control:** Controlled via an ATmega328P (Arduino Uno-compatible) driver board running custom C++ routines with incremental for-loop velocity smoothing for repeatable pick-and-place trajectories.
* **Hardware Stack:**
  * **Microcontroller:** Adeept Arm Drive Board (Arduino Uno R3 architecture) + OLED telemetry display
  * **Actuators:** 5x Micro Servos + 1x Gripper Servo (calibrated to 90° mechanical neutral)
  * **Sensors:** ELEGOO HC-SR04 Ultrasonic Distance Sensor
  * **Power:** Dual 18650 Protected Li-ion cells (7.4V nominal)
  * **Tools & Software:** Autodesk Fusion, Bambu Studio (Bambu Lab A1 Mini), Arduino IDE (C++), Git/GitHub

## Custom Hardware Upgrades: Gripper & Ultrasonic Object Detection
To enable autonomous object detection and automated grasping, I designed and integrated a custom **HC-SR04 Ultrasonic Sensor Mount** (`HCSR04_Sensor_Mount`) alongside a custom wide-jaw gripper (`Claw_Jaw_Left` / `Claw_Jaw_Right`) in Autodesk Fusion.

* **Stationary Wrist Mounting:** Anchored the L-bracket directly onto the stationary wrist housing (`Link4_GripperBody`) rather than the moving jaws. This eliminates wire fatigue on the 4-pin DuPont jumper harness and keeps distance readings steady during jaw actuation.
* **Custom Tolerance & Clearance:** Modeled `16.4 mm` transducer cutouts (`26.0 mm` center-to-center spacing) for a snug press-fit in PLA, reinforced with `2 mm` side gussets and a bottom slot for header-pin clearance.
* **Fasteners & Print Specs:** Designed with `3.2 mm` through-holes for M3 socket head cap screws and nuts, exported as `HCSR04_Sensor_Mount.3mf` for 3D printing in PLA (`0.20 mm` layer height) on a Bambu Lab A1 Mini.
* **Collision-Verified:** Drive-tested through full open/close jaw kinematics and wrist roll in Fusion to verify zero mechanical interference.

## Repository Contents
* `Adeept-5DOF-Arm-Sensor.png` — High-resolution isometric render of the upgraded assembly with the custom gripper and HC-SR04 sensor mount.
* `Adeept 5-DOF Arm.step` — Universal 3D CAD assembly file exported from Autodesk Fusion.
* `Adeept 5-DOF Arm.f3d` — Native Autodesk Fusion archive file containing the full parametric timeline and joints.
* `HCSR04_Sensor_Mount.3mf` — Ready-to-slice 3D print mesh for the custom ultrasonic sensor bracket.
* `/src` *(In Progress)* — Custom C++ pick-and-place, servo calibration, and ultrasonic distance-trigger sketches.

## Engineering Roadmap
* [x] Build multi-link 3D CAD assembly with Revolute Joints and Contact Sets in Fusion
* [x] Design custom wide-jaw gripper and `HCSR04_Sensor_Mount` bracket with drive-tested clearance
* [x] Export universal `.STEP`, native `.F3D`, printable `.3MF`, and portfolio render
* [ ] 3D print custom gripper and HC-SR04 sensor mount in PLA on Bambu Lab A1 Mini
* [ ] Calibrate all 6 physical servos to 90° midpoint prior to frame assembly
* [ ] Assemble physical acrylic linkages, bearings, custom end-effector, and cable harness
* [ ] Program custom smooth-trajectory C++ pick-and-place and ultrasonic auto-open routines
