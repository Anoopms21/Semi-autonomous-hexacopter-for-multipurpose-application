
# Semi-Autonomous Hexacopter for Multipurpose Application

<p align="center">
  <img src="hexacopter.png" alt="Semi-Autonomous Hexacopter CAD Model" width="750">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/SOLIDWORKS-CAD-red?style=for-the-badge">
  <img src="https://img.shields.io/badge/ANSYS-FEA-orange?style=for-the-badge">
  <img src="https://img.shields.io/badge/Pixhawk-Flight_Control-blue?style=for-the-badge">
  <img src="https://img.shields.io/badge/Mission_Planner-UAV-green?style=for-the-badge">
  <img src="https://img.shields.io/badge/Status-Completed-success?style=for-the-badge">
</p>

<p align="center">
  <a href="main%20final.pdf"><b>Project Report</b></a> •
  <a href="major%20project.pptx"><b>Presentation</b></a> •
  <a href="paper%20publication.pdf"><b>Research Paper</b></a>
</p>

---

## Overview

This project focuses on the design, structural analysis, fabrication, and development of a **semi-autonomous hexacopter UAV** intended for multiple civilian and agricultural applications.

Developed as part of my undergraduate final-year project in Aeronautical Engineering, the project combined mechanical design, finite element analysis, manufacturing, propulsion system selection, flight control, and hardware integration to develop a functional UAV prototype.

The primary objective was to develop a single UAV platform capable of supporting multiple mission requirements rather than relying on separate application-specific drones.

---

## Table of Contents

- [Project Information](#project-information)
- [Project Objectives](#project-objectives)
- [Mechanical Design](#mechanical-design)
- [Structural Analysis](#structural-analysis)
- [System Architecture](#system-architecture)
- [Manufacturing and Assembly](#manufacturing-and-assembly)
- [Technical Specifications](#technical-specifications)
- [Results and Achievements](#results-and-achievements)
- [Tools and Technologies](#tools-and-technologies)
- [Future Improvements](#future-improvements)
- [Project Documentation](#project-documentation)
- [Project Team](#project-team)
- [Contact](#contact)

---

## Project Information

| Parameter | Details |
|---|---|
| Project | Semi-Autonomous Hexacopter for Multipurpose Application |
| Institution | Acharya Institute of Technology, Bengaluru |
| Department | Aeronautical Engineering |
| Degree | B.E. Aeronautical Engineering |
| Academic Year | 2022–2023 |
| Project Type | Undergraduate Final-Year Capstone |
| Team Size | 4 Members |
| Project Guide | Dr. Swetha S |
| Configuration | Six-Rotor UAV |
| Project Status | Prototype Manufactured |

---

## Project Objectives

- Design and develop a multipurpose hexacopter UAV.
- Develop a lightweight and structurally efficient airframe.
- Perform structural analysis using finite element methods.
- Evaluate thrust-to-weight ratio, payload capacity, and flight endurance.
- Integrate propulsion, flight control, and electrical subsystems.
- Fabricate and assemble a functional physical prototype.
- Support agricultural spraying, aerial imaging, and package delivery applications.


---

## Mechanical Design

The hexacopter was developed using a six-arm configuration with a central structural assembly supporting the propulsion system, flight electronics, landing gear, and mission-specific payloads.

<p align="center">
  <img src="hexacopter.png" alt="Hexacopter Mechanical Design" width="650">
</p>

<p align="center">
  <i>Isometric CAD representation of the hexacopter assembly</i>
</p>

### Design Considerations

- Symmetrical six-arm airframe configuration
- Structural weight reduction
- Centralized electronics packaging
- Motor mounting and component interfaces
- Payload accommodation
- Landing gear integration
- Manufacturability and assembly

### CAD Development

- 3D component and assembly modeling
- Airframe and motor arm design
- Central mounting plate development
- Landing gear design
- Component packaging and integration
- 2D manufacturing drawings

---

## Structural Analysis

Finite Element Analysis (FEA) was performed using **ANSYS Workbench 2022 R2** to investigate the structural behavior of the hexacopter airframe.

### Analysis Scope

- CAD geometry preparation
- Finite element mesh generation
- Tetrahedral element discretization
- Mesh quality evaluation
- Structural stress analysis
- Airframe structural assessment

The analysis supported the evaluation of the airframe design before physical fabrication.

Detailed CAD models, mesh visualizations, and structural analysis documentation are available in the project report and presentation.

[View Structural Analysis Documentation](main%20final.pdf#page=17)

---

## System Architecture

The hexacopter integrates mechanical, electrical, propulsion, and flight control subsystems into a single UAV platform.

| Subsystem | Components |
|---|---|
| Airframe | Central mounting plates, six motor arms, landing gear |
| Propulsion | Six brushless DC motors and propellers |
| Flight Control | Pixhawk 2.4.8 |
| Motor Control | Electronic Speed Controllers (ESCs) |
| Power Supply | Lithium Polymer (LiPo) battery |
| Power Distribution | Power Distribution Board (PDB) |
| Communication | Radio transmitter and receiver |
| Ground Control | Mission Planner |
| Agricultural Payload | Liquid tank, pump, and spray nozzles |
| Imaging Application | Camera system |

### Working Principle

The flight controller processes commands received from the radio transmitter and regulates individual motor speeds through the electronic speed controllers.

Differential motor speeds enable the four fundamental flight movements:

- Throttle
- Roll
- Pitch
- Yaw

Mission Planner provides the ground control interface for flight controller configuration, sensor calibration, and mission planning.

---

## Manufacturing and Assembly

The project progressed from digital CAD development to physical prototype manufacturing and assembly.

### Manufacturing Processes

| Process | Application |
|---|---|
| Laser Cutting | Central aluminum mounting plates |
| Lathe Machining | Motor arm fabrication |
| Mechanical Assembly | Airframe and structural components |
| Fastener Assembly | Structural and component mounting |
| Electrical Integration | Motors, ESCs, battery, and flight controller |
| System Configuration | Flight controller and sensor calibration |

The manufacturing documentation includes a central aluminum mounting plate with a thickness of **1.5 mm** and overall dimensions of approximately **320 × 277.13 mm**.

The fabrication process provided practical experience in translating CAD designs and engineering drawings into physical hardware.

Manufacturing photographs and prototype images are included in the project presentation.

[View Manufacturing and Prototype Documentation](major%20project.pptx)

---

## Technical Specifications

| Parameter | Specification |
|---|---|
| UAV Configuration | Hexacopter |
| Number of Rotors | 6 |
| Motor Type | Brushless DC Motor |
| Flight Controller | Pixhawk 2.4.8 |
| Battery Type | Lithium Polymer |
| Flight Control Software | Mission Planner |
| Central Plate Thickness | 1.5 mm |
| Central Plate Dimensions | 320 × 277.13 mm |
| Reported Flight Endurance | Approximately 8 minutes |
| Reported Spray Tank Capacity | 2 liters |
| Spray Nozzles | 2 |
| Operation | Semi-Autonomous |

---

## Results and Achievements

| Achievement | Result |
|---|---|
| Mechanical Design | Complete 3D hexacopter assembly |
| Structural Analysis | Airframe meshing and stress analysis |
| Manufacturing | Physical prototype fabricated and assembled |
| Propulsion Integration | Six-motor configuration |
| Flight Endurance | Approximately 8 minutes, as reported |
| Agricultural Tank Capacity | 2 liters, as reported |
| Technical Documentation | Project report, presentation, and research paper |

The project demonstrated the development of a multipurpose UAV from conceptual design through structural simulation, manufacturing, and physical prototype integration.

The platform was developed to support three primary applications:

- **Agriculture:** Pesticide and fertilizer spraying.
- **Aerial Imaging:** Photography and crop monitoring.
- **Logistics:** Small-package transportation.

---

## Tools and Technologies

| Category | Tools and Technologies |
|---|---|
| Mechanical Design | SOLIDWORKS |
| Engineering Drawings | AutoCAD |
| Structural Simulation | ANSYS Workbench |
| Flight Controller | Pixhawk 2.4.8 |
| Ground Control Software | Mission Planner |
| Manufacturing | Laser Cutting, Lathe Machining |
| Engineering Methods | FEA, Component Selection, Prototyping |
| Hardware Integration | BLDC Motors, ESCs, LiPo Batteries |

---

## Future Improvements

- GPS-based autonomous waypoint navigation
- Automated takeoff and landing
- Obstacle detection and collision avoidance
- Return-to-home functionality
- Improved flight endurance
- Payload and structural weight optimization
- Advanced agricultural monitoring
- Crop health and disease detection
- Improved aerial imaging capabilities

---

## Project Documentation

| Document | Description | Link |
|---|---|---|
| Final Project Report | Detailed methodology, design, analysis, components, and results | [View Report](main%20final.pdf) |
| Project Presentation | CAD models, structural analysis, manufacturing, and prototype photographs | [View Presentation](major%20project.pptx) |
| Research Paper | Technical research paper covering the UAV development | [View Paper](paper%20publication.pdf) |
| CAD Model Image | Isometric representation of the hexacopter assembly | [View Image](hexacopter.png) |

---

## Project Team

This project was completed as a collaborative undergraduate engineering capstone.

| Team Members |
|---|
| Anoop M S |
| Manish Patel |
| Naveen B M |
| Vishal |

**Project Guide:** Dr. Swetha S

Department of Aeronautical Engineering  
Acharya Institute of Technology, Bengaluru, India

---

## Contact

**Anoop Subramanya**  
Mechanical Engineer | M.S. Mechanical Engineering  
University of Colorado Boulder

- **LinkedIn:** [linkedin.com/in/anoopsubramanya](https://www.linkedin.com/in/anoopsubramanya/)
- **Email:** [anoopms2001@gmail.com](mailto:anoopms2001@gmail.com)

---

<p align="center">
  <i>Designed, analyzed, manufactured, and developed through collaborative engineering.</i>
</p>
