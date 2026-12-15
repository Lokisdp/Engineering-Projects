# MATLAB and Simulink Studies

![Study areas](assets/overview.svg)

**Learning collection** of circuit and logic models saved during my MATLAB / Simulink studies. These are course-based exercises, not independent product designs. The selected files identify my local account (`sdplo`) as creator; that metadata supports file selection but does not establish that the teaching concepts are original.

## Browse the models

| Model | Learning focus |
| --- | --- |
| [Active band-pass filter](models/filters/Active_Band_Pass_filter.slx) | Explore an active circuit that passes a selected frequency band. |
| [Active low-pass filter](models/filters/Active_Low_pass_filter.slx) | Study active low-pass circuit response. |
| [Passive low-pass filter](models/filters/passive_low_pass_filter.slx) | Study passive low-pass filtering. |
| [Inverting amplifier](models/amplifiers/Inverting_Amplifier.slx) | Explore an op-amp circuit with inverted output polarity. |
| [Non-inverting amplifier](models/amplifiers/Non_Inverting_Amplifier.slx) | Explore an op-amp circuit without output polarity inversion. |
| [Full-wave rectifier](models/rectification/Full_wave.slx) | Explore conversion of an AC waveform using rectification. |
| [ADC model](models/conversion/ADC_Model.slx) | Explore sampling and analog-to-digital conversion blocks. |
| [Introductory model](models/fundamentals/Example1.slx) | Introductory Simulink / circuit-model exercise. |
| [Boolean logic exercise](models/fundamentals/THree_1s.slx) | Study a model built from constants, a demultiplexer and logic operators. |

## Open a model

1. Clone or download this repository.
2. Start MATLAB / Simulink. The selected models were last saved in **R2022b**.
3. Open an `.slx` file using the model links or MATLAB's `open_system` command.
4. Check the solver settings, component parameters and scopes before running.

```matlab
open_system('models/filters/Active_Low_pass_filter.slx')
```

Run the command from this collection's directory. Circuit models use Simscape-related blocks; the required libraries must be installed. Exact toolbox requirements and execution have not been verified in MATLAB in this repository update.

## Learning context

Studied through university learning and online coursework, including Udemy. Individual course titles are not recorded in this collection. Models retaining another creator's metadata, backup copies and externally supplied examples were not published here. The original model files are unchanged; the organisation and descriptions are new.

[Back to projects](../README.md)
