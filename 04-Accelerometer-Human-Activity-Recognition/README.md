# Human Activity Recognition Using Smartphone Accelerometer

## Project Overview

This project explores human activity recognition and step
detection using a smartphone's built-in three-axis accelerometer.

Real-world acceleration data was collected using Phyphox
and analyzed through signal preprocessing, acceleration
magnitude calculation, smoothing, and peak analysis.

The project investigates the motion characteristics of
walking, stair ascent, and stair descent.

## Objectives

- Understand the working principle of MEMS accelerometers.
- Analyze static and dynamic accelerometer responses.
- Collect real-world three-axis acceleration data.
- Process raw sensor signals using signal processing techniques.
- Detect footsteps through acceleration peak analysis.
- Differentiate human activities based on motion characteristics.
- Evaluate practical measurement errors and limitations.

## Hardware and Software

| Component | Specification |
|---|---|
| Smartphone | Samsung Galaxy S23 |
| Sensor | Three-axis MEMS Accelerometer |
| Data Acquisition | Phyphox |
| Data Analysis | Microsoft Excel |
| Sampling Rate | 407–411 Hz |
| Dataset Format | CSV / Excel |
| Motion Activities | Walking, Stair Ascent, Stair Descent |

## System Architecture

Smartphone Accelerometer
→ Raw Data Acquisition
→ Signal Preprocessing
→ Acceleration Magnitude Calculation
→ Signal Smoothing
→ Peak Detection
→ Activity Classification

## Working Principle

An accelerometer measures acceleration along three
orthogonal axes: X, Y, and Z.

The measured acceleration includes gravitational
and motion-induced components.

The resultant acceleration magnitude is calculated as:

$$
|a| = \sqrt{a_x^2+a_y^2+a_z^2}
$$

Combining the three axes reduces dependency on
smartphone orientation and provides a single
signal representing overall acceleration magnitude.

## Static Accelerometer Testing

The smartphone was tested under stationary conditions
to verify its response to gravitational acceleration.

| Parameter | Measured Value |
|---|---|
| X-axis Acceleration | 0.22 m/s² |
| Y-axis Acceleration | 0.14 m/s² |
| Z-axis Acceleration | 9.82 m/s² |
| Resultant Acceleration | 9.82 m/s² |

The measured acceleration was close to the expected
gravitational acceleration of 9.81 m/s².

Changing the smartphone orientation redistributed
the gravitational acceleration across the sensor axes.

## Dataset Collection

Accelerometer data was collected under four
different operating conditions.

| Activity | Duration (s) | Samples | Sampling Rate (Hz) |
|---|---:|---:|---:|
| Stationary | 7.99 | 3258 | 407 |
| Walking | 24.44 | 10033 | 410 |
| Stair Ascent | 8.93 | 3678 | 411 |
| Stair Descent | 8.42 | 3461 | 411 |
| Total | 49.78 | 20430 | — |

## Signal Processing Methodology

### 1. Data Acquisition

Three-axis acceleration data was recorded using
Phyphox and exported in CSV and Excel formats.

### 2. Signal Preprocessing

The acceleration magnitude was calculated from
the X, Y, and Z-axis measurements.

Signal smoothing was used to improve signal clarity
and reduce unwanted fluctuations.

### 3. Peak Detection

Acceleration peaks associated with footsteps
were identified from the processed signal.

The peak detection methodology considers:

- Acceleration amplitude
- Peak threshold
- Minimum interval between consecutive peaks
- Signal periodicity

These characteristics help distinguish footsteps
from unwanted fluctuations.

### 4. Activity Classification

Activities were differentiated by analyzing
acceleration amplitude, peak frequency,
and motion regularity.

| Activity | Observed Signal Characteristics |
|---|---|
| Stationary | Nearly constant acceleration |
| Walking | Repeated and relatively periodic peaks |
| Stair Ascent | Pronounced acceleration variations |
| Stair Descent | Variable peak amplitudes and intervals |

## Experimental Results

| Activity | Duration (s) | Reported Step Count |
|---|---:|---:|
| Walking | 24.44 | 25 |
| Stair Ascent | 8.93 | 8 |
| Stair Descent | 8.42 | 8 |
| Total | 41.79 | 41 |

The recorded acceleration signals exhibited
different characteristics for each activity.

Walking produced repeated acceleration peaks,
while stair-related activities exhibited more
pronounced or variable acceleration patterns.

## Key Findings

- Collected 20,430 accelerometer samples.
- Analyzed approximately 49.78 seconds of sensor data.
- Verified static gravitational acceleration near 9.82 m/s².
- Evaluated sensor data at sampling rates of 407–411 Hz.
- Identified 41 steps across three motion recordings.
- Investigated acceleration-based activity recognition.
- Analyzed practical noise and sensor orientation effects.

## Source Code

[View Activity Recognition Code](Code/Activity-Recognition-Code.pdf)

## Dataset

The dataset consists of three-axis acceleration
measurements collected during stationary conditions,
walking, stair ascent, and stair descent.

## Limitations

- Variations in smartphone placement and orientation.
- Noise in raw accelerometer measurements.
- Sensitivity to peak detection thresholds.
- Irregular motion patterns during stair descent.
- Limited dataset size.
- Limitations associated with manual peak counting.
- No independently validated classification accuracy.

## Future Improvements

- Implement automated peak detection using Python.
- Apply digital low-pass and Butterworth filters.
- Extract time-domain and frequency-domain features.
- Perform Fast Fourier Transform (FFT) analysis.
- Develop machine learning-based activity classifiers.
- Integrate accelerometer and gyroscope data.
- Collect larger datasets from multiple participants.
- Evaluate classification accuracy using a confusion matrix.
- Develop a real-time activity recognition system.

## Applications

- Fitness and activity tracking
- Smartphone pedometers
- Wearable electronics
- Healthcare monitoring
- Human motion analysis
- Embedded sensor systems
- IoT-based activity monitoring

## Tools and Technologies

- MEMS Accelerometers
- Phyphox
- Microsoft Excel
- Digital Signal Processing
- Sensor Data Acquisition
- Time-Domain Analysis
- Peak Detection
- Activity Recognition
- Experimental Data Analysis

## Project Documentation

[View Complete Project Report](Documentation/Human-Activity-Recognition-Report.pdf)

The report includes accelerometer theory, static and
dynamic sensor testing, dataset collection, signal
processing methodology, step counting results,
and experimental observations.

## Conclusion

This project demonstrates the application of smartphone
accelerometer data for human motion analysis and basic
activity recognition.

The experimental results highlight the potential of
MEMS sensors and signal processing techniques for
step detection and activity monitoring applications.

Further automation, calibration, and larger datasets
can improve the reliability of the recognition system.

## Author

**Sahil Raj**

Electronics Systems | IIT Madras

Developed as part of the Sensors Lab coursework.
