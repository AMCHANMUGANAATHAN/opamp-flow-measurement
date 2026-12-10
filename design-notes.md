# Design Notes

## 1. Circuit topology

The supplied LTspice schematic contains three signal-conditioning sections:

- U1: differential amplifier
- R5 and C1: passive RC low-pass filter
- U2: non-inverting amplifier

Both op-amp stages use the LTspice `UniversalOpAmp` symbol and are supplied from +5 V and -5 V rails.

## 2. Component values from the `.asc` file

| Component | Value |
|---|---:|
| R1 | 1 kΩ |
| R2 | 1 kΩ |
| R3 | 100 kΩ |
| R4 | 100 kΩ |
| R5 | 10 kΩ |
| C1 | 0.1 µF |
| R6 | 1 kΩ |
| R7 | 1 kΩ |
| U1 supply | +5 V / -5 V |
| U2 supply | +5 V / -5 V |

## 3. Differential amplifier

With matched resistor ratios, the differential-stage gain magnitude is:

\[
A_{v1}=\frac{R_3}{R_1}=\frac{100\text{ k}\Omega}{1\text{ k}\Omega}=100
\]

The intended differential operation is to amplify the difference between the two input signals. The output polarity depends on which input is connected to each op-amp input; refer to the actual schematic wiring when interpreting the waveform.

## 4. RC low-pass filter

The filter uses R5 = 10 kΩ and C1 = 0.1 µF.

\[
f_c=\frac{1}{2\pi R_5 C_1}
\]

\[
f_c=\frac{1}{2\pi(10,000)(0.1\times10^{-6})}
\approx159.15\text{ Hz}
\]

This is a first-order low-pass filter. It attenuates frequencies above its cutoff; it does not remove all high-frequency noise completely.

## 5. Non-inverting amplifier

The second-stage gain is:

\[
A_{v2}=1+\frac{R_7}{R_6}
=1+\frac{1\text{ k}\Omega}{1\text{ k}\Omega}=2
\]

The nominal overall differential gain magnitude, before considering filter attenuation and practical op-amp behavior, is therefore 100 × 2 = 200.

## 6. Behavioral input sources from the schematic

```text
V1 = 0.028*sin(2*pi*100*time) + 0.005*sin(2*pi*1000*time)
V2 = 0.048*sin(2*pi*100*time) + 0.005*sin(2*pi*1000*time)
```

- Fundamental component: 100 Hz
- Added higher-frequency component: 1 kHz
- Fundamental amplitudes: 28 mV and 48 mV
- Added component amplitude: 5 mV for each source
- Transient analysis directive: `.tran 0.1`

These are configured simulation inputs, not recorded measurements from a physical pressure sensor.

## 7. Important implementation checks

1. Confirm the op-amp model's input common-mode and output-swing limits under ±5 V supplies.
2. Inspect the simulated output peak and minimum voltages.
3. Before connecting to an Arduino UNO ADC, ensure the analog signal is within the ADC's allowed range and does not go below ground.
4. Validate the sensor's actual transfer function and offset from its datasheet and calibration measurements.
5. Keep simulated results, calculated examples, and physical measurements clearly distinguished.

## 8. Source-file fidelity

The component values, behavioral source expressions, supply values, and transient command in these notes were transcribed from the supplied LTspice `.asc` file. No replacement circuit or unprovided firmware has been added.
