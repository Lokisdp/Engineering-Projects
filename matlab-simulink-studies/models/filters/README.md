# Filters and Signal Conditioning

**My MATLAB / Simulink learning exercises**

I studied how active and passive networks shape a signal. My models combine sources, resistive / capacitive components, op-amp circuitry where applicable, voltage sensing and scopes.

![Saved model structure](../../assets/filters-model.png)

*Functional overview based on my saved model, not a simulation result.*

## Open the files

- [Active band-pass filter](Active_Band_Pass_filter.slx)
- [Active low-pass filter](Active_Low_pass_filter.slx)
- [Passive low-pass filter](passive_low_pass_filter.slx)

## What to inspect

Change one component value at a time, inspect the output, and relate the change to the expected cutoff or passband. No frequency-response measurement is claimed by this diagram.

## Tools and setup

MATLAB / Simulink R2022b; physical circuit models additionally use Simscape-related libraries. The `.slx` files retain the original configurations. Download a model and open it in MATLAB to inspect and execute it.

[All models](../../README.md) · [Engineering projects](../../../README.md)
