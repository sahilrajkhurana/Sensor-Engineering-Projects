# NTC Thermistor-Based Temperature Sensor

<div align="center">

### Thermal Sensing · Analog Signal Conditioning · Experimental Validation

**Converting temperature-dependent resistance variations into measurable electrical signals.**

![Institution](https://img.shields.io/badge/Institution-IIT_Madras-A51C30?style=flat-square)
![Domain](https://img.shields.io/badge/Domain-Sensor_Engineering-0891B2?style=flat-square)
![Sensor](https://img.shields.io/badge/Sensor-10k_NTC_Thermistor-orange?style=flat-square)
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
implementation of an analog temperature sensing system
using a 10 kΩ Negative Temperature Coefficient (NTC)
thermistor.

An analog signal conditioning circuit based on the
MCP6004 operational amplifier converts temperature-dependent
resistance variations into a measurable voltage output.

The project investigates thermistor characteristics,
sensor linearization, resistance-to-voltage conversion,
signal conditioning, and experimental temperature measurement.

The system was designed for a temperature range of
30°C to 60°C and evaluated through LTspice simulation
and practical hardware experiments.

---

---

## Project Showcase

<div align="center">

<img src="Breadboard-Prototype.png" width="75%" alt="NTC Thermistor Hardware Prototype">

**Physical implementation of the NTC thermistor-based temperature sensing system.**

</div>

<p align="center">
  <img src="Temperature-Measurement.png" width="55%" alt="Reference Temperature Measurement">
</p>

<p align="center">
  <em>Experimental temperature measurement using a digital thermometer.</em>
</p>

---

## Project Highlights

- Temperature sensing using a 10 kΩ NTC thermistor.
- Mathematical modelling of thermistor characteristics.
- Resistance-to-voltage conversion.
- Sensor linearization using a resistive network.
- MCP6004-based analog signal conditioning.
- LTspice circuit simulation.
- Physical hardware implementation.
- Experimental temperature measurements.
- Measurement error analysis.
- Room temperature monitoring.

---

## System Architecture

```mermaid
flowchart LR
    A[Temperature] --> B[NTC Thermistor]
    B --> C[Resistance Variation]
    C --> D[Voltage Divider]
    D --> E[Analog Signal Conditioning]
    E --> F[Output Voltage]
    F --> G[Temperature Estimation]
```

The sensing system converts changes in temperature
into resistance variations, which are subsequently
converted into voltage and processed through an
analog signal conditioning circuit.

---

## Circuit Design

### Design Specifications

| Parameter | Specification |
|---|---|
| Sensor type | NTC Thermistor |
| Nominal thermistor resistance | 10 kΩ |
| Operational amplifier | MCP6004 |
| Supply voltage | 5 V |
| Target temperature range | 30–60°C |
| Target output voltage range | 0.1–4.5 V |
| Calculated signal conditioning gain | Approximately 2.53 V/V |
| Simulation environment | LTspice |
| Hardware implementation | Breadboard |

### Circuit Operation

The thermistor resistance decreases as the
temperature increases.

A voltage divider converts this resistance variation
into a corresponding voltage signal.

The signal conditioning circuit amplifies and adjusts
the voltage to obtain a measurable output suitable
for temperature estimation.

---

## Mathematical Modelling

### NTC Thermistor Characteristics

The resistance of an NTC thermistor follows an
approximately exponential relationship with temperature.

$$
R_T = R_0 e^{\beta\left(\frac{1}{T}-\frac{1}{T_0}\right)}
$$

Where:

- $R_T$ is the thermistor resistance at temperature $T$.
- $R_0$ is the nominal resistance at reference temperature.
- $\beta$ is the thermistor material constant.
- $T$ is the absolute temperature in Kelvin.
- $T_0$ is the reference temperature in Kelvin.

The resistance decreases as temperature increases,
resulting in a negative temperature coefficient.

### Experimental Resistance Measurements

| Temperature (°C) | Thermistor Resistance (kΩ) |
|---:|---:|
| 33.4 | 6.9 |
| 42.2 | 5.2 |

### Linear Approximation

To simplify the circuit design, a linear approximation
was developed using the measured resistance values.

$$
R_T = mT_C + c
$$

Where $T_C$ represents temperature in degrees Celsius.

The slope is calculated as:

$$
m = \frac{R_2-R_1}{T_2-T_1}
$$

$$
m = \frac{5.2-6.9}{42.2-33.4}
$$

$$
m \approx -0.1932\,k\Omega/°C
$$

The resulting approximate resistance model is:

$$
R_T \approx -0.1932T_C+13.3469
$$

Where resistance is expressed in kΩ.

This two-point approximation simplifies the design
calculations but does not fully represent the
nonlinear thermistor response across the entire
operating range.

### Estimated Resistance Range

Using the linear approximation:

| Temperature | Estimated Resistance |
|---|---|
| 30°C | Approximately 7.551 kΩ |
| 60°C | Approximately 1.755 kΩ |

### Voltage Divider Design

The fixed resistor was selected using the geometric
mean of the estimated endpoint resistances.

$$
R_1 = \sqrt{R_{max}R_{min}}
$$

The original design calculation selected a resistor
value of approximately:

$$
R_1 \approx 3.65\,k\Omega
$$

### Resistance-to-Voltage Conversion

The voltage divider output is given by:

$$
V_{in} = V_{DD}\frac{R_1}{R_T+R_1}
$$

For a supply voltage of 5 V:

$$
V_{in} = 5\frac{R_1}{R_T+R_1}
$$

As temperature increases, thermistor resistance
decreases and the voltage divider output increases.

### Signal Conditioning Gain

The required gain was calculated using the target
output voltage range and estimated input voltage range.

$$
G = \frac{V_{out,max}-V_{out,min}}
{V_{in,max}-V_{in,min}}
$$

Using the original design estimates:

$$
G = \frac{4.5-0.1}{3.369-1.63}
$$

$$
G \approx 2.53
$$

The signal conditioning stage was designed to
amplify and shift the sensor voltage toward the
required output range.

---

## Simulation Results

The temperature sensing circuit was simulated using
LTspice to investigate the relationship between
thermistor resistance and circuit output voltage.

### Resistance vs Temperature

The thermistor resistance decreases with increasing
temperature, demonstrating the negative temperature
coefficient characteristic.

A two-point linear approximation was used to simplify
the initial circuit design calculations.

### Input Voltage vs Thermistor Resistance

The voltage divider response was analyzed by varying
the thermistor resistance over the estimated
operating range.

The simulation demonstrated an inverse relationship
between thermistor resistance and voltage divider output.

### Output Voltage vs Thermistor Resistance

The signal conditioning circuit was evaluated to
determine the relationship between thermistor
resistance and amplified output voltage.

The simulated output increased as thermistor
resistance decreased.

### Simulation Resources

- [LTspice Circuit Schematic](NTC-Thermistor-Circuit.asc)
- [Simulation Data](NTC-Thermistor-Circuit.raw)
- [Simulation Log](NTC-Thermistor-Circuit.log)
- [Complete Simulation Results — Page 5](NTC-Thermistor-Design-Report.pdf#page=5)

The original simulation graphs and circuit diagrams
are available in the technical design report.

---

## Hardware Implementation

The temperature sensing circuit was physically
implemented on a breadboard using a 10 kΩ NTC
thermistor and MCP6004 operational amplifier.

The hardware implementation involved assembling
the voltage divider and signal conditioning circuit,
followed by experimental measurements at different
reference temperatures.

An ADALM1000 measurement module and a digital
thermometer were used during hardware experimentation.

### Components and Equipment

| Component / Equipment | Application |
|---|---|
| 10 kΩ NTC Thermistor | Temperature sensing |
| MCP6004 | Analog signal conditioning |
| Resistors | Voltage divider and gain configuration |
| Breadboard | Hardware prototyping |
| ADALM1000 | Electrical measurement |
| Digital Thermometer | Reference temperature measurement |
| Connecting Wires | Circuit interconnection |

The hardware implementation provided practical
experience in translating theoretical sensor models
and circuit simulations into a functional
temperature sensing system.

[View Hardware Photographs — Page 6](NTC-Thermistor-Design-Report.pdf#page=6)

---

## Experimental Results

The temperature sensing system was experimentally
evaluated by recording output voltages at reference
temperatures ranging from 30°C to 60°C.

### Temperature Measurement Results

| Reference Temperature (°C) | Output Voltage (V) | Estimated Temperature (°C) | Reported Error (%) |
|---:|---:|---:|---:|
| 30 | 1.57 | 29.22 | 2.60 |
| 35 | 2.20 | 36.05 | 3.00 |
| 40 | 2.46 | 41.36 | 3.40 |
| 45 | 3.05 | 46.67 | 3.70 |
| 50 | 3.45 | 51.632 | 3.26 |
| 55 | 4.10 | 56.033 | 1.87 |
| 60 | 4.55 | 61.205 | 2.02 |

The experimental results demonstrate an increasing
output voltage with increasing temperature.

The recorded output voltage ranged from 1.57 V
to 4.55 V over the tested temperature range.

Although the system demonstrated temperature sensing
capability, the measured output range differed from
the original design target of 0.1–4.5 V.

This difference highlights the importance of practical
calibration, component tolerances, and sensor
nonlinearity in analog sensing systems.

### Experimental Temperature Response

```mermaid
xychart-beta
    title "Measured Output Voltage vs Reference Temperature"
    x-axis "Temperature (°C)" [30, 35, 40, 45, 50, 55, 60]
    y-axis "Output Voltage (V)" 0 --> 5
    line [1.57, 2.20, 2.46, 3.05, 3.45, 4.10, 4.55]
```

The experimental response demonstrates a monotonic
and approximately linear relationship between
reference temperature and output voltage over
the tested range.

[View Original Experimental Results — Page 7](NTC-Thermistor-Design-Report.pdf#page=7)

---

## Measurement Error Analysis

The percentage temperature error was calculated
in the original experiment using:

$$
Error(\%) =
\frac{|T_{estimated}-T_{reference}|}
{T_{reference}}\times100
$$

### Experimental Error Summary

| Parameter | Result |
|---|---|
| Number of reference temperatures | 7 |
| Tested temperature range | 30–60°C |
| Minimum reported percentage error | 1.87% |
| Maximum reported percentage error | 3.70% |
| Mean reported percentage error | Approximately 2.84% |
| Maximum absolute temperature deviation | Approximately 1.67°C |

The reported percentage errors use Celsius reference
values as defined in the original experiment.

Absolute temperature deviation is also included
to provide a more direct indication of measurement
performance.

Potential sources of measurement deviation include:

- Thermistor nonlinearity.
- Resistor tolerances.
- Signal conditioning circuit offset.
- Calibration limitations.
- Environmental temperature variations.
- Thermal response time.

---

## Engineering Results Summary

| Performance Parameter | Result |
|---|---|
| Nominal thermistor resistance | 10 kΩ |
| Target temperature range | 30–60°C |
| Target output voltage range | 0.1–4.5 V |
| Experimental output voltage range | 1.57–4.55 V |
| Calculated conditioning gain | Approximately 2.53 V/V |
| Linearized resistance slope | -0.1932 kΩ/°C |
| Maximum absolute temperature deviation | Approximately 1.67°C |
| Hardware implementation | Breadboard prototype |
| Experimental response | Monotonically increasing output |

---

## Engineering Observations

- Thermistor resistance decreased with increasing
  temperature, consistent with NTC characteristics.

- The voltage divider converted resistance variations
  into measurable electrical signals.

- Analog signal conditioning provided voltage
  amplification and level adjustment.

- The measured output increased consistently across
  the tested temperature range.

- The experimental output range differed from the
  original design target, indicating opportunities
  for improved gain and offset calibration.

- The two-point resistance approximation simplified
  circuit design but introduced limitations due to
  the nonlinear nature of the thermistor.

- Experimental validation demonstrated the importance
  of calibration and component selection in practical
  sensor engineering.

---

## Engineering Workflow

```mermaid
flowchart TD
    A[Thermistor Characterization] --> B[Mathematical Modelling]
    B --> C[Linear Approximation]
    C --> D[Voltage Divider Design]
    D --> E[Signal Conditioning Design]
    E --> F[LTspice Simulation]
    F --> G[Hardware Implementation]
    G --> H[Temperature Measurements]
    H --> I[Error Analysis]
    I --> J[Engineering Validation]
```

---

## Tools and Technologies

| Tool / Technology | Application |
|---|---|
| LTspice | Analog circuit simulation |
| MCP6004 | Operational amplifier circuits |
| NTC Thermistor | Thermal sensing |
| ADALM1000 | Experimental electrical measurement |
| Digital Thermometer | Reference temperature measurement |
| Desmos | Mathematical model visualization |
| Breadboard | Hardware prototyping |

---

## Technical Skills Demonstrated

- Sensor interfacing and characterization
- Analog electronic circuit design
- Thermistor modelling
- Resistance-to-voltage conversion
- Sensor linearization
- Operational amplifier circuit design
- Analog signal conditioning
- LTspice circuit simulation
- Hardware prototyping
- Experimental data acquisition
- Calibration and measurement error analysis
- Technical documentation

---

## Reproducing the Simulation

1. Download the LTspice circuit schematic.
2. Open the circuit using LTspice.
3. Examine the voltage divider and signal conditioning stages.
4. Configure the thermistor resistance parameter.
5. Run the parameter sweep simulation.
6. Observe the input and output voltage responses.
7. Compare the simulated results with the design calculations
   and experimental measurements.

[Open LTspice Circuit](NTC-Thermistor-Circuit.asc)

---

## Project Documentation

| Resource | Description |
|---|---|
| [LTspice Circuit](NTC-Thermistor-Circuit.asc) | Original circuit schematic |
| [Simulation Log](NTC-Thermistor-Circuit.log) | LTspice simulation log |
| [Circuit Netlist](NTC-Thermistor-Circuit.net) | Generated circuit netlist |
| [Simulation Data](NTC-Thermistor-Circuit.raw) | Generated simulation results |
| [Technical Design Report](NTC-Thermistor-Design-Report.pdf) | Mathematical modelling, simulation, hardware photographs, and experimental results |

---

## Repository Structure

```text
02-NTC-Thermistor-Temperature-Sensor/
│
├── NTC-Thermistor-Circuit.asc
├── NTC-Thermistor-Circuit.log
├── NTC-Thermistor-Circuit.net
├── NTC-Thermistor-Circuit.raw
├── NTC-Thermistor-Design-Report.pdf
└── README.md
```

---

## Potential Applications

- Environmental temperature monitoring
- Industrial thermal monitoring
- Embedded temperature sensing systems
- Electronic device thermal protection
- Battery temperature monitoring
- HVAC systems
- IoT-based environmental monitoring
- Temperature-dependent control systems

---

## Future Improvements

- Implement improved gain and offset calibration.
- Apply multi-point thermistor calibration.
- Investigate Steinhart-Hart temperature modelling.
- Improve linearity across a wider temperature range.
- Evaluate thermistor self-heating effects.
- Perform repeated measurements to assess repeatability.
- Integrate the sensing circuit with an ADC and microcontroller.
- Develop a PCB-based temperature sensing module.
- Implement real-time digital temperature monitoring.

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

*From physical phenomena to measurable electronic signals.*

</div>
