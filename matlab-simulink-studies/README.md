# MATLAB / Simulink Circuit and Logic Models

**MATLAB R2022b · Simulink · Simscape · Analog circuits · Signal conditioning**

I built and studied these models while learning circuit simulation through university work and online courses, including Udemy. The collection covers how signals are amplified, filtered, rectified, sampled and processed by logic.

![Structure of my active low-pass filter model](assets/filters-model.png)

*Functional overview based on my saved model; open the `.slx` file for the complete implementation.*

## Choose a topic

| Topic | Models | What I explored |
| --- | --- | --- |
| [Filters](models/filters/README.md) | Active band-pass, active low-pass, passive low-pass | How circuit structure and components shape frequency response |
| [Amplifiers](models/amplifiers/README.md) | Inverting and non-inverting op-amp circuits | Gain, polarity and feedback |
| [Rectification](models/rectification/README.md) | Full-wave model | Converting an alternating waveform |
| [Conversion](models/conversion/README.md) | ADC model | Sampling, conversion blocks and signal observation |
| [Fundamentals](models/fundamentals/README.md) | Introductory circuit and Boolean model | Block connections, scopes and logic operations |

## Run a model

Download / clone the repository and open one of the `.slx` files in MATLAB. From this folder, for example:

```matlab
open_system('models/filters/Active_Low_pass_filter.slx')
```

The models were saved in **R2022b**. Circuit models use Simscape and, in some cases, Simscape Electrical blocks; missing toolbox libraries must be installed before running. Inspect component settings and solver configuration, then run the model and open its scopes. They have not been re-executed in MATLAB during this documentation update.

## What I learned

I learned to assemble a model from functional and physical components, configure the stimulus, connect measurement blocks, and compare the expected circuit behavior with the signals shown in a scope. The functional previews help navigate the implementation; the `.slx` files contain the actual parameter values and connections.

These are **course-based learning exercises**, not independent product inventions. The selected model files were saved under my account; the audio equalizer and garage-door examples supplied with another creator's metadata are not represented here as my own designs.

[Engineering projects](../README.md) · [Related measurement labs](../embedded-labs/sensor-measurement/README.md)
