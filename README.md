# Op-Amp-Based Flow Measurement Sensor Module

This repository contains the LTspice schematic and design documentation for a two-stage op-amp signal-conditioning circuit developed as part of an Op-Amp-based flow-measurement project.

## Signal-conditioning chain

1. **Differential amplifier (U1):** amplifies the difference between two input signals.
2. **RC low-pass filter (R5, C1):** attenuates higher-frequency components.
3. **Non-inverting amplifier (U2):** provides a second amplification stage.

## Circuit files

- `Differntial pressure sensor output to input for dpa.asc` — editable LTspice schematic.
- `ltspice-schematic.webp` — schematic preview.
- `design-notes.md` — component values, calculations, and simulation inputs.
- `circuit-description.md` — explanation of the circuit stages and signal path.

## Open the schematic

Open the `.asc` file using **LTspice**. The schematic uses LTspice's `UniversalOpAmp` symbol for both amplifier stages.

The transient command in the schematic is:

```text
.tran 0.1
```

## Simulation input sources

The schematic defines two behavioral voltage sources:

```text
V1 = 0.028*sin(2*pi*100*time) + 0.005*sin(2*pi*1000*time)
V2 = 0.048*sin(2*pi*100*time) + 0.005*sin(2*pi*1000*time)
```

These are simulation stimuli representing low-frequency signals with an added higher-frequency component. They should not be interpreted as measured sensor data.

## Scope and limitations

- This repository contains the supplied LTspice schematic and documentation derived from it.
- The amplifier symbols are generic `UniversalOpAmp` models; the schematic does not identify a specific physical op-amp IC.
- The schematic uses ±5 V amplifier supplies.
- An Arduino/ATmega328P firmware source file was not included because no original `.ino` file was supplied.
- The bipolar analog output must be checked and conditioned to remain within the microcontroller ADC's permitted input range before any physical connection.
- No claim of successful hardware validation or measured flow-rate accuracy is made by this repository.

## Project status

**Included:** editable circuit schematic and design documentation.

**Not included:** original Arduino firmware, physical PCB files, or independently verified hardware calibration data.
