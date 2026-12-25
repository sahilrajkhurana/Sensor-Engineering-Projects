# Sensor Engineering Projects

<div align="center">

### Sensor Interfacing · Analog Electronics · Signal Processing

**From physical phenomena to measurable electronic signals.**

![Institution](https://img.shields.io/badge/Institution-IIT_Madras-A51C30?style=flat-square)
![Domain](https://img.shields.io/badge/Domain-Electronic_Systems-0891B2?style=flat-square)
![Projects](https://img.shields.io/badge/Projects-04-238636?style=flat-square)
![LTspice](https://img.shields.io/badge/Simulation-LTspice-blue?style=flat-square)
![Hardware](https://img.shields.io/badge/Hardware-Prototyping-orange?style=flat-square)
![Signal Processing](https://img.shields.io/badge/Signal-Processing-6366F1?style=flat-square)

</div>

---

## Quick Navigation

[Overview](#project-overview) |
[Projects](#engineering-projects) |
[Results](#engineering-results) |
[Architecture](#system-architecture) |
[Tools](#tools-and-technologies) |
[Documentation](#technical-documentation) |
[Author](#author)

---

## Project Overview

This repository presents a collection of sensor engineering
projects developed as part of the Sensors Laboratory in
the BS in Electronic Systems programme at IIT Madras.

The projects explore analog circuit design, sensor
interfacing, signal conditioning, data acquisition,
hardware prototyping, and experimental analysis.

The primary focus is on understanding how physical
quantities such as temperature, magnetic fields,
and acceleration can be converted into measurable
electrical signals and processed for practical applications.

---

## Engineering Projects

| No. | Project | Engineering Domain |
|:---:|---|---|
| 01 | [Instrumentation Amplifier](01-Instrumentation-Amplifier/) | Analog Electronics |
| 02 | [NTC Thermistor Temperature Sensor](02-NTC-Thermistor-Temperature-Sensor/) | Thermal Sensing |
| 03 | [Hall Effect Electronic Compass](03-Hall-Effect-Electronic-Compass/) | Magnetic Field Sensing |
| 04 | [Accelerometer-Based Human Activity Recognition](04-Accelerometer-Human-Activity-Recognition/) | Sensor Data Processing |

---

### 01 — Instrumentation Amplifier

Design, simulation, and hardware implementation of a
three-op-amp instrumentation amplifier for differential
signal amplification and common-mode rejection.

**Technical Focus**

- Differential amplifier design
- MCP6004 operational amplifier
- Differential and common-mode gain
- Common-Mode Rejection Ratio (CMRR)
- DC transfer characteristics
- Frequency response analysis
- Experimental hardware validation

**Key Result:** Achieved measured differential gains of
approximately 2.95–2.975 for a theoretical gain of 3.

[Explore Project →](01-Instrumentation-Amplifier/)

---

### 02 — NTC Thermistor Temperature Sensor

Design and implementation of an analog temperature
sensing system using a 10 kΩ Negative Temperature
Coefficient (NTC) thermistor.

**Technical Focus**

- Thermistor characteristics
- Resistance-to-voltage conversion
- Sensor linearization
- Analog signal conditioning
- Temperature measurement
- LTspice circuit simulation
- Hardware experimentation

**Design Specifications:** Temperature range of 30–60°C
with a target output voltage range of 0.1–4.5 V.

[Explore Project →](02-NTC-Thermistor-Temperature-Sensor/)

---

### 03 — Hall Effect Electronic Compass

Development of an electronic compass using two
orthogonally positioned SS49E Hall Effect sensors
for magnetic field measurement and directional sensing.

**Technical Focus**

- Hall Effect sensor interfacing
- Magnetic field measurement
- DC offset compensation
- Small-signal amplification
- Sensor calibration
- Directional angle calculation
- Noise and offset analysis

**Engineering Insight:** The amplifier gain was reduced
from approximately 220 in simulation to 22 in hardware
to improve practical signal stability.

[Explore Project →](03-Hall-Effect-Electronic-Compass/)

---

### 04 — Accelerometer-Based Human Activity Recognition

Analysis of real-world motion data acquired using
a smartphone's built-in three-axis accelerometer.

**Technical Focus**

- MEMS accelerometer characterization
- Three-axis acceleration measurement
- Real-world data acquisition
- Signal preprocessing and smoothing
- Acceleration magnitude calculation
- Peak detection and step counting
- Activity pattern analysis

**Activities Investigated**

- Stationary condition
- Walking on a flat surface
- Stair ascent
- Stair descent

**Data Acquisition:** Approximately 407–411 Hz
sampling rate using Phyphox.

[Explore Project →](04-Accelerometer-Human-Activity-Recognition/)

---

## Engineering Results

| Parameter | Result | Category |
|---|---|---|
| Instrumentation amplifier gain | 3 V/V | Design target |
| Instrumentation amplifier gain | 2.95–2.975 V/V | Hardware measurement |
| Temperature sensing range | 30–60°C | Design target |
| Temperature sensor output | 0.1–4.5 V | Design target |
| Hall sensor amplifier gain | Approximately 220 V/V | Simulation |
| Hall sensor amplifier gain | Approximately 22 V/V | Hardware configuration |
| Accelerometer sampling rate | 407–411 Hz | Data acquisition |
| Motion conditions investigated | 4 | Experimental analysis |

---

## System Architecture

The following diagram illustrates the general
sensor engineering workflow explored across
the projects in this repository.

```mermaid
flowchart TD
    A[Physical Phenomenon] --> B[Sensor or Input Signal]
    B --> C[Signal Conditioning]
    C --> D[Data Acquisition]
    D --> E[Signal Processing]
    E --> F[Measurement and Analysis]
    F --> G[Engineering Validation]
```

---

## Engineering Workflow

```mermaid
flowchart LR
    A[Theory] --> B[Design]
    B --> C[Simulation]
    C --> D[Implementation]
    D --> E[Testing]
    E --> F[Analysis]
    F --> G[Documentation]
```

The individual projects follow applicable stages
of this engineering workflow, from theoretical
understanding to experimental evaluation.

---

## Tools and Technologies

| Tool / Component | Application |
|---|---|
| LTspice | Analog circuit design and simulation |
| MCP6004 | Operational amplifier circuits |
| SS49E | Magnetic field sensing |
| 10 kΩ NTC Thermistor | Temperature sensing |
| MEMS Accelerometer | Motion data acquisition |
| Phyphox | Smartphone sensor data collection |
| Microsoft Excel | Experimental data analysis |
| ADALM1000 | Laboratory measurement and testing |
| Digital Multimeter | Electrical measurements |
| Breadboard | Hardware prototyping |

---

## Technical Skills Demonstrated

- Analog electronic circuit design
- Sensor characterization and interfacing
- Operational amplifier circuit design
- Signal conditioning and amplification
- Circuit simulation and analysis
- Hardware prototyping and debugging
- Experimental measurement techniques
- Data acquisition and preprocessing
- Signal processing and peak detection
- Technical documentation

---

## Repository Structure

```text
Sensor-Engineering-Projects/
│
├── 01-Instrumentation-Amplifier/
│   ├── Circuit simulation files
│   ├── Simulation results
│   ├── Design report
│   └── README.md
│
├── 02-NTC-Thermistor-Temperature-Sensor/
│   ├── Circuit simulation files
│   ├── Design report
│   └── README.md
│
├── 03-Hall-Effect-Electronic-Compass/
│   ├── Circuit simulation files
│   ├── Design report
│   └── README.md
│
├── 04-Accelerometer-Human-Activity-Recognition/
│   ├── Algorithm documentation
│   ├── Experimental report
│   └── README.md
│
└── README.md
```

---

## Technical Documentation

Detailed mathematical derivations, circuit designs,
simulation results, experimental observations, and
hardware photographs are documented in the project reports.

| Project | Technical Report |
|---|---|
| Instrumentation Amplifier | [View Report](01-Instrumentation-Amplifier/Instrumentation-Amplifier-Design-Report.pdf) |
| NTC Thermistor | [View Report](02-NTC-Thermistor-Temperature-Sensor/NTC-Thermistor-Design-Report.pdf) |
| Electronic Compass | [View Report](03-Hall-Effect-Electronic-Compass/Electronic-Compass-Design-Report.pdf) |
| Human Activity Recognition | [View Report](04-Accelerometer-Human-Activity-Recognition/Human-Activity-Recognition-Report.pdf) |
| Activity Recognition Algorithm | [View Code Documentation](04-Accelerometer-Human-Activity-Recognition/Activity-Recognition-Code.pdf) |

---

## Potential Applications

- Industrial instrumentation
- Environmental monitoring
- Embedded sensor systems
- Biomedical instrumentation
- Electronic navigation
- Wearable electronics
- Motion tracking
- Internet of Things (IoT)

---

## Future Improvements

- Microcontroller-based sensor integration
- Real-time sensor data acquisition
- Digital calibration and filtering
- PCB-based hardware implementation
- Automated experimental data analysis
- Real-time activity classification

---

## Author

**Sahil Raj**

BS in Electronic Systems  
Indian Institute of Technology Madras

Research and technical interests:

Analog Electronics · Embedded Systems · Sensor Engineering
· Hardware Design · Signal Processing

[GitHub Profile](https://github.com/sahilrajkhurana)

---

## Academic Acknowledgement

These projects were developed as part of the Sensors
Laboratory coursework in the BS in Electronic Systems
programme at IIT Madras.

This repository documents academic engineering work,
practical experimentation, and technical learning.

---

<div align="center">

**Design · Simulate · Implement · Validate**

*Exploring electronics through practical engineering.*

</div>
