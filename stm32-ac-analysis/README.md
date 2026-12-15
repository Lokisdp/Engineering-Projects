# AC Analysis and Impedance Estimation on STM32

**Embedded C · STM32F303VCT6 · MATLAB · Signal processing · UART**

A university team project comparing **Goertzel, single-point DFT and finite-record DTFT evaluation** for estimating impedance magnitude and phase from sampled voltage and current signals. The work combines MATLAB-generated reference data, C implementations, and execution on an STM32 microcontroller.

**My contribution:** DFT algorithm development and project documentation.

![STM32 setup and UART demonstration from my team report](assets/embedded-setup.png)

## Project material

- [Read the complete project report](docs/project-report.pdf) — methods, flowcharts, reference comparisons and embedded setup.
- [Explore my DFT C implementation](src/dft_impedance.c) — desktop version with the original project input arrays.
- [Implementation details](docs/SOURCE_NOTES.md) — build behavior, numerical checks and scope.

## Start here

| What would you like to see? | Open |
| --- | --- |
| Build and run my DFT component | [C source](src/dft_impedance.c) |
| Understand source selection and cleanup | [Source notes](docs/SOURCE_NOTES.md) |
| Understand the team experiment | Workflow and results below |

### Run the desktop demonstration

From this folder, with Make and a C compiler installed:

```sh
make run
```

Or compile directly:

```sh
cc -std=c11 -O2 -Wall -Wextra -Wpedantic src/dft_impedance.c -lm -o dft_impedance
./dft_impedance
```

The demonstration prints complex components and estimated impedance at four selected frequencies using the original team input arrays. It requires no MCU connection. This is the component I developed; teammate algorithms are not included as my source.

## Engineering objective

Evaluate the trade-offs between numerical accuracy, execution time and power consumption when analysing selected frequencies on an embedded platform. Bioimpedance was the application context; the documented experiments used a **virtual parallel RC circuit**, rather than measurements on human tissue.

## Workflow

```mermaid
flowchart TD
    A["Virtual parallel RC circuit in MATLAB"] --> B["Multisine voltage and current: 1024 samples"]
    B --> C["C implementations: DFT, Goertzel and DTFT"]
    C --> D["Desktop comparison with MATLAB reference"]
    C --> E["STM32F303VCT6 execution"]
    E --> F["Impedance results over USART1"]
    E --> G["USB supply power observation"]
```

1. **Generate reference inputs.** Model a parallel resistor-capacitor DUT in MATLAB, calculate its complex impedance at four excitation frequencies, and generate corresponding voltage and current samples.
2. **Control spectral leakage.** Adjust excitation frequencies to integer DFT bins so the synthetic record contains complete cycles.
3. **Implement and compare algorithms.** Process the same sampled inputs in C and compare estimated impedance magnitude and phase with MATLAB.
4. **Run on embedded hardware.** Deploy the C implementations to STM32 using STM32CubeIDE and display results in Tera Term over UART.
5. **Observe performance.** Record desktop execution timings and USB supply power on the embedded setup. These are separate measurements, not an MCU runtime benchmark.

## Signal analysis

At each frequency of interest, the algorithms extract complex voltage and current components. Impedance is derived from their ratio:

```math
Z(f)=\frac{V(f)}{I(f)},\qquad |Z|=\frac{|V|}{|I|},\qquad \angle Z=\angle V-\angle I
```

For the virtual parallel RC reference:

```math
Z_{RC}(f)=\left(\frac{1}{R}+j2\pi fC\right)^{-1}
```

### DFT implementation

The DFT contribution evaluates selected frequency bins of the sampled signal:

```math
X[k]=\sum_{n=0}^{N-1}x[n]e^{-j2\pi kn/N}
```

Applying the calculation to both voltage and current gives the components needed for impedance estimation. Evaluating a small set of bins avoids calculating an entire spectrum when only specified excitation frequencies are needed.

### Coherent sampling

The initial excitation frequencies were approximately 1, 2, 5 and 10 kHz. The project aligned them to the analysis bins using:

```math
k=\operatorname{round}\left(\frac{f_{\mathrm{desired}}N}{f_s}\right),
\qquad f_{\mathrm{used}}=\frac{kf_s}{N}
```

With 1024 samples, the final report lists **976.5625, 1953.125, 4980.46875 and 9960.9375 Hz**. This changes the synthetic excitation frequencies to fit the record; it does not eliminate leakage for arbitrary real-world signals.

## Hardware and tools

| Component | Purpose |
| --- | --- |
| STM32F303VCT6 | Execute embedded C implementations |
| MATLAB | Generate synthetic RC-circuit inputs and reference impedance |
| VS Code and a C toolchain | Develop and run desktop implementations |
| STM32CubeIDE | Configure, build, program and debug the STM32 application |
| USART1 and Tera Term | Display impedance magnitude and phase |
| KeWeisi USB multimeter | Observe USB supply power of the hardware setup |

The documented serial configuration is **9600 baud, 8 data bits, no parity and 1 stop bit (8N1)**. The application uses `HAL_UART_Transmit` to send results.

## Learning outcomes

- Studied STM32 communication interfaces, including **SPI and I²C**, as part of exploring the microcontroller's peripherals.
- Applied **UART/USART** communication to transmit analysis results to a serial terminal using `HAL_UART_Transmit`.

## Reported results

My team recorded the following values in the final report. Desktop execution time and STM32 board power were separate experiments.

| Method | Desktop mean execution time, 100 runs | STM32 setup USB power |
| --- | ---: | ---: |
| DFT | 0.90 ms | 0.398 W |
| Goertzel | 0.10 ms | 0.398 W |
| DTFT | 0.82 ms | 0.418 W |

The report's desktop measurements favour Goertzel for execution time in this particular comparison. The USB readings show **equal reported power for DFT and Goertzel**, with a higher reading for DTFT. They do not establish that Goertzel consumed less power than DFT or quantify energy per calculation.

### Accuracy and interpretation

The per-frequency accuracy table compares magnitude error in percent and phase error in degrees against MATLAB. It reports small errors for the synthetic inputs and lower DFT phase error at the listed frequencies.

The report also contains inconsistencies between its per-frequency accuracy table, aggregate summary and conclusions. Those conflicting aggregate figures are not repeated here as verified results. A fresh benchmark would be needed to make a robust ranking across methods.

Other limits of the documented evaluation:

- Desktop timings should not be presented as STM32 execution times.
- USB supply power includes board-level overhead and is not isolated algorithm energy.
- Virtual RC inputs do not establish accuracy on tissue or a complete analog measurement chain.
- Coherent synthetic signals are a controlled validation case; off-bin frequencies, noise and acquisition errors need additional testing.

## Team contributions

| Team member | Responsibility recorded in the final report |
| --- | --- |
| Lokesh Reddy Sodanapalli | DFT algorithm development and documentation |
| Manideep Kalava | Goertzel development and MATLAB signal generation |
| Venkata Naga Kiran Karra | DTFT development, review and final presentation |

The comparison and embedded demonstration were team outcomes.

## Documentation basis and repository status

This project page is based on the submitted **final project documentation** for *Study and implementation of AC analysis methods in STM32*, TU Chemnitz, Chair of Measurement and Sensor Technology, Project Lab Embedded Systems (SS2023). Earlier drafts and the assignment brief were used for context; proposed assignment tasks are not treated as proof of completed experiments.

This folder contains our final report and a buildable desktop version of my DFT component. The report documents execution on STM32; the C example here is intended to make the algorithm easy to inspect and run without hardware.

[Back to Engineering Projects](../README.md)

