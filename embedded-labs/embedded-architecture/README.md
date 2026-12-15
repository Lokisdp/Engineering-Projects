# Processor Architecture and Performance Analysis

**Assembly-level simulation · Registers and memory · Pipeline hazards · Instruction scheduling**

In this lab series I traced programs at instruction level and compared how processor execution mechanisms affected cycle counts. I worked with **Venkata Naga Kiran Karra** and documented our results in a joint solution report.

## What I worked on

| Exercise | My learning focus |
| --- | --- |
| Integer and floating-point examples | Track registers, addresses, memory values and loop execution |
| Pipeline hazards | Identify dependencies and stalls; reorder instructions to improve scheduling |
| Scoreboarding and Tomasulo | Compare execution behavior under different resource configurations |
| Loop unrolling | Compare original, unrolled and scheduled loops |

## Scheduling experiment

Our floating-point-loop record lists **483 + 1 default cycles** before optimization and **395 cycles** after instruction scheduling. The recorded endpoints differ (last write-back versus last instruction fetch), so this is a lab observation rather than a rigorous speedup benchmark.

![Recorded cycle counts before and after instruction scheduling](assets/pipeline-cycles.png)

## Loop-unrolling observations

| Version | Recorded cycle count / endpoint |
| --- | --- |
| Original integer example | 71 + 1 default; last WB |
| Simple unrolling, unoptimized | 59 + 1 default; last WB |
| Simple unrolling, optimized | 44; last IF |
| Triple unrolling, optimized | 40; last IF |

The useful lesson was to inspect dependencies and validate the resulting memory values, not simply assume that unrolling always improves a program.

## Open the lab evidence

[Download / view the complete architecture report](reports/processor-architecture.pdf)

The report includes register tables, pipeline execution schedules, scoreboarding / Tomasulo comparisons and optimized-code observations. My contribution is part of the credited team lab work; the simulator and provided examples were teaching tools.

[All laboratory work](../README.md) · [Engineering projects](../../README.md)
