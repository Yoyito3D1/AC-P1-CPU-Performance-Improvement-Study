# What raises IPC? A processor design study with SimpleScalar

I changed one microarchitecture parameter at a time (pipeline width, memory bus width, memory ports,
memory latency) on two simulated processors, an "Intel" and an "AMD" configuration, and measured the
**instructions per cycle (IPC) on five SPEC CPU2000 benchmarks** with SimpleScalar's out-of-order
simulator, `sim-outorder`.

University project for Computer Architecture (Arquitectura de Computadors), Universitat Rovira i Virgili.

## Method

- **Simulator:** `sim-outorder`, driven by a configuration file per experiment (`-config`).
- **Benchmarks:** `applu`, `crafty`, `twolf`, `vortex` and `vpr` with their reference inputs. Each
  `prova<Benchmark>.sh` runs one of them; `allScripts.sh` runs all five in parallel.
- **Sampling:** every run skips the first 100 million instructions (`-fastfwd 100000000`) and then
  simulates the next 100 million (`-max:inst 100000000`).
- **Metric:** `sim_IPC`, read from the simulator's output with `grep` and appended to `resultados`.
  The spreadsheet averages the five benchmarks for each configuration.
- **Experiments**, each against the processor's default configuration:

| Experiment | Change |
|---|---|
| Pipeline | Double the fetch queue and the decode, issue and commit widths (in `config`: 16 / 8 / 12 / 16) |
| Memory bandwidth | Memory bus width `-mem:width 256` (bytes) |
| Memory ports | `-res:memport 8` |
| Ports + latency | 8 memory ports and main-memory latency `-mem:lat 2 2` (40 cycles in `configDefault`) |
| All together | Every change above |

## Results

Average IPC over the five benchmarks, from `Resultats simulacions.xlsx`:

| Experiment | Intel IPC | Change | AMD IPC | Change |
|---|---|---|---|---|
| Default | 3.199 | | 2.641 | |
| Pipeline | 3.461 | +8.2% | 3.658 | +38.5% |
| Memory bandwidth | 3.309 | +3.4% | 3.658* | +38.5% |
| Memory ports | 3.258 | +1.8% | 2.641 | +0.0% |
| Ports + latency | 3.275 | +2.4% | 2.656 | +0.6% |
| All together | 3.528 | +10.3% | 3.683 | +39.5% |

\* For AMD the spreadsheet measures bandwidth together with the pipeline change.

Per benchmark, default against all changes together:

| Benchmark | Intel | AMD |
|---|---|---|
| applu | 4.748 → 5.456 (+14.9%) | 3.551 → 5.537 (+55.9%) |
| crafty | 2.741 → 2.967 (+8.3%) | 2.413 → 3.129 (+29.7%) |
| twolf | 3.800 → 3.989 (+4.9%) | 3.043 → 4.343 (+42.7%) |
| vortex | 2.678 → 3.093 (+15.5%) | 2.382 → 3.228 (+35.5%) |
| vpr | 2.030 → 2.134 (+5.1%) | 1.814 → 2.181 (+20.2%) |

## What the numbers say

- **Pipeline width is the change that matters.** It gives most of the gain on both processors, and on
  the AMD model almost all of it.
- **On the AMD model the memory system was not the bottleneck.** Eight memory ports changed nothing on
  their own and cutting memory latency added 0.6%. Feeding data faster doesn't help a pipeline that
  can't issue more instructions per cycle.
- **On the Intel model the memory changes help a little** (+1.8% to +3.4% on their own), and combining
  everything gives +10.3%, a bit more than the pipeline alone.
- **Gains depend on the program.** With all changes, `applu` gains 56% on the AMD model and `vpr` 20%.
- **Simulated hardware is free; real hardware isn't.** Doubling every pipeline stage needs a wider
  out-of-order core to track the extra dependencies, and a 2-cycle main memory isn't realistic. The study
  shows where the bottleneck is, not a design to build.

Two Intel cells repeat another benchmark's value (`crafty` equals `vpr` in the bandwidth table, and
`crafty` equals `vortex` in the ports table), so read those two Intel rows with care.

## Run it

You need SimpleScalar (`sim-outorder` on the `PATH`) and the SPEC CPU2000 binaries and reference
inputs, which are not in this repository. The scripts use absolute paths from the lab machines
(from the machine they were written on); change `dir`, the `cd` line and the `-config` path in each `prova*.sh` first.

```bash
cd "FITXERS SIMULACIO"
./allScripts.sh     # runs the five benchmarks in parallel, appends sim_IPC to resultados
```

## Project structure

```
FITXERS SIMULACIO/
  configDefault          Default processor configuration
  config                 Configuration with every change applied (the AMD "all together" run)
  prova<Benchmark>.sh    One benchmark under sim-outorder
  allScripts.sh          All five in parallel
  resultados             Raw sim_IPC output
Resultats simulacions.xlsx   IPC tables and charts per experiment, one sheet per processor
```
