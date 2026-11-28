
# High-Side Current-Sense Amplifier & CMRR Optimization

## Project Overview

Designed and simulated an LM358-based high-side current-sense
amplifier in NI Multisim to investigate precision analog
measurement, resistor-ratio mismatch, common-mode rejection,
offset compensation and current-sensing linearity.

The circuit measures load current through a 0.1 Ω high-side
shunt resistor and converts the differential shunt voltage
into a proportional output voltage.

## Objectives

- Design a high-side current-sense amplifier.
- Achieve a nominal differential gain of 10 V/V.
- Obtain a current-sensing sensitivity of 1 V/A.
- Investigate the effect of resistor mismatch on CMRR.
- Optimize CMRR through precision potentiometer trimming.
- Implement numerical offset compensation.
- Characterize gain, accuracy and linearity.

## Tools and Components

- NI Multisim
- LM358AD operational amplifier
- DC power supplies
- Precision resistors
- 10 kΩ potentiometer
- SPST switch
- Digital multimeters

## Circuit Specifications

| Parameter | Value |
|---|---|
| Bus voltage | 12 V |
| Op-amp supply | ±15 V |
| Shunt resistance | 0.1 Ω |
| R1, R2 | 10 kΩ |
| R3 | 95 kΩ |
| R4 | 100 kΩ |
| R5 | 10 kΩ potentiometer |
| Potentiometer setting | 48.82% |
| Effective R3 + R5 | 100.118 kΩ |
| Nominal differential gain | 10 V/V |
| Nominal sensitivity | 1 V/A |

## Circuit Schematic

![Circuit Schematic](Images/Circuit_Schematic.png)

## Working Principle

The high-side shunt resistor produces a differential voltage
proportional to the load current.

    Vshunt = Iload × Rshunt

For the nominally matched difference amplifier:

    Ad = R4 / R2 = 10 V/V

    Vout_ideal = Ad × Vshunt

Therefore:

    Vout_ideal = 10 × 0.1 × Iload
    Vout_ideal = 1 × Iload

The nominal current-sensing sensitivity is 1 V/A.

Practical output deviations arise from resistor-ratio
mismatch, op-amp offset, finite common-mode rejection
and other non-idealities.

## Experimental Methodology

1. Designed and simulated the high-side sensing circuit.
2. Verified load current, shunt voltage and amplifier output.
3. Characterized differential gain and zero-load offset.
4. Introduced controlled resistor mismatches from -5% to +5%.
5. Measured common-mode gain and effective DC CMRR.
6. Performed fine resistance optimization.
7. Implemented potentiometer-based resistor-ratio trimming.
8. Applied numerical zero-load offset compensation.
9. Verified current-sensing linearity and measurement error.

## Resistor Mismatch Analysis

The following measurements were recorded at a bus voltage
of 12 V with the load switch open.

| R3 (kΩ) | Mismatch | Output (mV) |
|---:|---:|---:|
| 95 | -5% | -607.576 |
| 99 | -1% | -146.343 |
| 99.9 | -0.1% | -47.192 |
| 100 | 0% | -36.275 |
| 100.1 | +0.1% | -25.379 |
| 101 | +1% | 71.809 |
| 105 | +5% | 485.347 |

The results demonstrate the strong dependence of
common-mode rejection on resistor-ratio matching.

## CMRR Characterization

Common-mode gain was calculated using the output voltage
variation between bus voltages of 4 V and 12 V.

    Acm = ΔVout / ΔVcm

    CMRR = 20 log10(Ad / |Acm|)

| Effective resistance | Endpoint DC CMRR |
|---|---:|
| 105 kΩ | 47.45 dB |
| 101 kΩ | 62.01 dB |
| 100 kΩ | 79.39 dB |
| 100.1 kΩ | 95.64 dB |
| 100.118 kΩ | 135.14 dB |

![CMRR Comparison](Graphs/CMRR_Comparison.png)

## Potentiometer-Based CMRR Optimization

The original 100 kΩ resistor was replaced by a 95 kΩ
fixed resistor and a 10 kΩ potentiometer in series.

The potentiometer was adjusted to 48.82% in the selected
wiring orientation, producing an effective resistance
of approximately 100.118 kΩ.

This intentional resistor-ratio adjustment compensated
for the modeled circuit's common-mode error.

## Common-Mode Voltage Sweep

| Bus voltage (V) | Before (mV) | After (mV) |
|---:|---:|---:|
| 4 | -27.690 | -23.405 |
| 6 | -29.780 | -23.353 |
| 8 | -31.907 | -23.336 |
| 10 | -34.072 | -23.358 |
| 12 | -36.275 | -23.419 |

![Common Mode Response](Graphs/Common_Mode_Response.png)

![Calibrated Response](Graphs/Calibrated_Response.png)

### Calibration Results

- Initial endpoint DC CMRR: 79.39 dB
- Optimized endpoint DC CMRR: 135.14 dB
- Endpoint CMRR improvement: 55.75 dB
- Full-sweep span-equivalent rejection: 119.68 dB
- Peak-to-peak output variation before trimming: 8.585 mV
- Peak-to-peak output variation after trimming: 83 µV
- Common-mode output variation reduction: 99.03%

## Offset Compensation

The measured zero-load output at 12 V after CMRR
optimization was -23.419 mV.

Numerical offset compensation was applied using:

    Vcorrected = Vmeasured - Voffset

    Vcorrected = Vmeasured + 23.419 mV

This removes the zero-load measurement error at the
calibration point without modifying the analog output.

## Current-Sensing Linearity

The circuit was tested using different load resistances
while maintaining a constant 12 V bus voltage.

| Load | Current (mA) | Shunt (mV) | Raw output (mV) | Corrected (mV) |
|---|---:|---:|---:|---:|
| Open | 0 | 0 | -23.419 | 0 |
| 120 Ω | 99.917 | 10.002 | 76.484 | 99.903 |
| 60 Ω | 199.667 | 19.977 | 176.222 | 199.641 |
| 40 Ω | 299.251 | 29.936 | 275.793 | 299.212 |
| 24 Ω | 497.923 | 49.803 | 474.440 | 497.859 |
| 15 Ω | 794.696 | 79.480 | 771.175 | 794.594 |
| 12 Ω | 991.726 | 99.183 | 968.180 | 991.599 |
| 6 Ω | 1967 | 196.727 | 1944 | 1967.419 |

![Current Linearity](Graphs/Current_Linearity.png)

## Gain and Error Analysis

Least-squares regression of the compensated output
against the measured shunt voltage yielded:

    Differential gain = 10.00085 V/V

    Fitted gain error = 0.00855%

Regression against measured load current yielded:

    Current sensitivity = 1.000184 V/A

    R² = 0.999999963

    Maximum observed current error = 0.419 mA

    Maximum relative current error ≈ 0.0213%

![Current Measurement Error](Graphs/Current_Measurement_Error.png)

## Final Performance Summary

| Parameter | Result |
|---|---:|
| Nominal differential gain | 10 V/V |
| Fitted differential gain | 10.00085 V/V |
| Fitted gain error | 0.00855% |
| Current sensitivity | 1.000184 V/A |
| Tested current range | 0–1.967 A |
| Initial endpoint DC CMRR | 79.39 dB |
| Optimized endpoint DC CMRR | 135.14 dB |
| Full-sweep equivalent rejection | 119.68 dB |
| Common-mode variation reduction | 99.03% |
| Raw zero-load offset | -23.419 mV |
| Compensated offset at 12 V | 0 mV |
| Linearity (R²) | 0.999999963 |
| Maximum observed relative current error | 0.0213% |

## Applications

- Battery current monitoring
- Power supply current sensing
- Industrial current measurement
- Overcurrent detection systems
- Power management circuits
- Precision analog instrumentation

## Key Learning Outcomes

- Differential amplifier design
- High-side resistive current sensing
- Resistor-ratio matching
- Common-mode rejection ratio (CMRR)
- Op-amp non-idealities
- Precision resistor trimming
- Offset and gain error analysis
- Analog circuit characterization
- Linear regression and measurement error analysis

## Limitations

- All results are based on NI Multisim simulations.
- The optimized CMRR is an effective circuit-level endpoint
  DC measurement, not the intrinsic CMRR of the LM358.
- Offset compensation is numerical, not an analog
  offset-correction circuit.
- Temperature drift, noise, AC CMRR and physical component
  tolerances have not been characterized.
- Measurement accuracy is limited by recorded display
  precision, particularly at the highest current.

## Conclusion

The LM358-based high-side current-sense amplifier was
successfully designed and characterized in NI Multisim.

Precision resistor-ratio trimming reduced common-mode
output variation by 99.03%, while numerical offset
compensation improved current measurement accuracy.

The calibrated circuit demonstrated near-unity current
sensitivity and excellent simulated linearity over a
tested range of 0–1.967 A.

The project highlights the importance of resistor matching,
common-mode rejection and calibration in precision analog
measurement systems.

## Author

Kshitiz Sinha

Electronics and Communication Engineering

BIT Mesra
