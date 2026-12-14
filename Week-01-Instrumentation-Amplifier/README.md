
# Instrumentation Amplifier – Sensors Lab Week 01

## Project Overview

This project focuses on the design, simulation and hardware implementation of a three-op-amp instrumentation amplifier using the MCP6004 operational amplifier IC.

The experiment was conducted as part of the Sensors Lab course at IIT Madras, BS in Electronic Systems.

## Objectives

- Design a three-op-amp instrumentation amplifier.
- Derive the differential gain equation.
- Simulate the circuit using LTspice.
- Implement the circuit on a breadboard.
- Analyze differential gain and common-mode rejection ratio (CMRR).
- Study frequency response and reference voltage effects.
- Compare theoretical, simulated and experimental results.

## Hardware Components

- MCP6004 operational amplifier IC
- 10 kΩ resistors
- Approximately 1 kΩ resistor
- Potentiometer
- Breadboard
- DC power supply
- Digital multimeter
- Connecting wires

## Software and Tools

- LTspice
- Pixelpulse
- Circuit simulation and measurement tools

## Experimental Results

| Parameter | Result |
|---|---|
| Designed differential gain | 3 and 20 |
| Measured gain for gain-3 circuit | Approximately 2.96 |
| Measured gain at 50 mV input for gain-20 circuit | 20.4 |
| Simulated CMRR for gain-3 circuit | Approximately 69 dB |
| Frequency range tested | 1–5 kHz |
| Reference voltage tested | 2.5 V |

## Key Findings

- The measured differential gain was close to the theoretical gain of 3.
- The amplifier suppressed common-mode input signals.
- At higher differential input voltages, the gain-20 configuration showed nonlinear behavior consistent with output saturation.
- The reference voltage was successfully used to shift the output voltage.

## Skills Developed

- Analog circuit design
- Operational amplifier circuits
- Sensor signal conditioning
- LTspice simulation
- Breadboard prototyping
- Circuit testing and debugging
- Experimental data analysis
- Technical documentation

## Conclusion

The instrumentation amplifier was successfully designed, simulated and implemented in hardware. The experiment provided practical knowledge of differential signal amplification, common-mode rejection and analog signal conditioning.

## Author

**Sahil Raj**

BS in Electronic Systems

Indian Institute of Technology Madras
