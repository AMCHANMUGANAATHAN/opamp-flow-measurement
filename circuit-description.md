# Circuit Description

## Overview

The supplied LTspice design conditions two input voltage signals through a differential amplifier, a passive RC low-pass filter, and a non-inverting amplifier.

## Stage 1 — Differential amplifier (U1)

- U1 is an LTspice `UniversalOpAmp`.
- R1 and R2 are 1 kΩ.
- R3 and R4 are 100 kΩ.
- The resistor ratios set a differential gain magnitude of 100 for the intended matched-resistor differential configuration.
- U1 is powered from +5 V and -5 V.

The two behavioral voltage sources V1 and V2 provide the input signals used in transient simulation.

## Stage 2 — RC low-pass filter

- R5 = 10 kΩ.
- C1 = 0.1 µF.
- The nominal cutoff frequency is approximately 159.15 Hz.

The filter reduces higher-frequency content relative to the lower-frequency signal. A first-order RC filter has a gradual roll-off, so residual 1 kHz content may remain.

## Stage 3 — Non-inverting amplifier (U2)

- U2 is an LTspice `UniversalOpAmp`.
- R6 = 1 kΩ.
- R7 = 1 kΩ.
- The nominal closed-loop gain is 2.
- U2 is powered from +5 V and -5 V.

## Simulation setup

The supplied schematic uses transient analysis for 0.1 seconds and the behavioral source expressions documented in `design-notes.md`.

## Interface caution

The simulated circuit has bipolar supplies and may produce a bipolar output. An Arduino UNO's analog input is not a bipolar input. Do not connect the op-amp output directly to the microcontroller until the signal has been appropriately level-shifted, limited, and verified against the ADC electrical limits.
