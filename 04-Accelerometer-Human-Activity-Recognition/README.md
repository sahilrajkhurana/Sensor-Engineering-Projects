# Accelerometer-Based Human Activity Recognition

<div align="center">

### MEMS Sensors · Digital Signal Processing · Human Activity Recognition

**Transforming real-world motion data into meaningful activity information.**

![Institution](https://img.shields.io/badge/Institution-IIT_Madras-A51C30?style=flat-square)
![Domain](https://img.shields.io/badge/Domain-Sensor_Engineering-0891B2?style=flat-square)
![Sensor](https://img.shields.io/badge/Sensor-MEMS_Accelerometer-orange?style=flat-square)
![Acquisition](https://img.shields.io/badge/Data_Acquisition-Phyphox-blue?style=flat-square)
![Processing](https://img.shields.io/badge/Processing-Signal_Analysis-6366F1?style=flat-square)
![Sampling](https://img.shields.io/badge/Sampling_Rate-407--411_Hz-238636?style=flat-square)

</div>

---

## Quick Navigation

[Overview](#project-overview) |
[Architecture](#system-architecture) |
[Theory](#mathematical-modelling) |
[Dataset](#data-acquisition) |
[Algorithm](#signal-processing-algorithm) |
[Results](#experimental-results) |
[Documentation](#project-documentation)

---

## Project Overview

This project investigates human activity recognition
using three-axis accelerometer data acquired from
a smartphone.

The system analyzes real-world motion signals to
identify activity-dependent patterns and estimate
step counts using acceleration magnitude, signal
smoothing, peak detection, and feature analysis.

Accelerometer data was collected using Phyphox
on a Samsung Galaxy S23 smartphone and analyzed
using digital signal processing techniques.

The experiment focuses on distinguishing walking,
stair ascent, and stair descent through variations
in acceleration amplitude, periodicity, and peak
distribution.

---

## Project Highlights

- Three-axis MEMS accelerometer data acquisition.
- Real-world human motion analysis.
- Sampling rates between 407 Hz and 411 Hz.
- Analysis of more than 20,000 acceleration samples.
- Orientation-independent acceleration magnitude.
- Signal preprocessing and smoothing.
- Threshold-based peak detection methodology.
- Step count estimation.
- Activity-dependent signal feature analysis.
- Experimental comparison of human motion patterns.

---

## Activities Investigated

| Activity | Description |
|---|---|
| Stationary | Smartphone placed on a stationary surface |
| Walking | Normal walking on a flat surface |
| Stair Ascent | Walking upstairs at a steady pace |
| Stair Descent | Walking downstairs |

The stationary measurements were used to investigate
the accelerometer response to gravitational acceleration.

The remaining activities were analyzed to identify
motion-dependent signal characteristics.

---

## System Architecture

```mermaid
flowchart TD
    A[Human Motion] --> B[Smartphone MEMS Accelerometer]

    B --> C[X-Axis Acceleration]
    B --> D[Y-Axis Acceleration]
    B --> E[Z-Axis Acceleration]

    C --> F[Acceleration Magnitude]
    D --> F
    E --> F

    F --> G[Signal Preprocessing]
    G --> H[Signal Smoothing]
    H --> I[Peak Detection]

    I --> J[Step Count Estimation]
    I --> K[Feature Analysis]

    K --> L[Activity Identification]
```

The system converts physical human motion into
three-axis acceleration measurements.

The acquired signals are processed to identify
repetitive motion patterns and activity-dependent
characteristics.

---

## Experimental Specifications

| Parameter | Specification |
|---|---|
| Sensor type | Three-axis MEMS accelerometer |
| Smartphone | Samsung Galaxy S23 |
| Data acquisition application | Phyphox |
| Data analysis | Microsoft Excel |
| Sampling rate | 407–411 Hz |
| Data format | CSV / Excel |
| Acceleration unit | m/s² |
| Motion activities | Walking, stair ascent, stair descent |
| Reference condition | Stationary smartphone |
| Processing methodology | Magnitude, smoothing, peak analysis |

---

## Mathematical Modelling

### Accelerometer Working Principle

An accelerometer measures acceleration along
three perpendicular sensing axes.

The recorded acceleration includes contributions
from gravitational acceleration and dynamic motion.

The acceleration vector is represented as:

$$
\mathbf{a}=
\begin{bmatrix}
a_x\\
a_y\\
a_z
\end{bmatrix}
$$

Where:

- $a_x$ is acceleration along the X-axis.
- $a_y$ is acceleration along the Y-axis.
- $a_z$ is acceleration along the Z-axis.

---

### Acceleration Magnitude

To reduce dependency on smartphone orientation,
the three acceleration components are combined
into a single magnitude signal.

$$
|a|=\sqrt{a_x^2+a_y^2+a_z^2}
$$

The acceleration magnitude is invariant under
ideal rotations of the sensor coordinate system.

However, it still includes the contribution of
gravity and may be affected by device placement
and motion characteristics.

---

### Stationary Accelerometer Response

Under stationary conditions, the measured
acceleration magnitude is approximately equal
to gravitational acceleration.

$$
|a|\approx g
$$

$$
g\approx9.81\,m/s^2
$$

For a smartphone placed horizontally:

$$
a_x\approx0
$$

$$
a_y\approx0
$$

$$
|a_z|\approx9.81\,m/s^2
$$

When the smartphone orientation changes,
the gravitational acceleration component is
redistributed among the sensing axes.

---

### Sampling Frequency

The sampling frequency represents the number
of acceleration measurements acquired per second.

$$
f_s=\frac{N}{T}
$$

Where:

- $f_s$ is the sampling frequency.
- $N$ is the number of acquired samples.
- $T$ is the measurement duration.

The recorded sampling frequencies were
approximately 407–411 Hz.

### Sampling Interval

$$
T_s=\frac{1}{f_s}
$$

For a representative sampling frequency of 410 Hz:

$$
T_s=\frac{1}{410}
$$

$$
T_s\approx2.44\,ms
$$

This sampling interval provides detailed
measurements of human motion signals.

---

## Data Acquisition

Accelerometer measurements were collected using
the built-in smartphone MEMS sensor and the
Phyphox data acquisition application.

### Data Acquisition Workflow

```mermaid
flowchart LR
    A[Smartphone Accelerometer] --> B[Phyphox]
    B --> C[Three-Axis Acceleration Data]
    C --> D[CSV / Excel Export]
    D --> E[Signal Analysis]
    E --> F[Activity Identification]
```

### Recorded Dataset

| Activity | Duration (s) | Data Points | Sampling Rate (Hz) |
|---|---:|---:|---:|
| Stationary | 7.99 | 3,258 | 407 |
| Walking | 24.44 | 10,033 | 410 |
| Stair Ascent | 8.93 | 3,678 | 411 |
| Stair Descent | 8.42 | 3,461 | 411 |
| **Total** | **49.78** | **20,430** | — |

The collected dataset includes both stationary
and dynamic acceleration measurements.

### Dataset Distribution

```mermaid
pie showData
    title Recorded Acceleration Samples
    "Stationary" : 3258
    "Walking" : 10033
    "Stair Ascent" : 3678
    "Stair Descent" : 3461
```

The walking experiment contains the largest
number of recorded samples due to its longer
measurement duration.

---

## Accelerometer Characterization

### Static Response

The smartphone accelerometer was initially tested
under stationary conditions to investigate its
response to gravitational acceleration.

When the smartphone was placed horizontally,
one sensing axis recorded approximately
9.8 m/s², while the remaining axes recorded
values close to zero.

When the smartphone orientation was changed,
the gravitational acceleration component shifted
between the sensing axes.

A value of approximately 9.82 m/s² was observed
along the Y-axis in the perpendicular orientation.

These observations demonstrate that the
accelerometer measures acceleration relative
to its internal coordinate system.

[View Stationary Accelerometer Measurements](Human-Activity-Recognition-Report.pdf#page=4)

[View Perpendicular Orientation Measurements](Human-Activity-Recognition-Report.pdf#page=5)

---

### Dynamic Response

During movement, acceleration variations were
observed across all three sensing axes.

Walking produced repetitive acceleration patterns,
while stair-related activities exhibited differences
in peak amplitude, timing, and regularity.

These motion-dependent characteristics provide
useful information for activity identification.

| Activity | Original Measurements |
|---|---|
| Walking | [View Acceleration Data](Human-Activity-Recognition-Report.pdf#page=7) |
| Stair Ascent | [View Acceleration Data](Human-Activity-Recognition-Report.pdf#page=8) |
| Stair Descent | [View Acceleration Data](Human-Activity-Recognition-Report.pdf#page=9) |

---

## Signal Processing Algorithm

The activity recognition methodology consists
of three primary processing stages:

1. Signal preprocessing.
2. Peak detection and step count estimation.
3. Activity identification through signal features.

### Processing Architecture

```mermaid
flowchart TD
    A[Raw Accelerometer Data] --> B[Calculate Magnitude]
    B --> C[Apply Signal Smoothing]
    C --> D[Identify Candidate Peaks]
    D --> E{Peak Above Threshold?}

    E -->|No| F[Reject Candidate]
    E -->|Yes| G{Minimum Time Interval Satisfied?}

    G -->|No| F
    G -->|Yes| H[Accept Valid Peak]

    H --> I[Estimate Step Count]
    H --> J[Analyze Peak Features]

    J --> K[Identify Activity Pattern]
```

---

### Stage 1 — Signal Preprocessing

The raw acceleration measurements from the
three sensing axes are combined into an
acceleration magnitude signal.

$$
a_m[n]=\sqrt{a_x[n]^2+a_y[n]^2+a_z[n]^2}
$$

Signal smoothing is used to reduce unwanted
fluctuations and improve the visibility of
motion-related peaks.

A representative moving-average smoothing
operation can be expressed as:

$$
a_f[n]=\frac{1}{M}
\sum_{k=0}^{M-1}a_m[n-k]
$$

Where:

- $a_m[n]$ is the acceleration magnitude.
- $a_f[n]$ is the smoothed acceleration signal.
- $M$ is the smoothing window length.

This equation illustrates a standard smoothing
method; the original report does not specify
a numerical window length.

---

### Stage 2 — Peak Detection

Human footsteps produce repetitive variations
in the acceleration signal.

Potential step events are identified by
examining local acceleration peaks.

A threshold-based peak condition can be
represented as:

$$
a_f[n]>A_{th}
$$

Where $A_{th}$ is the selected acceleration threshold.

A minimum interval between consecutive peaks
helps reduce multiple detections of the same
motion event.

$$
t_i-t_{i-1}\geq T_{min}
$$

Where:

- $t_i$ is the time of the current peak.
- $t_{i-1}$ is the time of the previous accepted peak.
- $T_{min}$ is the minimum allowed peak interval.

The original experiment used peak analysis
and manual verification to estimate step counts.

---

### Stage 3 — Activity Identification

Different human activities produce different
acceleration signal characteristics.

The activities were investigated using:

- Peak amplitude.
- Peak frequency.
- Peak spacing.
- Signal periodicity.
- Motion intensity.
- Signal regularity.

The experiment used feature-based observation
and comparison rather than a trained machine
learning classification model.

---

## Activity Pattern Analysis

| Feature | Walking | Stair Ascent | Stair Descent |
|---|---|---|---|
| Peak amplitude | Moderate | Relatively high | Variable |
| Peak frequency | Regular | Relatively slower | Irregular |
| Signal pattern | Periodic | Pronounced peaks | Non-uniform |
| Step timing | Relatively uniform | Activity dependent | Variable |
| Motion characteristics | Repetitive | Increased effort | Uneven impacts |

These characteristics describe the qualitative
observations recorded during the experiment.

They may vary with walking speed, smartphone
placement, individual movement patterns, and
measurement conditions.

---

## Experimental Results

### Walking on a Flat Surface

The walking acceleration signal exhibited
repetitive variations associated with footsteps.

Signal smoothing improved the visibility of
individual acceleration peaks.

| Parameter | Result |
|---|---|
| Measurement duration | 24.44 s |
| Recorded samples | 10,033 |
| Sampling frequency | 410 Hz |
| Reported step count | 25 |
| Signal characteristics | Periodic motion |

[View Walking Signal Analysis](Human-Activity-Recognition-Report.pdf#page=12)

---

### Stair Ascent

The stair ascent experiment investigated
acceleration variations while climbing stairs.

The recorded signal exhibited pronounced
motion-related peaks associated with the
stair climbing activity.

| Parameter | Result |
|---|---|
| Measurement duration | 8.93 s |
| Recorded samples | 3,678 |
| Sampling frequency | 411 Hz |
| Reported step count | 8 |
| Signal characteristics | Pronounced acceleration peaks |

[View Stair Ascent Signal Analysis](Human-Activity-Recognition-Report.pdf#page=14)

---

### Stair Descent

The stair descent experiment investigated
acceleration variations while walking downstairs.

The signal exhibited relatively irregular
peak patterns and variations in step timing.

| Parameter | Result |
|---|---|
| Measurement duration | 8.42 s |
| Recorded samples | 3,461 |
| Sampling frequency | 411 Hz |
| Reported step count | 8 |
| Signal characteristics | Variable acceleration peaks |

[View Stair Descent Signal Analysis](Human-Activity-Recognition-Report.pdf#page=13)

---

## Step Count Comparison

| Activity | Duration (s) | Reported Step Count |
|---|---:|---:|
| Walking | 24.44 | 25 |
| Stair Ascent | 8.93 | 8 |
| Stair Descent | 8.42 | 8 |
| **Total** | **41.79** | **41** |

```mermaid
xychart-beta
    title "Reported Step Count by Activity"
    x-axis ["Walking", "Stair Ascent", "Stair Descent"]
    y-axis "Step Count" 0 --> 30
    bar [25, 8, 8]
```

The recorded step counts demonstrate the use
of acceleration peak analysis for basic
human motion measurement.

---

## Derived Step Frequency Analysis

The average step frequency can be estimated
using the reported step count and measurement
duration.

$$
f_{step}=\frac{N_{steps}}{T}
$$

The equivalent average cadence is:

$$
C=\frac{60N_{steps}}{T}
$$

Where:

- $N_{steps}$ is the reported step count.
- $T$ is the measurement duration in seconds.
- $C$ is the estimated cadence in steps per minute.

| Activity | Estimated Step Frequency (Hz) | Estimated Cadence (steps/min) |
|---|---:|---:|
| Walking | 1.02 | 61.37 |
| Stair Ascent | 0.90 | 53.75 |
| Stair Descent | 0.95 | 57.01 |

These values are derived from the reported
step counts and total recording durations.

They represent recording-average estimates,
not independently validated gait measurements.

---

## Engineering Results Summary

| Performance Parameter | Result |
|---|---|
| Sensor configuration | Three-axis MEMS accelerometer |
| Smartphone | Samsung Galaxy S23 |
| Recorded conditions | 4 |
| Dynamic activities | 3 |
| Total recorded samples | 20,430 |
| Total recording duration | 49.78 s |
| Sampling frequency | 407–411 Hz |
| Static acceleration observation | Approximately 9.8 m/s² |
| Reported walking step count | 25 |
| Reported stair ascent step count | 8 |
| Reported stair descent step count | 8 |
| Total reported step count | 41 |
| Activity analysis | Feature-based pattern comparison |
| Quantitative classification accuracy | Not established |

---

## Engineering Observations

- Stationary accelerometer measurements were
  consistent with gravitational acceleration.

- Smartphone orientation influenced the individual
  X, Y, and Z acceleration components.

- Acceleration magnitude simplified the analysis
  of three-axis sensor measurements.

- Signal smoothing improved the visibility
  of motion-related acceleration peaks.

- Walking produced relatively periodic
  acceleration patterns.

- Stair-related activities exhibited variations
  in peak amplitude and regularity.

- Peak analysis enabled basic step count estimation.

- Activity-dependent signal characteristics
  provided a basis for distinguishing the
  recorded human motion patterns.

- Reliable automated activity recognition requires
  additional calibration, algorithm development,
  and quantitative validation.

---

## Measurement Limitations

| Limitation | Potential Effect |
|---|---|
| Raw sensor noise | Introduces unwanted acceleration peaks |
| Smartphone placement | Changes recorded motion characteristics |
| Threshold selection | Influences step detection performance |
| Irregular motion | Complicates peak identification |
| Manual peak verification | Limits repeatability |
| Limited dataset | Restricts generalization |
| Lack of independent ground truth | Prevents quantitative accuracy evaluation |

The experimental dataset demonstrates the
feasibility of basic accelerometer-based activity
analysis but does not establish the performance
of a generalized activity recognition system.

---

## Engineering Workflow

```mermaid
flowchart TD
    A[Accelerometer Characterization] --> B[Experimental Planning]
    B --> C[Real-World Data Acquisition]
    C --> D[CSV / Excel Data Export]
    D --> E[Acceleration Magnitude Calculation]
    E --> F[Signal Smoothing]
    F --> G[Peak Analysis]
    G --> H[Step Count Estimation]
    H --> I[Activity Feature Analysis]
    I --> J[Experimental Comparison]
    J --> K[Engineering Evaluation]
```

---

## Tools and Technologies

| Tool / Technology | Application |
|---|---|
| Samsung Galaxy S23 | Smartphone sensing platform |
| MEMS Accelerometer | Three-axis acceleration measurement |
| Phyphox | Sensor data acquisition |
| Microsoft Excel | Data analysis and visualization |
| CSV | Sensor data storage format |
| Digital Signal Processing | Motion signal analysis |
| Peak Detection | Step count estimation |
| Feature Analysis | Activity pattern identification |

---

## Technical Skills Demonstrated

- MEMS sensor characterization
- Three-axis accelerometer data acquisition
- Digital signal processing
- Acceleration vector analysis
- Sensor data preprocessing
- Signal smoothing
- Peak detection methodology
- Time-domain signal analysis
- Step count estimation
- Feature extraction
- Human activity recognition
- Experimental data visualization
- Measurement limitation analysis
- Technical documentation

---

## Reproducing the Experiment

1. Install Phyphox on a smartphone.
2. Select the accelerometer experiment.
3. Record stationary acceleration measurements.
4. Record acceleration data during walking.
5. Repeat the measurements for stair ascent and descent.
6. Export the acquired data in CSV or Excel format.
7. Calculate the three-axis acceleration magnitude.
8. Apply suitable signal smoothing.
9. Identify motion-related acceleration peaks.
10. Estimate the number of steps.
11. Compare signal features across different activities.

The original technical report and code documentation
provide additional details about the experimental
methodology.

---

## Project Documentation

| Resource | Description |
|---|---|
| [Activity Recognition Code](Activity-Recognition-Code.pdf) | Original code documentation |
| [Technical Project Report](Human-Activity-Recognition-Report.pdf) | Experimental methodology, sensor measurements, signal analysis, and results |

The original code is provided in PDF format.

Raw CSV datasets and executable source files
are not included in the current repository structure.

---

## Repository Structure

```text
04-Accelerometer-Human-Activity-Recognition/
│
├── Activity-Recognition-Code.pdf
├── Human-Activity-Recognition-Report.pdf
└── README.md
```

---

## Potential Applications

- Wearable motion sensing systems
- Fitness and step tracking
- Smartphone-based activity monitoring
- Embedded motion detection
- Human-machine interaction
- Rehabilitation monitoring
- Smart healthcare systems
- IoT-based motion monitoring
- Sensor fusion systems
- Context-aware mobile applications

---

## Future Improvements

- Publish the original CSV accelerometer datasets.
- Provide executable signal processing source code.
- Implement automated peak detection.
- Investigate low-pass and adaptive filtering.
- Optimize peak detection thresholds.
- Evaluate different smartphone placements.
- Collect data from multiple participants.
- Introduce independent ground-truth step counts.
- Extract statistical and frequency-domain features.
- Investigate machine learning classification.
- Evaluate accuracy using a confusion matrix.
- Implement real-time activity recognition.
- Deploy the algorithm on an embedded platform.
- Investigate accelerometer and gyroscope sensor fusion.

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

**Acquire · Process · Analyze · Recognize**

*Transforming physical motion into meaningful digital information.*

</div>
