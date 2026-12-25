# Three-Op-Amp Instrumentation Amplifier

<div align="center">

### Analog Electronics · Differential Amplification · Experimental Validation

**Design, simulation, and practical implementation of a precision differential amplifier.**

![Institution](https://img.shields.io/badge/Institution-IIT_Madras-A51C30?style=flat-square)
![Domain](https://img.shields.io/badge/Domain-Analog_Electronics-0891B2?style=flat-square)
![Simulation](https://img.shields.io/badge/Simulation-LTspice-blue?style=flat-square)
![OpAmp](https://img.shields.io/badge/Op--Amp-MCP6004-orange?style=flat-square)
![Hardware](https://img.shields.io/badge/Hardware-Implemented-238636?style=flat-square)

</div>

---

## Quick Navigation

[Overview](#project-overview) |
[Architecture](#system-architecture) |
[Design](#circuit-design) |
[Theory](#mathematical-modelling) |
[Simulation](#simulation-results) |
[Hardware](#hardware-implementation) |
[Results](#experimental-results) |
[Documentation](#project-documentation)

---

## Project Overview

This project presents the design, simulation, and hardware
implementation of a three-op-amp instrumentation amplifier
for differential signal amplification and common-mode
signal rejection.

The amplifier was implemented using the MCP6004 operational
amplifier and evaluated through LTspice simulations and
practical hardware experiments.

The project explores differential gain, common-mode rejection,
DC transfer characteristics, frequency response, and reference
voltage adjustment.

The primary objective is to understand the relationship
between theoretical circuit behaviour, simulation results,
and practical electronic implementation.

---

## Project Highlights

- Three-op-amp instrumentation amplifier topology.
- Differential gain configurations of 3 and 20.
- Mathematical derivation and component selection.
- LTspice circuit simulation and analysis.
- Physical hardware implementation using MCP6004.
- Experimental measurement of differential gain.
- Common-mode rejection analysis.
- Frequency response characterization.
- Simulation-to-hardware comparison.

---

## System Architecture

```mermaid
flowchart LR
    A[Positive Input] --> C[Input Amplifier A1]
    B[Negative Input] --> D[Input Amplifier A2]
    C --> E[Difference Amplifier A3]
    D --> E
    F[Reference Voltage] --> E
    E --> G[Output Voltage]
```

The instrumentation amplifier consists of two main stages:

### Input Stage

Two non-inverting operational amplifiers provide high
input impedance and differential signal amplification.

### Output Stage

A difference amplifier extracts the differential signal
while suppressing signals common to both inputs.

---

## Circuit Design

### Design Specifications

| Parameter | Specification |
|---|---|
| Amplifier topology | Three-op-amp instrumentation amplifier |
| Operational amplifier | MCP6004 |
| Initial differential gain | 3 V/V |
| Modified differential gain | 20 V/V |
| Standard resistance | 10 kΩ |
| Initial gain-setting resistance | 10 kΩ |
| Reference voltage | 0 V and 2.5 V |
| Simulation software | LTspice |
| Hardware implementation | Breadboard |

---

## Mathematical Modelling

### Differential Input Voltage

$$
V_d = V_{IN+} - V_{IN-}
$$

### Differential Gain

For a unity-gain difference amplifier stage:

$$
A_d = 1 + \frac{2R}{R_G}
$$

Where:

- $A_d$ is the differential voltage gain.
- $R$ is the feedback resistance.
- $R_G$ is the gain-setting resistance.

### Output Voltage

For the corresponding output polarity:

$$
V_{out} = A_d(V_{IN+}-V_{IN-})+V_{REF}
$$

### Gain Configuration 1

For a required differential gain of 3:

$$
3 = 1 + \frac{2(10000)}{R_G}
$$

Therefore:

$$
R_G = 10\,k\Omega
$$

### Gain Configuration 2

For a required differential gain of 20:

$$
20 = 1 + \frac{2(10000)}{R_G}
$$

Therefore:

$$
R_G = \frac{20000}{19}
$$

$$
R_G \approx 1.053\,k\Omega
$$

### Common-Mode Gain

$$
A_c = \frac{\Delta V_{out}}{\Delta V_{CM}}
$$

### Common-Mode Rejection Ratio

$$
CMRR = \left|\frac{A_d}{A_c}\right|
$$

Expressed in decibels:

$$
CMRR_{dB} = 20\log_{10}
\left|\frac{A_d}{A_c}\right|
$$

A higher CMRR indicates better suppression of
signals common to both amplifier inputs.

---

## Simulation Results

The instrumentation amplifier was simulated using LTspice
to investigate its differential gain, output voltage,
DC transfer characteristics, common-mode rejection,
and frequency response.

### Output Voltage Response

<p align="center">
  <img src="Vout.png" width="800" alt="Output Voltage Response">
</p>

<p align="center">
  <em>Figure 1 — Simulated output voltage response of the instrumentation amplifier.</em>
</p>

### Output Response for 200 mV Differential Input

<p align="center">
  <img src="Vout%20when%20vd%3D200mc.png" width="800" alt="Output Response for 200 mV Differential Input">
</p>

<p align="center">
  <em>Figure 2 — Output response for a differential input voltage of 200 mV.</em>
</p>

For a differential input voltage of 200 mV and
a theoretical gain of 3:

$$
V_{out} = 3 \times 0.2
$$

$$
V_{out} = 0.6\,V
$$

The simulated output was approximately 600 mV,
consistent with the theoretical calculation.

### DC Transfer Characteristics

<p align="center">
  <img src="Dc%20transfer%20charatersitsi.png" width="800" alt="DC Transfer Characteristics">
</p>

<p align="center">
  <em>Figure 3 — DC transfer characteristics of the instrumentation amplifier.</em>
</p>

The DC transfer characteristic illustrates the relationship
between differential input voltage and output voltage.

### Differential Gain Analysis

<p align="center">
  <img src="Gain.png" width="800" alt="Differential Gain Analysis">
</p>

<p align="center">
  <em>Figure 4 — Differential voltage gain analysis.</em>
</p>

### Common-Mode Rejection Analysis

<p align="center">
  <img src="CMRR-Analysis.png" width="800" alt="Common Mode Rejection Analysis">
</p>

<p align="center">
  <em>Figure 5 — Common-mode rejection analysis.</em>
</p>

### Frequency Response

<p align="center">
  <img src="freq.png" width="800" alt="Frequency Response">
</p>

<p align="center">
  <em>Figure 6 — Frequency-dependent behaviour of the instrumentation amplifier.</em>
</p>

Frequency response analysis was performed to investigate
the variation of amplifier gain with input signal frequency.

### Internal Amplifier Stage Outputs

<p align="center">
  <img src="Vo1%20%26%20Vo2.png" width="800" alt="Internal Amplifier Stage Outputs">
</p>

<p align="center">
  <em>Figure 7 — Output responses of the internal amplifier stages.</em>
</p>

The internal stage outputs illustrate the operation of
the input amplifiers before differential signal extraction
at the final output stage.

---

## Hardware Implementation

The instrumentation amplifier was physically implemented
on a breadboard using the MCP6004 operational amplifier.

The hardware implementation involved assembling the
individual amplifier stages, configuring the resistor
network, and performing experimental voltage measurements.

This development stage provided practical experience
in translating mathematical circuit models and simulation
results into a functional electronic system.

### Components and Equipment

| Component | Application |
|---|---|
| MCP6004 | Operational amplification |
| 10 kΩ resistors | Feedback and difference amplifier network |
| Gain-setting resistor | Differential gain adjustment |
| Potentiometer | Input voltage adjustment |
| Breadboard | Circuit prototyping |
| DC power supply | Circuit power |
| Digital multimeter | Experimental voltage measurement |

Hardware photographs and experimental setups are
available in the complete technical report.

[View Hardware Implementation and Design Report](Instrumentation-Amplifier-Design-Report.pdf)

---

## Experimental Results

### Configuration 1 — Differential Gain of 3

| Differential Input (V) | Measured Output (V) | Measured Gain |
|---:|---:|---:|
| 0.00 | 0.03 | — |
| 0.20 | 0.59 | 2.950 |
| 0.40 | 1.18 | 2.950 |
| 0.60 | 1.78 | 2.970 |
| 0.80 | 2.38 | 2.975 |
| 1.00 | 2.95 | 2.950 |

The measured gain remained close to the theoretical
target of 3 across the tested nonzero differential
input voltage range.

### Configuration 2 — Differential Gain of 20

| Differential Input (V) | Measured Output (V) | Measured Gain |
|---:|---:|---:|
| 0.000 | 0.003 | — |
| 0.050 | 1.020 | 20.40 |
| 0.100 | 2.050 | 20.50 |
| 0.150 | 2.160 | 14.40 |
| 0.200 | 2.250 | 11.25 |

The amplifier achieved gains close to the theoretical
target at smaller differential input voltages.

At higher input voltages, the output deviated from
the ideal linear response, suggesting practical
output swing or internal amplifier limitations.

### Common-Mode Response

| Parameter | Recorded Value |
|---|---|
| Positive input voltage | 1.5 V |
| Negative input voltage | 1.5 V |
| Differential input voltage | 0 V |
| Output voltage | 1.6 mV |

The small recorded output voltage under equal input
conditions demonstrates common-mode signal suppression.

### Reference Voltage Verification

| Parameter | Recorded Value |
|---|---|
| Positive input voltage | 0 V |
| Negative input voltage | 0 V |
| Reference voltage | 2.5 V |
| Output voltage | 2.5 V |

The experiment demonstrates the ability to adjust the
output voltage baseline using an external reference voltage.

---

## Engineering Results Summary

| Performance Parameter | Result |
|---|---|
| Initial theoretical gain | 3 V/V |
| Initial measured gain | 2.95–2.975 V/V |
| Modified theoretical gain | 20 V/V |
| Modified measured gain at low inputs | 20.4–20.5 V/V |
| Simulated output for 200 mV input | Approximately 600 mV |
| Measured output for 200 mV input at gain 3 | 590 mV |
| Recorded common-mode output | 1.6 mV |
| Reference voltage verification | 2.5 V |

---

## Engineering Observations

- Experimental measurements closely followed the
  theoretical gain of 3.

- The higher-gain configuration exhibited a reduced
  usable linear differential input range.

- Nonzero output voltage at zero differential input
  indicated practical circuit offset and nonidealities.

- Common-mode signal suppression was experimentally
  investigated.

- Reference voltage adjustment enabled control of
  the output voltage baseline.

- Practical amplifier performance depends on resistor
  matching, input common-mode range, output swing,
  and operational amplifier limitations.

---

## Engineering Workflow

```mermaid
flowchart TD
    A[Mathematical Modelling] --> B[Circuit Design]
    B --> C[Component Selection]
    C --> D[LTspice Simulation]
    D --> E[Hardware Implementation]
    E --> F[Experimental Measurements]
    F --> G[Performance Analysis]
    G --> H[Engineering Validation]
```

---

## Tools and Technologies

| Tool / Technology | Application |
|---|---|
| LTspice | Circuit design and simulation |
| MCP6004 | Analog signal amplification |
| Operational Amplifiers | Differential signal processing |
| Breadboard | Hardware prototyping |
| Digital Multimeter | Experimental measurements |
| Mathematical Modelling | Circuit analysis and design |

---

## Technical Skills Demonstrated

- Analog electronic circuit design
- Operational amplifier circuit analysis
- Differential signal amplification
- Sensor signal conditioning
- Mathematical circuit modelling
- Common-mode rejection analysis
- Frequency response analysis
- LTspice simulation
- Hardware prototyping and debugging
- Experimental measurement and validation
- Technical documentation

---

## Reproducing the Simulation

1. Download the LTspice circuit file.
2. Open the circuit using LTspice.
3. Configure the differential input voltage.
4. Set the required gain-setting resistance.
5. Run the appropriate simulation.
6. Observe the output voltage and amplifier gain.
7. Compare the results with theoretical calculations.

[Open LTspice Circuit](Instrumentation-Amplifier-Circuit.asc)

---

## Project Documentation

| Resource | Description |
|---|---|
| [LTspice Circuit](Instrumentation-Amplifier-Circuit.asc) | Original circuit schematic |
| [Plot Configuration](Instrumentation-Amplifier-Circuit.plt) | Saved simulation plot settings |
| [Simulation Log](Instrumentation-Amplifier-Circuit.log) | LTspice simulation log |
| [Simulation Data](Instrumentation-Amplifier-Circuit.raw) | Generated simulation data |
| [Technical Design Report](Instrumentation-Amplifier-Design-Report.pdf) | Complete mathematical derivations, simulation results, hardware photographs, and experimental analysis |

---

## Repository Structure

```text
01-Instrumentation-Amplifier/
│
├── CMRR-Analysis.png
├── Dc transfer charatersitsi.png
├── Gain.png
├── Instrumentation-Amplifier-Circuit.asc
├── Instrumentation-Amplifier-Circuit.log
├── Instrumentation-Amplifier-Circuit.plt
├── Instrumentation-Amplifier-Circuit.raw
├── Instrumentation-Amplifier-Design-Report.pdf
├── Vo1 & Vo2.png
├── Vout when vd=200mc.png
├── Vout.png
├── freq.png
└── README.md
```

---

## Potential Applications

- Sensor signal conditioning
- Biomedical instrumentation
- Strain gauge measurement
- Industrial instrumentation
- Precision measurement systems
- Low-amplitude signal amplification
- Data acquisition systems
- Bridge-based sensor interfaces

---

## Future Improvements

- Use precision-matched resistors to improve CMRR.
- Perform systematic noise and offset characterization.
- Investigate amplifier bandwidth at different gains.
- Optimize the circuit for low-amplitude sensor signals.
- Develop a PCB-based hardware prototype.
- Integrate the amplifier with an ADC and microcontroller.

---

## Author

**Sahil Raj**

BS in Electronic Systems  
Indian Institute of Technology Madras

Analog Electronics · Embedded Systems · Sensor Engineering
· Hardware Design · Signal Processing

[GitHub Profile](https://github.com/sahilrajkhurana)

---

## Academic Acknowledgement

This project was developed as part of the Sensors
Laboratory coursework at IIT Madras.

---

[← Back to Sensor Engineering Projects](../)

<div align="center">

**Design · Simulate · Implement · Validate**

*From theoretical concepts to functional electronic systems.*

</div>
