<p align="center">
  <a href="https://efajtahamidrifat.github.io/xgrow/"><img src="assets/banner.svg" alt="Xgrow: sixteen multiply-adds in one RISC-V instruction" width="100%"></a>
</p>

<p align="center">
  <a href="https://efajtahamidrifat.github.io/xgrow/"><b>Website</b></a>
  &nbsp;&nbsp;|&nbsp;&nbsp;
  <a href="mailto:efajtahamid@gmail.com?subject=AIDOT16%20datasheet%20request"><b>Request the datasheet</b></a>
  &nbsp;&nbsp;|&nbsp;&nbsp;
  <a href="#roadmap"><b>Roadmap</b></a>
  &nbsp;&nbsp;|&nbsp;&nbsp;
  <a href="tools/"><b>Tools</b></a>
</p>

<br>

Xgrow builds the **AIDOT series**: small AI units that plug into RISC-V processors and are licensed as IP.

**AIDOT16** is the first. It multiplies 4-bit weights by 8-bit activations, sixteen at a time, in a single
RISC-V instruction, so on-device AI runs in far fewer cycles. Standard INT8 models run on it too.
It comes with RTL, a C kit, a test suite and an integration guide.

> [!NOTE]
> This repository holds the public website and support tools only. The hardware design is private and is
> available for evaluation under a mutual NDA. All performance figures are from simulation.

<br>

## The headline result

<table>
  <tr>
    <td width="30%" align="center"><h1>10×</h1></td>
    <td>A tiny language model writes <b>the same words</b> on a 64-bit RISC-V core with AIDOT16, in <b>at least ten times fewer cycles per word</b> than the plain C version needs.<br><br><sub>Cycle-accurate RTL simulation of the CVA6 core, stories15M model with 4-bit weights. Every output token matched the plain C reference.</sub></td>
  </tr>
</table>

## What has been checked

| Check | Result | How |
| :--- | :--- | :--- |
| The maths itself | **Proven** | Formal proofs of the unit, plus 200,000 random cases against a plain C model, 0 errors |
| Does not break the CPU | **126 / 126** | riscv-tests, AIDOT tests, 50 random stress programs and the next-version tests on CVA6 RTL |
| Size on a real 55 nm process | **0.011 mm²** | AIDOT16 unit mapped to the open ICsprout55 standard cells (typical corner); unit logic only, scratchpad memory not included; synthesis estimate, before layout |
| Full layout, SkyWater 130 nm | **250 MHz after routing** | AIDOT16 unit, complete OpenROAD flow, all at 130 nm: +0.21 ns slack (typical, 1.8 V), 0.031 mm² of cells, about 20 mW at 250 MHz (default activity), 0 design-rule and 0 antenna violations. A unit layout, not yet a chip |
| AIDOT Pro (v1.1), layout with real memory | **100 MHz after routing** | v1.1 block with two 4 KB local memories from SkyWater SRAM blocks: +1.14 ns slack (typical), 0 design-rule errors, 1.20 mm² incl. memory (95% of it). 2 × 16 KB: about 4.6 mm² (estimate). 27 Dec 2026 |
| Estimate at 55 nm (before layout) | **350 MHz / 1 mW** | Worst-case corner about 350 MHz, typical about 640 MHz; about 1 mW at 100 MHz while busy, about 0.6 pJ per multiply-add. OpenSTA, before layout |
| RISC-V architecture tests | **64 / 64** | riscv-arch-test rv64i_m, signatures compared with the Spike reference |
| Random programs | **734 / 734** | riscv-dv random RV64 programs with AIDOT16 mixed in, run on CVA6 RTL; every AIDOT16 result checked against the exact model |
| General CPU speed | **2.15 CoreMark/MHz** | Short CoreMark run on CVA6 RTL, checksums correct, not a certified score |
| Runs on a real FPGA | **6 billion / 0 errors** | AIDOT16 unit on an Artix-7 (Arty A7-35T) at 100 MHz vs an independent reference, random inputs every cycle: 5,972,688,896 results in 60 s, 0 mismatches. Unit test design, not a finished chip |
| TensorFlow Lite Micro | **3.6× to 7.5×** | Standard int8 layers, bit-exact with the official TFLM reference kernels, no model changes: fully-connected 7.5×, convolution 4.8×, depthwise 3.6× vs TFLM reference loops on CVA6 RTL |
| TFLM on v1.1 | **up to 16.9×** | Same int8 layers on v1.1, identical outputs: fully-connected 16.9×, convolution 11.0×, depthwise 6.6× vs TFLM reference, CVA6 RTL simulation |
| Standard INT8 models | **Supported** | INT8 × INT8 kernels on the same unit, exact against a plain reference |
| Repeatable by anyone | **All pass** | The whole test kit runs with one command; checked end to end on a clean Ubuntu 24.04 machine |
| Real speech model | **90.9 %** | 12-word keyword spotting, INT4 weights, 4,888 test clips; C on AIDOT16 matches the reference bit for bit |
| Next version, unit alone | **15.3 of 16** | Multiply-adds per cycle while busy, with local scratchpads, in Verilator |
| Next version, inside CVA6 | **5.3× faster** | INT4 matrix-vector multiply vs v1.0, all data loading included, same results; CVA6 RTL simulation |
| Matrix-matrix, inside CVA6 | **5.2× faster** | INT4 matrix-matrix multiply (an AI layer on 16 inputs at once) vs v1.0, same results; CVA6 RTL simulation |
| Next version, formal check | **No failure** | Streaming engine checked against a reference model for every input sequence up to 22 cycles (bounded proof) |
| AIDOT Pro (v1.1), tested on a real FPGA | **2.56 million tests, 0 errors** | New v1.1 parts (data mover, local memory, streaming instruction) on an Artix-7 FPGA at 100 MHz, every result checked on-chip against an independent reference. Correctness only; v1.1 speed figures are from simulation. 27 Dec 2026 |
| 32-bit cores, measured on a real FPGA | **11× faster** | Complete CV32E40X CPU with AIDOT8 on an Artix-7 FPGA at 16 MHz: INT4 matrix-vector 64×256 in 8,671 cycles vs 96,424 for the fastest plain code (int8 weights, unrolled) and 340,614 (39×) for simple C; 15 of 15 runs correct, same cycle counts as RTL simulation |
| vs packed-SIMD (fair baseline) | **1.6× faster, half the weight memory** | Same 64×256 job: AIDOT8 8,671 cycles (real FPGA) vs hand-scheduled CORE-V SIMD (`cv.sdotsp.b`, int8 weights) on CV32E40P 13,524 cycles (RTL simulation). Best plain C is within 1% on both cores |

<sub>None of these figures is measured on silicon yet.</sub>

## Latest progress

Works with your core today: AIDOT plugs in through the standard CORE-V eXtension Interface, with no change to the CPU
pipeline. It runs on the 64-bit CVA6 and on the unmodified 32-bit CV32E40X.

| Date | Update |
|---|---|
| 25 Dec 2026 | Standard TensorFlow Lite Micro int8 layers run on AIDOT with no model changes: bit-exact with the official TFLM kernel; first fully-connected layer 6.6× faster on CVA6 (now 3.6× to 7.5× across layer types) |
| 25 Dec 2026 | First size estimate on a real 55 nm process: about 0.011 mm² for the AIDOT16 unit (synthesis, before layout) |
| 25 Dec 2026 | AIDOT8 runs on the unmodified OpenHW CV32E40X: INT4 matrix-vector about 39× faster than plain C, exact even under heavy random interrupts |
| 25 Dec 2026 | Next version runs inside CVA6 with scratchpads and DMA: 5.3× (matrix-vector) and 5.2× (matrix-matrix) faster than v1.0 |
| 25 Dec 2026 | Full CPU test set passes 123 of 123; new formal checks of the next version's engine and DMA (one bug found and fixed) |
| 25 Dec 2026 | A 12-word speech model runs at 90.9% accuracy, bit-exact; the whole test kit reruns with one command on a clean machine |
| 24 Dec 2026 | AIDOT16 v1.0 released: RTL, C kit with ready AI kernels, formal proof, datasheet |

All speed figures are from cycle-accurate simulation; sizes are layout or synthesis estimates.

## Roadmap

| Version | Status | What it adds |
| :--- | :--- | :--- |
| **AIDOT16 v1.0** | Available | The AIDOT16 instruction on a 64-bit RISC-V core, with C kit and test suite |
| **v1.1** | In development | Local scratchpads, DMA and a streaming instruction that keeps the unit fed every cycle. Now running inside CVA6 in simulation |
| **v2** | Planned | A configurable matrix engine with INT8, INT16 and mixed precision |
| **v3** | Planned | A complete AI subsystem: control core, scheduler, dataflow controller and memory hierarchy |

## How to evaluate it

1. **Sign a mutual NDA.** A standard mutual NDA, signed electronically.
2. **Read the datasheet.** Full results, integration guide and the trust pack: who owns the design and how support works.
3. **Start a pilot.** Integrate it with your core and run your own models, with direct engineering support.

To begin, email **[efajtahamid@gmail.com](mailto:efajtahamid@gmail.com?subject=AIDOT16%20datasheet%20request)**.

## Check your model, free

The open-source [AIDOT Model Checker](https://efajtahamidrifat.github.io/aidot-model-checker/) ([source](https://github.com/EfajTahamidRifat/aidot-model-checker)) reads a TensorFlow Lite model in your browser and shows which layers AIDOT speeds up, with a rough estimate. Nothing is uploaded.

The open-source [AIDOT instruction helper](https://efajtahamidrifat.github.io/aidot-asm/) ([source](https://github.com/EfajTahamidRifat/aidot-asm)) turns AIDOT instructions into machine code and back in your browser, and adds GNU assembler macros and an objdump add-on for engineers writing AIDOT code.

## Benchmark your model on AIDOT16

Want to know how fast your own model would run? [Open a benchmark request](../../issues/new?template=benchmark.yml),
describe your model's layers (shape only: no files, code or weights), and get back the cycles per inference and the
multiply-adds per cycle from a cycle-accurate simulation of a 64-bit RISC-V core with AIDOT16.

Every request is reviewed before it runs, so a reply can take a day or two. Only numbers are posted back.

## In this repository

| Path | Contents |
| :--- | :--- |
| [`index.html`](index.html) | The website, served at [efajtahamidrifat.github.io/xgrow](https://efajtahamidrifat.github.io/xgrow/) |
| [`tools/`](tools/) | Support tools for AIDOT-based designs, added over time |
| [`assets/`](assets/) | Images used by the website and this page |
| [`.github/ISSUE_TEMPLATE/`](.github/ISSUE_TEMPLATE/) | The benchmark request form |

## Contact

**Dewan Efaj Tahamid Rifat**, designer of the AIDOT series
Email [efajtahamid@gmail.com](mailto:efajtahamid@gmail.com) &nbsp;|&nbsp; X [@et_rifat](https://x.com/et_rifat)

<sub>© 2026 Dewan Efaj Tahamid Rifat. All rights reserved. The website and texts in this repository may be linked to and quoted with credit.</sub>


## Specification

The public instruction specification (encodings, number formats, interrupts, verification scope) is at [spec.html](https://efajtahamidrifat.github.io/xgrow/spec.html). No NDA needed.

## Versions

Each version is a separate product, licensed on its own. v1.0 is only an instruction (no driver, no DMA); later versions add memory and data movement for bigger chips.

Four sizes, smallest to biggest: **AIDOT Nano**, **AIDOT Lite**, **AIDOT Pro**, **AIDOT Max**. Each is a separate product.

| Product | Status | What it is |
|---|---|---|
| AIDOT Nano (AIDOT8 v1.0.1, 32-bit) | Available (25 Dec 2026; v1.0.1 27 Dec) | 32-bit version for CV32E40X; 11× vs best plain code, measured on a real FPGA |
| AIDOT Lite (AIDOT16 v1.0.1, 64-bit) | Available (25 Dec 2026; v1.0.1 27 Dec) | 16 multiply-adds per instruction on CVA6; FPGA-checked, 6 billion results, 0 errors |
| TFLM kernels v1.0 (with Nano and Lite) | Available (26 Dec 2026) | int8 TFLM layers, bit-exact: FC 7.5×, conv 4.8×, depthwise 3.6× (simulation) |
| AIDOT Pro (AIDOT16 v1.1, 64-bit) | Available (v1.1.0, 28 Dec 2026) | local memory, DMA, streaming instruction; TFLM FC 16.9×, conv 11.0×, depthwise 6.6× (simulation); 126/126 CPU tests |
| AIDOT Max (AIDOT‑M v2) | In design | matrix engine for phones, laptops, edge servers |
| AI subsystem v3 | Planned | complete AI block |
| AIDOT v4 | Planned | complete AI chip design, ready for silicon; the last AIDOT (then a new family, new name) |
