# Digital Systems Design

**SpecScribe · ModelSim · SystemC · VHDL · CatapultC**

I worked through a sequence of digital-design labs: reviewing a specification, expressing behavior as a state machine, modelling dataflow, studying a synchronous prediction module and exploring hardware synthesis. The particle-filter examples connected algorithm behavior with communication, timing and hardware-resource decisions.

## 1. Specification and finite-state-machine design

I reviewed the setup-component specification for ambiguities and missing timing / verification information. I then modelled states, ports, variables and guarded transitions in **SpecScribe**, and documented the resulting **ModelSim** waveform over a 600 ns simulation window.

![My lab report: SpecScribe transitions and ModelSim waveform](assets/fsm-modelsim.png)

**Individual submission.** [Open the FSM / SpecScribe report](reports/01-fsm-specscribe.pdf).

## 2. SystemC dataflow and timing exploration

With my lab partner, I studied untimed-functional and timed-functional models of updater / resampler components. The exercises covered `SC_THREAD`, `SC_METHOD`, FIFO communication and the consequences of timing assumptions.

| Assumption | Recorded setup time | Recorded cycle time |
| --- | ---: | ---: |
| 1 | 7500 ns | 5005 ns |
| 2 | 7500 ns | 7500 ns |
| 3 | 7500 ns | 7500 ns |
| 4 | 7500 ns | 7500 ns |

These are the values in our lab report, not measurements from a new simulation. [Open the SystemC report](reports/02-systemc-dataflow.pdf).

## 3. Synchronous prediction in VHDL

The prediction-module exercise developed my understanding of clocked processes and concurrent assignments. Our preparation separated particle splitting, motion-model application and border checking into three clocked stages, with coordinate merging assigned concurrently. [Open the VHDL report](reports/03-vhdl-prediction.pdf).

## 4. High-level synthesis with CatapultC

I studied how algorithmic descriptions become RTL and how pipelining or unrolling affects throughput and area. Our optimization table captures the practical trade-off: fewer throughput cycles required more hardware resources.

![Throughput-cycle comparison from my group report](assets/hls-cycles.png)

| Optimization | Throughput cycles | Reported total area |
| --- | ---: | ---: |
| Baseline | 34 | 4599 |
| Pipelining | 19 | 5268 |
| 2x unrolling | 18 | 7892 |
| 4x unrolling | 10 | 14191 |

The report does not specify a physical area unit, so these values are retained as tool-reported totals. [Open the CatapultC / HLS report](reports/04-catapult-hls.pdf).

## What I learned

- Make requirements precise enough to implement and verify.
- Connect functional behavior with timing and communication assumptions.
- Read simulation waveforms rather than relying only on a successful run.
- Compare hardware architectures using both performance and resource results.

**Team credit:** Lab 1 is my individual submission. Labs 2–4 were completed with **Bharath Reddy Mandadi**. The reports provide the original observations; they are historical coursework and may contain simplifications. The separately supplied VHDL template retains another author's name and is not presented as my original source.

[All laboratory work](../README.md) · [Engineering projects](../../README.md)
