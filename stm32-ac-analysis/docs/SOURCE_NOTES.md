# Source selection and changes

## Included

`src/dft_impedance.c` is curated from `LAB/PLES/DFTFilter.c`. The final group report credits Lokesh Reddy Sodanapalli with DFT development and documentation. The sample arrays are shared test data from that team project, not new measurements.

## Changes for publication

- Normalized line endings and used an explicit `main(void)` signature.
- Marked the transform input as read-only.
- Added a sample-count check and a guard against an unusable current magnitude before division.
- Added a Makefile and kept generated executables outside source control.

The DFT mathematics and supplied sample values are retained. The demo rounds requested frequencies to DFT bins; it does not evaluate arbitrary off-bin frequencies exactly. The embedded arrays are fixed-size, so the count check does not detect missing initializers in future edits.

## Excluded

Goertzel and DTFT implementations and the MATLAB generator are assigned to teammates by the report. They are described in the team comparison but not uploaded as my code. Duplicate experimental files, executables, personal documents and instructor material are excluded.

The published C file is a desktop demonstration of the DFT component. It is not a complete STM32CubeIDE firmware package. The report documents the STM32 deployment separately.

## Verification

The published demonstration is compiled and executed with a host C compiler. An additional known-input check uses bin-aligned sinusoidal voltage and current with a 100-ohm ratio and confirms 100 ohms with zero phase to within numerical tolerance. The archived example arrays are not established as the exact reference-RC dataset used in the report. This verifies buildability and output generation, not reproduction of the original accuracy or performance tables. Hardware, MATLAB and Simulink have not been executed for this update.
