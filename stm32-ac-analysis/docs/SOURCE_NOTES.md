# DFT Implementation and Run Notes

I developed the DFT component in our three-person AC-analysis project. The final report credits me with DFT development and documentation; Manideep Kalava developed Goertzel and the MATLAB signal generator, and Venkata Naga Kiran Karra developed DTFT.

## What the program does

1. Read the fixed voltage and current sample arrays embedded in the C file.
2. Select the nearest DFT bin for each requested frequency.
3. Accumulate real and imaginary components for voltage and current.
4. Calculate impedance magnitude from their magnitude ratio and phase from their phase difference.
5. Print the result for each requested frequency.

The frequency is mapped using `k = round(f * N / fs)`. Requested and bin-aligned frequencies therefore need to be distinguished when comparing results.

## Source and current checks

The desktop example is based on my original `DFTFilter.c`. The mathematical calculation and sample values are retained. The source now uses a read-only input pointer, explicit `main(void)`, a sample-count comparison and a guard against division by an unusable current component. The fixed-size arrays mean the count check does not detect missing initializers.

The file compiles and runs with a host C compiler. A bin-aligned sinusoidal test with a 100-ohm voltage/current ratio also confirms the DFT calculation returns 100 ohms and zero relative phase within numerical tolerance. This is separate from the archived example arrays, which have not been established as the exact reference-RC dataset used in the report.

## Reading the results

Use the output to inspect the implementation. Do not equate its current desktop execution with STM32 timing, or board USB power with algorithm energy. The original report is the record of our team experiment; its conflicting aggregate accuracy values are discussed on the project page.

[Project overview](../README.md) · [Complete project report](project-report.pdf)
