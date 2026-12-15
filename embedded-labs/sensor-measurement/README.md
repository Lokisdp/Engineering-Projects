# Smart Sensor Systems: Circuits and Measurement

**Oscilloscope · Signal generator · Operational amplifiers · Filtering · LabVIEW coursework**

These labs strengthened my practical understanding of the analog signals that an embedded system must acquire and interpret. I prepared circuit calculations and worked with my group on operational-amplifier experiments, comparing expected behavior with observations.

## Tools and technologies I learned

| Technology | How it connects to my studies |
| --- | --- |
| Oscilloscope / DSO | Observe waveforms, gain, distortion and time-domain behavior |
| Signal generator | Apply sinusoidal inputs to amplifier experiments |
| OP07CP, LM741 and AD817AN op-amps | Study real-device limitations and slew-rate behavior |
| Active / passive filters | Study noise reduction, cutoff behavior and anti-aliasing requirements |
| LabVIEW | Studied graphical signal-processing / measurement concepts in coursework; this folder contains reports, not a `.vi` application |
| MATLAB / Simulink | Explore related circuit models in my [simulation collection](../../matlab-simulink-studies/README.md) |

## Operational-amplifier experiments

My group investigated comparator behavior without negative feedback, inverting amplification, a differential configuration and slew-rate limitations. One exercise used **R1 = 50 kΩ and R2 = 100 kΩ** for an intended inverting gain of −2, with a 1 kHz sinusoidal input.

![Handwritten inverting-amplifier analysis from my group report](assets/opamp-calculation.png)

For an ideal inverting amplifier, the expected relationship is `Vout / Vin = −Rf / Rin`. The lab helped me distinguish that ideal calculation from practical limits such as saturation and slew rate. The report contains our setup notes, calculations and waveform material; not every preparatory question has a complete numerical answer.

## Filter and oscilloscope preparation

I worked through noise sources, low-pass / high-pass / band-pass / band-stop behavior, second-order filtering, sensor-signal conditioning and anti-aliasing questions. These were preparatory studies; the PDF is an original learning record rather than a validated circuit-design guide.

## Reports and calculations

- [Filter / DSO preparatory work](reports/01-filters-oscilloscope-preparation.pdf) — individual submission.
- [Operational-amplifier preparation](reports/02-opamp-preparation.pdf) — individual calculations and notes.
- [Operational-amplifier laboratory report](reports/03-opamp-lab.pdf) — group experiment and supporting work.

**Group credit:** operational-amplifier practical work with **Kiran Karra, Kalava Manideep and Bavly Mikhail**. My individual preparatory reports are identified separately. Original student numbers are removed. A separate DFM report credited to other students is not included as my work.

[All laboratory work](../README.md) · [Engineering projects](../../README.md)
