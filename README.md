# 2-DOF Planar Robotic Manipulator

**Bahçeşehir University | Mechatronics Engineering Project | 2026–2027**

## Project Overview
![2-DOF Robotic Manipulator](Robot_Arm_CAD.png)
A two-degree-of-freedom planar robotic manipulator project combining mechanical design, structural analysis, power electronics, system dynamics and control engineering.

## Phase 1 – Mechanical Design

- SolidWorks CAD modeling
- Two-link planar manipulator
- Total reach: 700 mm
- Aluminum 6063-T4 structural components
- Finite element analysis and displacement evaluation

## Phase 2 – Power Electronics

### DC Motor and Buck-Boost Converter

Design and simulation of an inverting buck-boost converter integrated with a DC motor armature model.

![Circuit Schematic](01_Motor_Converter_Schematic.png)

### Output Voltage Response

![Output Voltage](02_Output_Voltage.png)

### Inductor Current Analysis

![Inductor Current](03_Inductor_Current.png)

### Current Protection

Current protection circuit design and transient response analysis.

![Protected Motor Current](04_Protected_Motor_Current.png)

### Output Voltage with Current Protection

![Protected Output Voltage](05_Protected_Output_Voltage.png)

All electrical results are based on LTspice simulations.

## Phase 3 – Modeling and Control Systems

Currently in development using MATLAB/Simulink.

- Forward and inverse kinematics
- Nonlinear system dynamics
- Cascaded control architecture
- Inner-loop PI current control
- Outer-loop PID position control
- End-effector trajectory tracking

## Tools and Technologies

- SolidWorks
- LTspice
- MATLAB/Simulink
- Power Electronics
- Control Systems
- Robotics

## Project Status

| Phase | Status |
|---|---|
| Mechanical Design and Structural Analysis | Completed |
| Power Electronics Simulation | Completed |
| Modeling and Control Systems | In Progress |

The documented results are based on design and simulation studies, not physical prototype validation.
