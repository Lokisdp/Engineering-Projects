# Operational-Amplifier Models

**My MATLAB / Simulink learning exercises**

I modelled amplifier configurations to study feedback, signal gain and output polarity. These models complement my physical op-amp laboratory work.

![Saved model structure](../../assets/amplifiers-model.png)

*Functional overview based on my saved model, not a simulation result.*

## Open the files

- [Inverting amplifier](Inverting_Amplifier.slx)
- [Non-inverting amplifier](Non_Inverting_Amplifier.slx)

## What to inspect

For an ideal inverting configuration, gain is −Rf/Rin; for the non-inverting configuration it is 1 + Rf/Rin. Check the actual model components and the selected op-amp behavior before comparing traces.

## Tools and setup

MATLAB / Simulink R2022b; physical circuit models additionally use Simscape-related libraries. The `.slx` files retain the original configurations. Download a model and open it in MATLAB to inspect and execute it.

[All models](../../README.md) · [Engineering projects](../../../README.md)
