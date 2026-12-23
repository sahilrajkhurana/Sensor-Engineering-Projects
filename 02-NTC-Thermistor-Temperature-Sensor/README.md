# NTC Thermistor-Based Temperature Sensor

## Project Overview

This project presents the design, simulation, and hardware 
implementation of a temperature sensing system using a 10 kΩ 
Negative Temperature Coefficient (NTC) thermistor.

An analog signal conditioning circuit is used to convert 
temperature-dependent resistance variations into a measurable 
voltage output. The system was simulated using LTspice and 
validated through practical hardware experiments.

## Objectives

- Characterize the resistance-temperature relationship of an NTC thermistor.
- Design an analog signal conditioning circuit.
- Approximate the nonlinear thermistor characteristics.
- Simulate and analyze circuit performance using LTspice.
- Implement the circuit on a breadboard.
- Evaluate measurement accuracy through experimental validation.

## Hardware Components

| Component | Specification |
|---|---|
| Thermistor | 10 kΩ NTC |
| Operational Amplifier | MCP6004 |
| Power Supply | 5 V DC |
| Resistors | As per circuit design |
| Prototyping Platform | Breadboard |
| Reference Instrument | Digital Thermometer |

## System Design

The system operates through the following stages:

Temperature Sensing → Resistance Variation → Voltage Conversion 
→ Signal Conditioning → Temperature Estimation

The nonlinear resistance-temperature characteristics of the 
thermistor were approximated using a linear mathematical model 
over the selected operating temperature range.

## Design Specifications

| Parameter | Value |
|---|---|
| Operating Temperature Range | 30–60 °C |
| Supply Voltage | 5 V |
| Nominal Thermistor Resistance | 10 kΩ |
| Designed Amplifier Gain | 2.53 |
| Target Output Voltage Range | 0.1–4.5 V |
| Measured Output Voltage Range | 1.57–4.55 V |

## Experimental Results

| Reference Temperature (°C) | Output Voltage (V) | Estimated Temperature (°C) | Reported Error (%) |
|---|---|---|---|
| 30 | 1.57 | 29.22 | 2.60 |
| 35 | 2.20 | 36.05 | 3.00 |
| 40 | 2.46 | 41.36 | 3.40 |
| 45 | 3.05 | 46.67 | 3.70 |
| 50 | 3.45 | 51.632 | 3.26 |
| 55 | 4.10 | 56.033 | 1.87 |
| 60 | 4.55 | 61.205 | 2.02 |

### Key Findings

- Achieved a nearly linear temperature-to-voltage response.
- Validated circuit operation over a temperature range of 30–60 °C.
- Maximum reported measurement error: 3.7%.
- Minimum reported measurement error: 1.87%.
- Identified deviations between the target and measured output voltage ranges.

## Tools and Technologies

- LTspice
- Analog Circuit Design
- Operational Amplifiers
- Sensor Interfacing
- Signal Conditioning
- Mathematical Modelling
- Hardware Prototyping
- Experimental Data Analysis

## Future Improvements

- Improve accuracy through sensor calibration.
- Implement advanced thermistor linearization techniques.
- Optimize resistor selection and amplifier gain.
- Integrate a microcontroller for digital temperature monitoring.
- Develop a PCB-based implementation.

## Project Documentation

[View Complete Project Report](Documentation/NTC-Thermistor-Design-Report.pdf)

The report includes theoretical calculations, circuit schematics,
LTspice simulation results, hardware implementation photographs,
experimental measurements, and error analysis.

## Conclusion

The project demonstrates the practical implementation of an 
NTC thermistor-based temperature sensing system using analog 
signal conditioning. Experimental results validate the sensing 
principle while highlighting opportunities for improved 
calibration, linearization, and circuit optimization.

## Author

**Sahil Raj**

Electronics Systems | IIT Madras

Developed as part of the Sensors Lab coursework.

