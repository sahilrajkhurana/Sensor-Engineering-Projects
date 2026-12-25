# Hall Effect-Based Electronic Compass

<div align="center">

### Magnetic Field Sensing · Analog Signal Conditioning · Direction Estimation

**Exploring magnetic field sensing and directional measurement through analog electronic systems.**

![Institution](https://img.shields.io/badge/Institution-IIT_Madras-A51C30?style=flat-square)
![Domain](https://img.shields.io/badge/Domain-Sensor_Engineering-0891B2?style=flat-square)
![Sensor](https://img.shields.io/badge/Sensor-SS49E-orange?style=flat-square)
![Simulation](https://img.shields.io/badge/Simulation-LTspice-blue?style=flat-square)
![OpAmp](https://img.shields.io/badge/Op--Amp-MCP6004-6366F1?style=flat-square)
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
implementation of an electronic compass using two
orthogonally positioned SS49E Hall Effect sensors.

The system investigates the measurement of magnetic
field components along two perpendicular axes and
their application in directional sensing.

An analog signal conditioning circuit based on the
MCP6004 operational amplifier amplifies small magnetic
field-induced voltage variations around an adjustable
reference voltage.

The project explores magnetic field sensing, offset
compensation, analog amplification, directional
measurement, calibration, and experimental validation.

---

## Project Highlights

- Dual-axis magnetic field sensing.
- Orthogonal Hall Effect sensor configuration.
- SS49E linear Hall Effect sensors.
- MCP6004-based analog signal conditioning.
- Adjustable reference voltage and offset compensation.
- LTspice parameter sweep simulation.
- Gain optimization for practical hardware stability.
- Experimental measurements over a full 360° rotation.
- Magnetic polarity detection.
- Direction estimation using trigonometric relationships.
- Analysis of practical measurement limitations.

---

## System Architecture

```mermaid
flowchart TD
    A[External Magnetic Field] --> B[X-Axis Hall Sensor]
    A --> C[Y-Axis Hall Sensor]

    B --> D[X-Axis Signal Conditioning]
    C --> E[Y-Axis Signal Conditioning]

    F[2.5 V Reference] --> D
    F --> E

    D --> G[Conditioned X Output]
    E --> H[Conditioned Y Output]

    G --> I[Offset Compensation and Calibration]
    H --> I

    I --> J[Heading Estimation Model]
    J --> K[Estimated Direction]
```

The system consists of two magnetic sensing channels
positioned approximately 90° apart.

Each sensing channel converts magnetic field variations
into an electrical voltage, which is amplified through
an analog signal conditioning circuit.

The conditioned outputs provide the basis for
estimating magnetic heading after appropriate
offset and gain calibration.

---

## Circuit Design

### Design Specifications

| Parameter | Specification |
|---|---|
| Sensor | SS49E Linear Hall Effect Sensor |
| Number of sensors | 2 |
| Sensor orientation | Orthogonal, approximately 90° |
| Operational amplifier | MCP6004 |
| Supply voltage | 5 V |
| Nominal sensor output | 2.5 V |
| Adjustable reference voltage | Approximately 2.5 V |
| Assumed sensor sensitivity | 1.8 mV / 100 µT |
| Simulation gain magnitude | 220 V/V |
| Hardware gain magnitude | 22 V/V |
| Noise filtering capacitor | 0.1 µF |
| Experimental rotation range | 0–360° |
| Angular measurement interval | 20° |
| Simulation environment | LTspice |
| Implementation | Breadboard prototype |

---

## Mathematical Modelling

### Hall Effect Principle

When a current-carrying conductor or semiconductor
is exposed to a perpendicular magnetic field,
charge carriers experience a magnetic force.

This produces a transverse potential difference
known as the Hall voltage.

The ideal Hall voltage can be expressed as:

$$
V_H = \frac{IB}{nqt}
$$

Where:

- $I$ is the current through the sensing material.
- $B$ is the perpendicular magnetic flux density.
- $n$ is the charge carrier concentration.
- $q$ is the charge carrier magnitude.
- $t$ is the thickness of the sensing material.

---

### Practical Hall Sensor Output

The SS49E sensor produces an analog output centered
approximately at half of its supply voltage.

$$
V_{Hall} = \frac{V_{DD}}{2}+kB
$$

For a 5 V supply:

$$
V_{Hall} = 2.5+kB
$$

Using the sensitivity assumed in the project report:

$$
k = 0.018\,mV/\mu T
$$

For an assumed magnetic field component of 50 µT:

$$
\Delta V_{Hall}=0.018\times50
$$

$$
\Delta V_{Hall}=0.9\,mV
$$

The small magnetic field-induced voltage variation
requires amplification for practical measurement.

---

### Amplifier Gain Selection

The initial design targeted an amplified signal
variation of approximately 0.2 V.

$$
|A_v|=\frac{\Delta V_{out}}{\Delta V_{Hall}}
$$

$$
|A_v|=\frac{0.2}{0.0009}
$$

$$
|A_v|\approx222.22
$$

A gain magnitude of 220 was selected for the
reference-biased inverting amplifier simulation.

---

### Reference-Biased Signal Conditioning

For the implemented inverting amplifier topology:

$$
V_{out}=V_{ref}-\frac{R_2}{R_1}
(V_{Hall}-V_{ref})
$$

The small-signal voltage gain is:

$$
A_v=-\frac{R_2}{R_1}
$$

The negative sign represents the inverting
nature of the amplifier.

When the sensor output equals the reference voltage:

$$
V_{Hall}=V_{ref}
$$

Therefore:

$$
V_{out}=V_{ref}\approx2.5\,V
$$

The circuit amplifies magnetic field-induced
variations while maintaining a nominal output
baseline near 2.5 V.

---

### Simulation Gain Configuration

| Component | Value |
|---|---|
| Input resistor | 1 kΩ |
| Feedback resistor | 220 kΩ |
| Reference voltage | 2.5 V |

$$
A_v=-\frac{220k}{1k}
$$

$$
A_v=-220
$$

---

### Hardware Gain Configuration

| Component | Value |
|---|---|
| Input resistor | 10 kΩ |
| Feedback resistor | 220 kΩ |
| Reference voltage | Approximately 2.5 V |

$$
A_v=-\frac{220k}{10k}
$$

$$
A_v=-22
$$

The hardware gain was reduced to improve practical
signal stability and reduce sensitivity to noise
and reference voltage mismatch.

---

## Magnetic Direction Estimation

### Ideal Magnetic Field Components

For two perpendicular magnetic sensing axes:

$$
B_x=B_h\cos\theta
$$

$$
B_y=B_h\sin\theta
$$

Where:

- $B_h$ is the horizontal magnetic field magnitude.
- $B_x$ is the X-axis magnetic field component.
- $B_y$ is the Y-axis magnetic field component.
- $\theta$ is the magnetic heading angle.

The ideal X and Y magnetic field components exhibit
a phase difference of 90°.

```mermaid
xychart-beta
    title "Ideal Normalized Magnetic Field Components"
    x-axis "Rotation Angle (Degrees)" [0, 45, 90, 135, 180, 225, 270, 315, 360]
    y-axis "Normalized Magnetic Field" -1 --> 1
    line [1, 0.707, 0, -0.707, -1, -0.707, 0, 0.707, 1]
    line [0, 0.707, 1, 0.707, 0, -0.707, -1, -0.707, 0]
```

The first curve represents the ideal X-axis component,
and the second represents the ideal Y-axis component.

These curves describe theoretical behavior rather
than measured experimental results.

### Offset and Gain Compensation

Before estimating the heading, the nominal DC
offset must be removed from each measured channel.

$$
X=\frac{V_x-V_{x,0}}{S_x}
$$

$$
Y=\frac{V_y-V_{y,0}}{S_y}
$$

Where:

- $V_x$ and $V_y$ are the conditioned sensor outputs.
- $V_{x,0}$ and $V_{y,0}$ are calibrated channel offsets.
- $S_x$ and $S_y$ are signed channel sensitivities.

### Heading Calculation

A quadrant-aware heading estimation method is:

$$
\theta=\mathrm{atan2}(Y,X)
$$

Converting the result to degrees:

$$
\theta_{deg}=\theta\frac{180}{\pi}
$$

Normalizing the heading between 0° and 360°:

$$
\theta_{heading}=(\theta_{deg}+360)\bmod 360
$$

The atan2 function resolves quadrant ambiguity
and provides a suitable computational approach
for future digital implementation.

Accurate heading estimation requires sensor alignment,
offset calibration, gain matching, and compensation
for magnetic interference.

---

## Simulation Results

The Hall Effect signal conditioning circuit was
simulated using LTspice to evaluate its response
to small input voltage variations.

### Simulation Configuration

The Hall sensor was represented by a voltage source
with a nominal output of 2.5 V.

A parameter sweep was performed using:

```spice
.step param Vhall 2.4982 2.5018 0.00018
.op
```

### Simulation Parameters

| Parameter | Value |
|---|---|
| Minimum sensor voltage | 2.4982 V |
| Maximum sensor voltage | 2.5018 V |
| Nominal sensor voltage | 2.5 V |
| Voltage step | 0.18 mV |
| Input voltage variation | ±1.8 mV |
| Amplifier gain magnitude | 220 V/V |
| Analysis type | DC operating point sweep |

### Expected Output Response

Using the reference-biased inverting amplifier model:

$$
V_{out}=2.5-220(V_{Hall}-2.5)
$$

| Hall Sensor Voltage (V) | Calculated Output Voltage (V) |
|---:|---:|
| 2.4982 | 2.896 |
| 2.4991 | 2.698 |
| 2.5000 | 2.500 |
| 2.5009 | 2.302 |
| 2.5018 | 2.104 |

The calculated total output voltage variation is:

$$
\Delta V_{out}=2.896-2.104
$$

$$
\Delta V_{out}=0.792\,V
$$

### Simulated Transfer Characteristics

The LTspice simulation demonstrated an approximately
linear output response with a negative slope,
consistent with the inverting amplifier topology.

The simulated output voltage changed by approximately
0.8 V across the selected input voltage sweep.

### Simulation Resources

- [LTspice Circuit Schematic](Hall-Effect-Signal-Conditioning.asc)
- [Simulation Log](Hall-Effect-Signal-Conditioning.log)
- [Simulation Data](Hall-Effect-Signal-Conditioning.raw)
- [Original Circuit and Simulation Results](Electronic-Compass-Design-Report.pdf#page=6)

---

## Hardware Implementation

The electronic compass was physically implemented
using two SS49E Hall Effect sensors and the MCP6004
operational amplifier.

The sensors were positioned approximately perpendicular
to each other to investigate magnetic field components
along two sensing axes.

### Components and Equipment

| Component / Equipment | Application |
|---|---|
| SS49E Hall Effect Sensors | Magnetic field sensing |
| MCP6004 | Analog signal conditioning |
| 10 kΩ resistors | Input resistance |
| 220 kΩ resistors | Feedback resistance |
| 0.1 µF capacitor | Noise filtering |
| 1 kΩ potentiometer | Adjustable reference voltage |
| Breadboard | Circuit prototyping |
| ADALM1000 | Signal acquisition |
| PixelPulse | Real-time voltage monitoring |
| Digital multimeter | Experimental voltage measurements |
| Mobile compass | Reference angular positioning |

### Gain Optimization

| Configuration | Gain Magnitude |
|---|---:|
| LTspice simulation | 220 |
| Hardware implementation | 22 |

A higher gain was initially used in simulation to
visualize small magnetic field-induced voltage changes.

During hardware implementation, the gain was reduced
to limit the amplification of unwanted noise and
offset errors.

This design modification demonstrates the practical
trade-off between amplification and signal stability.

[View Original Breadboard Prototype](Electronic-Compass-Design-Report.pdf#page=9)

---

## Magnetic Polarity Detection

The sensor response was evaluated by applying
external magnetic fields with different polarities.

| Magnetic Condition | Observed Behavior |
|---|---|
| No nearby applied magnet | Output approximately 2.5 V |
| One magnetic polarity | Output voltage changes in one direction |
| Opposite magnetic polarity | Output voltage changes in the opposite direction |

The direction of the voltage change depends on
sensor orientation and amplifier polarity.

The experiment demonstrated the ability to detect
changes in magnetic field polarity.

[View Magnetic Field Testing](Electronic-Compass-Design-Report.pdf#page=12)

---

## Experimental Results

### Measurement Procedure

1. Align the sensor assembly to an initial reference direction.
2. Establish the reference angle using a mobile compass.
3. Measure the X-axis and Y-axis output voltages.
4. Rotate the sensor assembly in increments of 20°.
5. Allow the output voltages to stabilize.
6. Record both channel outputs using a digital multimeter.
7. Repeat the procedure through a full 360° rotation.
8. Compare the measurements with the theoretical reference values.

### Experimental Angular Response

| Reference Angle (°) | Measured Vx (V) | Measured Vy (V) |
|---:|---:|---:|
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

### Measured Dual-Axis Response

```mermaid
xychart-beta
    title "Measured Hall Sensor Outputs vs Rotation Angle"
    x-axis "Angle (Degrees)" [0, 20, 40, 60, 80, 100, 120, 140, 160, 180, 200, 220, 240, 260, 280, 300, 320, 340, 360]
    y-axis "Output Voltage (V)" 2.1 --> 2.8
    line [2.51, 2.42, 2.63, 2.46, 2.43, 2.39, 2.47, 2.23, 2.50, 2.58, 2.48, 2.55, 2.48, 2.61, 2.62, 2.63, 2.36, 2.35, 2.50]
    line [2.51, 2.48, 2.64, 2.42, 2.55, 2.48, 2.52, 2.60, 2.54, 2.39, 2.45, 2.24, 2.62, 2.63, 2.65, 2.55, 2.46, 2.42, 2.50]
```

The first curve represents the measured X-axis output,
and the second represents the measured Y-axis output.

The measurements demonstrate voltage variations across
different angular positions.

However, the experimental response contains substantial
deviations from ideal sinusoidal behavior, indicating
that further calibration and noise reduction are
required for reliable heading estimation.

[View Complete Experimental Dataset](Electronic-Compass-Design-Report.pdf#page=18)

---

## Engineering Results Summary

| Performance Parameter | Result |
|---|---|
| Sensor configuration | Dual-axis Hall Effect sensing |
| Simulation gain magnitude | 220 V/V |
| Hardware gain magnitude | 22 V/V |
| Nominal output baseline | Approximately 2.5 V |
| Simulated output variation | Approximately 0.8 V |
| Experimental rotation range | 0–360° |
| Angular measurement interval | 20° |
| Recorded angular positions | 19 |
| Measured X-axis voltage range | 2.23–2.63 V |
| Measured Y-axis voltage range | 2.24–2.65 V |
| Magnetic polarity detection | Demonstrated |
| Hardware implementation | Breadboard prototype |
| Quantitative heading accuracy | Not established |

---

## Engineering Observations

- Small magnetic field-induced voltage variations
  require analog signal conditioning.

- Reference voltage adjustment is important for
  compensating the nominal Hall sensor offset.

- High amplifier gain increases sensitivity to
  both the desired signal and unwanted disturbances.

- Reducing the hardware gain improved practical
  signal stability during implementation.

- The measured sensor outputs varied with angular
  position but deviated from the ideal dual-axis model.

- Magnetic polarity detection was demonstrated
  through changes in the sensor output voltage.

- Further calibration is required before the system
  can provide reliable quantitative heading measurements.

---

## Measurement Limitations

The practical implementation was affected by several
potential sources of measurement error.

| Limitation | Potential Effect |
|---|---|
| Sensor offset | Shifts the nominal output baseline |
| Reference voltage mismatch | Introduces amplified DC errors |
| Magnetic interference | Distorts magnetic field measurements |
| Sensor alignment error | Introduces cross-axis sensitivity |
| Breadboard connections | Introduces noise and instability |
| Manual angular positioning | Reduces angular measurement precision |
| Temperature variation | Changes sensor response |
| Limited hardware gain | Reduces sensitivity to weak magnetic fields |

These limitations highlight the importance of
calibration, environmental control, and hardware
optimization in magnetic sensing systems.

---

## Engineering Workflow

```mermaid
flowchart TD
    A[Hall Effect Sensor Characterization] --> B[Magnetic Field Modelling]
    B --> C[Signal Conditioning Design]
    C --> D[LTspice Simulation]
    D --> E[Hardware Implementation]
    E --> F[Reference Voltage Adjustment]
    F --> G[Gain Optimization]
    G --> H[Dual-Axis Measurements]
    H --> I[Angular Response Analysis]
    I --> J[Calibration and Error Analysis]
    J --> K[Engineering Evaluation]
```

---

## Tools and Technologies

| Tool / Technology | Application |
|---|---|
| LTspice | Analog circuit simulation |
| SS49E | Magnetic field sensing |
| MCP6004 | Analog amplification |
| ADALM1000 | Signal acquisition |
| PixelPulse | Real-time signal visualization |
| Digital Multimeter | Voltage measurement |
| Mobile Compass | Angular reference |
| Breadboard | Hardware prototyping |

---

## Technical Skills Demonstrated

- Magnetic field sensing
- Hall Effect sensor interfacing
- Analog electronic circuit design
- Operational amplifier circuits
- Reference voltage adjustment
- Offset compensation
- Signal conditioning
- LTspice parameter sweep simulation
- Dual-axis sensor measurement
- Trigonometric direction estimation
- Hardware prototyping and debugging
- Experimental data acquisition
- Measurement error analysis
- Engineering trade-off evaluation
- Technical documentation

---

## Reproducing the Simulation

1. Download the LTspice circuit schematic.
2. Open the circuit in LTspice.
3. Examine the reference-biased amplifier topology.
4. Verify the input and feedback resistor values.
5. Configure the Hall sensor voltage parameter.
6. Run the DC operating point parameter sweep.
7. Observe the relationship between sensor voltage
   and amplifier output.
8. Compare the simulated response with the
   theoretical amplifier model.

[Open LTspice Circuit](Hall-Effect-Signal-Conditioning.asc)

---

## Project Documentation

| Resource | Description |
|---|---|
| [LTspice Circuit](Hall-Effect-Signal-Conditioning.asc) | Original signal conditioning circuit |
| [Simulation Log](Hall-Effect-Signal-Conditioning.log) | LTspice simulation log |
| [Simulation Data](Hall-Effect-Signal-Conditioning.raw) | Generated simulation results |
| [Technical Design Report](Electronic-Compass-Design-Report.pdf) | Complete theory, circuit design, hardware photographs, experimental measurements, and analysis |

---

## Repository Structure

```text
03-Hall-Effect-Electronic-Compass/
│
├── Electronic-Compass-Design-Report.pdf
├── Hall-Effect-Signal-Conditioning.asc
├── Hall-Effect-Signal-Conditioning.log
├── Hall-Effect-Signal-Conditioning.raw
└── README.md
```

---

## Potential Applications

- Electronic compass systems
- Magnetic field monitoring
- Embedded navigation systems
- Robotic orientation sensing
- Contactless position sensing
- Magnetic polarity detection
- Industrial magnetic sensing
- Sensor fusion systems

---

## Future Improvements

- Perform systematic offset and gain calibration.
- Improve orthogonal sensor alignment.
- Investigate hard-iron and soft-iron compensation.
- Implement digital averaging and filtering.
- Characterize magnetic interference.
- Improve weak magnetic field sensitivity.
- Develop a PCB-based sensing module.
- Integrate an ADC and microcontroller.
- Implement real-time heading estimation using atan2.
- Validate heading accuracy against a calibrated reference.
- Investigate three-axis magnetic sensing and tilt compensation.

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

*Transforming magnetic fields into meaningful electronic measurements.*

</div>
