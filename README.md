# 5-DOF Arduino Robotic Arm & Fusion 360 CAD Assembly
A 5-degree-of-freedom (5-DOF) servo-driven robotic arm modeled and kinematically simulated in Autodesk Fusion 360, paired with custom C++ trajectory control in the Arduino IDE.

![5-DOF Robotic Arm CAD Render](<./Adeept_5-DOF_Arm_2026-Dec-25_09-52-25PM-000_CustomizedView24900203822 (1).png>)
 

## Project Overview
    •    Mechanical Design & Kinematics: Modeled as a multi-component assembly (01_Pedestal_Base, 02_Electronics, 03_Arm_Links, 04_Wrist_Gripper_Ball, 05_Cable_Harness) with constrained Revolute Joints (J1_BaseYaw through J5_Gripper) and a geared motion link (MotionLink_GripperGears) to simulate realistic range of motion and prevent mechanical interference.
    •    Embedded Control: Controlled via an ATmega328P (Arduino Uno-compatible) driver board running custom C++ routines with incremental for-loop velocity smoothing for repeatable pick-and-place trajectories.
    •    Hardware Stack:
    ◦    Microcontroller: Adeept Arm Drive Board (Arduino Uno R3 architecture) + OLED telemetry display
    ◦    Actuators: 5x Micro Servos + 1x Gripper Servo (calibrated to 90° mechanical neutral)
    ◦    Power: Dual 18650 Protected Li-ion cells (7.4V nominal)
    ◦    Tools & Software: Autodesk Fusion 360, Arduino IDE (C++), Git/GitHub
Repository Contents
    •    Adeept 5-DOF Arm.step — Universal 3D CAD assembly file exported from Autodesk Fusion 360.
    •    Adeept_5-DOF_Arm_Render.png — High-resolution isometric render of the full assembly.
    •    /src (In Progress) — Custom C++ pick-and-place and servo calibration sketches.
Engineering Roadmap
    •    [x] Build multi-link 3D CAD assembly with Revolute Joints and Contact Sets in Fusion 360
    •    [x] Export universal .STEP file and portfolio render
    •    [ ] Calibrate all 6 physical servos to 90° midpoint prior to frame assembly
    •    [ ] Assemble physical acrylic linkages, bearings, and cable harness
    •    [ ] Program custom smooth-trajectory C++ pick-and-place routines
