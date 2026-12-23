# Three Op-Amp Instrumentation Amplifier

## Project Overview

This project presents the design, simulation, and hardware
implementation of a three-op-amp instrumentation amplifier
for differential signal amplification and common-mode
signal rejection.

The circuit was designed using theoretical gain equations,
simulated in LTspice, and implemented on a breadboard
using the MCP6004 operational amplifier IC.

The system was evaluated through DC transfer characteristics,
differential gain, common-mode rejection ratio (CMRR),
frequency response, and reference voltage analysis.

## Objectives

- Design a three-op-amp instrumentation amplifier.
- Derive the differential gain equation.
- Implement gain configurations of 3 and 20.
- Analyze DC transfer characteristics.
- Evaluate common-mode gain and CMRR.
- Study the frequency response of the amplifier.
- Validate theoretical results through simulation and hardware.
- Analyze output saturation and practical circuit limitations.

## Hardware Components

| Component | Specification |
|---|---|
| Operational Amplifier | MCP6004 |
| Feedback Resistors | 10 kΩ |
| Gain Resistor | 10 kΩ / approximately 1 kΩ |
| Potentiometer | Variable input adjustment |
| Prototyping Platform | Breadboard |
| Power Supply | DC Power Supply |
| Measurement Instrument | Digital Multimeter |

## Circuit Architecture

The instrumentation amplifier consists of two stages:

1. Input Stage:
   Two non-inverting amplifiers provide differential
   amplification and high input impedance.

2. Output Stage:
   A difference amplifier amplifies the differential
   signal while suppressing common-mode signals.

## Mathematical Model

The differential gain of the instrumentation amplifier is:

$$
A_d = 1 + \frac{2R}{R_G}
$$

The output voltage is given by:

$$
V_{out} = A_d(V_{in+}-V_{in-}) + V_{ref}
$$

For a feedback resistance of 10 kΩ:

| Target Gain | Calculated Gain Resistance |
|---|---|
| 3 | 10 kΩ |
| 20 | 1.053 kΩ |

## Experimental Results

### Differential Gain of 3

| Differential Input (V) | Output Voltage (V) | Measured Gain |
|---|---|---|
| 0.00 | 0.03 | — |
| 0.20 | 0.59 | 2.95 |
| 0.40 | 1.18 | 2.95 |
| 0.60 | 1.78 | 2.97 |
| 0.80 | 2.38 | 2.975 |
| 1.00 | 2.95 | 2.95 |

The measured differential gain remained close to the
theoretical gain of 3 throughout the tested input range.

### Differential Gain of 20

| Differential Input (V) | Output Voltage (V) | Measured Gain |
|---|---|---|
| 0.00 | 0.003 | — |
| 0.05 | 1.02 | 20.4 |
| 0.10 | 2.05 | 20.5 |
| 0.15 | 2.16 | 14.4 |
| 0.20 | 2.25 | 11.25 |

The amplifier achieved a gain close to 20 at lower
differential input voltages. Gain compression was observed
at higher input voltages, consistent with output swing
limitations or saturation.

## DC Transfer Characteristics

![DC Transfer Characteristics](Results/DC-Transfer-Characteristics.png)

## Common-Mode Rejection Ratio (CMRR)

Common-mode rejection was evaluated by applying identical
input voltages of 1.5 V to both amplifier inputs.

$$
CMRR = \frac{A_d}{A_c}
$$

$$
CMRR_{dB} = 20\log_{10}\left(\frac{A_d}{A_c}\right)
$$

For the simulated gain-3 configuration:

| Parameter | Value |
|---|---|
| Common-Mode Input | 1.5 V |
| Simulated Output Voltage | 1.6 mV |
| Estimated Common-Mode Gain | 0.001067 |
| Estimated CMRR | 2812.5 |
| Estimated CMRR in dB | 68.98 dB |

![CMRR Analysis](Results/CMRR-Analysis.png)

## Frequency Response

The amplifier was evaluated at the following frequencies:

- 1 kHz
- 2 kHz
- 3 kHz
- 4 kHz
- 5 kHz

A sinusoidal differential input was used to observe
the amplifier response at different operating frequencies.

## Reference Voltage Analysis

The reference voltage functionality was verified by setting
both input voltages to zero and applying a reference
voltage of 2.5 V.

| Parameter | Value |
|---|---|
| Differential Input | 0 V |
| Reference Voltage | 2.5 V |
| Expected Output | 2.5 V |
| Measured Output | Approximately 2.51 V |

## Key Findings

- Achieved a measured differential gain of 2.95–2.975
  for the target gain of 3.
- Achieved a measured gain of 20.4–20.5 at lower
  input voltages for the target gain of 20.
- Evaluated common-mode signal rejection.
- Observed gain compression at higher input voltages.
- Verified reference voltage functionality.
- Validated circuit operation through LTspice simulation
  and hardware implementation.

## LTspice Simulation

[Download LTspice Circuit](Simulation/Instrumentation-Amplifier-Circuit.asc)

## Project Documentation

[View Complete Project Report](Documentation/Instrumentation-Amplifier-Design-Report.pdf)

The report includes mathematical derivations, circuit
schematics, simulation results, hardware photographs,
experimental measurements, and performance analysis.

## Tools and Technologies

- LTspice
- Analog Electronics
- Operational Amplifiers
- Differential Signal Amplification
- Signal Conditioning
- CMRR Analysis
- Hardware Prototyping
- Experimental Data Analysis

## Applications

- Sensor signal conditioning
- Biomedical instrumentation
- Industrial measurement systems
- Strain gauge interfacing
- Data acquisition systems
- Low-amplitude differential signal amplification

## Future Improvements

- Improve resistor matching for higher CMRR.
- Optimize amplifier gain and output voltage swing.
- Perform a detailed bandwidth and noise analysis.
- Develop a PCB-based implementation.
- Integrate the circuit with sensor data acquisition systems.

## Conclusion

The project demonstrates the design and practical
implementation of a three-op-amp instrumentation amplifier.
The experimental results validate differential amplification
and reference voltage functionality while highlighting
practical limitations associated with higher gain operation.

## Author

**Sahil Raj**

Electronics Systems | IIT Madras

Developed as part of the Sensors Lab coursework.
