# Electronic Compass Using Hall Effect Sensors

## Project Overview

This project presents the design, simulation, and hardware
implementation of an electronic compass using two orthogonally
positioned SS49E Hall Effect sensors.

The system measures magnetic field variations along the X and Y
axes using analog signal conditioning circuits. Small variations
in the Hall sensor output are amplified using operational
amplifiers and analyzed for directional sensing.

The project explores magnetic field detection, offset
compensation, amplifier design, sensor calibration, and
experimental validation.

## Objectives

- Understand the working principle of Hall Effect sensors.
- Design an analog signal conditioning circuit.
- Amplify small magnetic field-induced voltage variations.
- Compensate for the inherent sensor DC offset.
- Measure magnetic field components along two axes.
- Analyze sensor response over a complete 360° rotation.
- Investigate practical measurement errors and limitations.

## Hardware Components

| Component | Specification |
|---|---|
| Hall Effect Sensors | SS49E (2 units) |
| Operational Amplifier | MCP6004 |
| Supply Voltage | 5 V DC |
| Input Resistor | 10 kΩ |
| Feedback Resistor | 220 kΩ |
| Filter Capacitor | 0.1 µF |
| Potentiometer | 1 kΩ |
| Prototyping Platform | Breadboard |
| Data Acquisition | ADALM1000 |
| Measurement Instrument | Digital Multimeter |
| Reference Direction | Smartphone Compass |

## System Architecture

Magnetic Field
→ Dual-Axis Hall Effect Sensors
→ Offset Compensation
→ Signal Amplification
→ Data Acquisition
→ Direction Estimation

Two Hall Effect sensors are positioned perpendicular to
each other to detect magnetic field variations along
the X and Y axes.

## Working Principle

The Hall Effect sensor produces an output voltage that
varies with the applied magnetic field.

The sensor output is represented by:

$$
V_{Hall} = \frac{V_{DD}}{2} + kB
$$

Where:

- VDD = Supply voltage
- k = Sensor sensitivity
- B = Magnetic flux density

For a 5 V supply, the nominal sensor output is
approximately 2.5 V.

## Signal Conditioning Circuit

An inverting amplifier with an adjustable reference
voltage is used to amplify small variations around
the nominal sensor output.

The output voltage is given by:

$$
V_{out} = V_{ref} -
\frac{R_2}{R_1}(V_{Hall}-V_{ref})
$$

The magnitude of the signal gain is:

$$
|A_v| = \frac{R_2}{R_1}
$$

## Design Specifications

| Parameter | Value |
|---|---|
| Supply Voltage | 5 V |
| Nominal Sensor Output | 2.5 V |
| Sensor Sensitivity (Design Assumption) | 1.8 mV/100 µT |
| Simulation Gain Magnitude | 220 |
| Hardware Gain Magnitude | 22 |
| Reference Voltage | Approximately 2.5 V |
| Angular Testing Range | 0–360° |
| Angular Measurement Interval | 20° |
| Number of Measurement Positions | 19 |

## LTspice Simulation

The signal conditioning circuit was simulated using
LTspice to analyze its response to small variations
in the Hall sensor output voltage.

Simulation resistor values:

- R1 = 1 kΩ
- R2 = 220 kΩ
- Gain magnitude = 220

The Hall sensor output was varied using the following
parameter sweep:

```spice
.step param Vhall 2.4982 2.5018 0.00018
.op
```

The simulation demonstrated an approximately linear
inverting response over the selected input range.

[View LTspice Circuit](Simulation/Hall-Effect-Signal-Conditioning.asc)

## Hardware Implementation

The circuit was implemented on a breadboard using
SS49E Hall Effect sensors and an MCP6004 operational
amplifier.

Hardware resistor values:

- R1 = 10 kΩ
- R2 = 220 kΩ
- Gain magnitude = 22

A lower gain was selected for the hardware implementation
to reduce sensitivity to noise and offset errors.

A 0.1 µF capacitor was used for noise filtering,
and an adjustable reference voltage was used for
offset compensation.

## Direction Estimation

The X-axis and Y-axis sensor outputs can be used
to estimate the magnetic heading after calibration
and offset compensation.

A quadrant-aware heading calculation is:

$$
\theta = \operatorname{atan2}(B_y,B_x)
$$

Where Bx and By represent the calibrated magnetic
field components derived from the sensor outputs.

The calculated angle can be normalized to a
range of 0–360°.

## Experimental Results

The sensor assembly was rotated through 360° in
increments of 20° using a smartphone compass
as the reference.

| Angle (°) | Measured Vx (V) | Measured Vy (V) |
|---|---|---|
| 0 | 2.51 | 2.51 |
| 20 | 2.42 | 2.48 |
| 40 | 2.63 | 2.64 |
| 60 | 2.46 | 2.42 |
| 80 | 2.43 | 2.55 |
| 100 | 2.39 | 2.48 |
| 120 | 2.47 | 2.52 |
| 140 | 2.23 | 2.60 |
| 160 | 2.50 | 2.54 |
| 180 | 2.58 | 2.39 |
| 200 | 2.48 | 2.45 |
| 220 | 2.55 | 2.24 |
| 240 | 2.48 | 2.62 |
| 260 | 2.61 | 2.63 |
| 280 | 2.62 | 2.65 |
| 300 | 2.63 | 2.55 |
| 320 | 2.36 | 2.46 |
| 340 | 2.35 | 2.42 |
| 360 | 2.50 | 2.50 |

## Key Findings

- Successfully implemented dual-axis magnetic sensing.
- Demonstrated magnetic polarity detection.
- Verified analog signal amplification using LTspice.
- Investigated the trade-off between gain and stability.
- Recorded sensor responses over a complete rotation.
- Identified deviations from ideal sinusoidal behavior.
- Evaluated practical offset, noise, and calibration issues.

## Limitations

- Hall sensor offset variations.
- Reference voltage mismatch.
- External magnetic interference.
- Breadboard connection noise.
- Manual angular positioning errors.
- Limited sensitivity to weak magnetic fields.

The prototype demonstrates magnetic sensing and
direction-dependent voltage variations. Accurate
absolute heading estimation requires further
calibration and experimental validation.

## Future Improvements

- Implement individual sensor offset calibration.
- Apply digital filtering and signal averaging.
- Improve mechanical alignment of the sensors.
- Integrate a microcontroller for heading computation.
- Implement magnetic interference compensation.
- Develop a dedicated PCB.
- Add a digital heading display.
- Validate heading accuracy against a reference compass.

## Applications

- Electronic navigation systems
- Robotics and autonomous systems
- Magnetic field detection
- Orientation sensing
- Embedded instrumentation
- Industrial magnetic sensing

## Tools and Technologies

- LTspice
- PixelPulse
- ADALM1000
- Analog Electronics
- Hall Effect Sensors
- Operational Amplifiers
- Signal Conditioning
- Sensor Calibration
- Hardware Prototyping
- Experimental Data Analysis

## Project Documentation

[View Complete Project Report](Documentation/Electronic-Compass-Design-Report.pdf)

The report includes theoretical calculations, circuit
schematics, LTspice simulations, hardware implementation,
magnetic polarity testing, angular measurements, and
experimental error analysis.

## Conclusion

This project demonstrates the practical implementation
of a dual-axis Hall Effect magnetic sensing system.

The results highlight the importance of signal conditioning,
gain selection, offset compensation, sensor calibration,
and noise reduction in magnetic direction sensing systems.

## Author

**Sahil Raj**

Electronics Systems | IIT Madras

Developed as part of the Sensors Lab coursework.
