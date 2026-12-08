# VRC-Based Reconfigurable Multiplier with Fault Detection

![SystemVerilog](https://img.shields.io/badge/HDL-SystemVerilog-blue)
![Vivado](https://img.shields.io/badge/Tool-Xilinx%20Vivado-orange)
![Status](https://img.shields.io/badge/Status-Detection%20%2B%20CBG%20implemented-yellow)

A 4-bit multiplier built from **Virtual Reconfigurable Circuit (VRC)** elements, with output-level **fault injection**, XOR-based **error detection**, and a **Configuration Bitstream Generator (CBG)** that produces a 30-bit configuration word. Written in SystemVerilog, verified with self-written testbenches, and synthesized in Xilinx Vivado.

This is a partial implementation of the architecture proposed in:

> R. K. Sakali and S. K. Noor Mahammad, "Fault-tolerant multiplier using self-healing technique," *Microelectronics Reliability*, vol. 160, Art. no. 115458, Sep. 2024.

B.Tech project, IIIT Guwahati, under Dr. Rakesh Biswas.

---

## What is implemented, and what is not

| Block | Status |
|---|---|
| Reference (conventional) 4-bit multiplier | Done |
| Configurable input selection (4:1 muxes) | Done |
| Partial-product generation (2:1 muxes, 16 PP bits) | Done |
| Programmable Processing Element (two 5:1 input muxes, function select: XOR / AND / OR) | Done |
| Full adder and parameterized ripple-carry adder built from PEs | Done (provisional, see below) |
| Integrated VRC multiplier (4-bit in, 8-bit out) | Done |
| Output-level fault injection (`Y_faulty = Y ^ F`) | Done |
| XOR-based error detection (error vector + `error_detected`) | Done |
| CBG: counter, integer sequence generator, bitstream generator, input adapter, adder-config extraction | Done, simulated |
| CBG input-selection fields driving the multiplier | Done |
| CBG adder fields driving the adder | **Not connected** |
| The paper's 18-PE VRC adder | **Not implemented** (ripple-carry used instead) |
| Fault diagnosis and automatic recovery | **Not implemented** |
| Faults inside partial-product / adder paths | **Not implemented** (faults are injected at the output only) |

The design **detects** injected faults and **generates** configurations. It does not yet recover from faults.

---

## Architecture

```
            +------------------ VRC Multiplier -------------------+
 A, B  -->  | Input selection | Partial-product | PE-based        | --> Y_vrc
 (4-bit)    |  (4:1 muxes)    |  generation     |  ripple-carry   |
            |                 |  (2:1 muxes)    |  adder          |
            +-----^-----------+-----------------+-----^-----------+
                  |  config_input (8 bits)            |  adder fields
                  |                                   |  (extracted, not yet connected)
            +-----+-----------------------------------+-----------+
            |        Configuration Bitstream Generator (CBG)      |
            |   counter -> integer sequence gen -> bitstream gen  |
            +-----------------------------------------------------+

 Y_vrc --> [fault injection: Y ^ F] --> Y_faulty --+
                                                   +--> XOR --> error_vector --> OR-reduce --> error_detected
 Reference multiplier ----------------> Y_ref -----+
```

### Key equations

Partial products:  `PP_i = B & {4{A_i}}`, `PP = {PP3, PP2, PP1, PP0}`

Product:  `Y = sum_{i=0..3} (PP_i << i)`

Fault injection:  `Y_faulty = Y ^ F`

Error detection:  `E = Y_ref ^ Y_faulty`,  `error_detected = |E`

### 30-bit configuration word

| Field | Width |
|---|---:|
| Input selection | 8 |
| Adder input selection | 15 |
| Adder function selection | 6 |
| Final control bit | 1 |
| **Total** | **30** |

---

## Verification results

All blocks were verified with SystemVerilog testbenches in Vivado.

| Test | Result |
|---|---|
| Adder, 255 + 1 | Sum = `0x00`, Cout = 1 (`0x100`) |
| Multiplier, 3x5, 7x9, 11x6, 15x15, 0x12 | 15, 63, 66, 225, 0, all matching the reference |
| Fault disabled, 15x15 | `Y_vrc = Y_faulty = Y_reference = 0xE1`, `error_vector = 0x00`, `error_detected = 0` |
| Single-bit fault, mask `0x0004` (A=2, B=5, N=8) | `Y_faulty = 0x000E`, `error_vector = 0x0004`, detected |
| Multiple-bit fault, mask `0x0015` (A=2, B=5, N=8) | `Y_faulty = 0x001F`, `error_vector = 0x0015`, detected |
| CBG standalone | `config_bitstream = 0x06C14E0C` = `expected_config`, `config_valid` asserted |

Note: the fault-injection run used the parameterized testbench with N = 8; the other tests and the synthesis are 4-bit. Fault injection is at the multiplier output only.

Waveforms are in [`docs/waveforms/`](docs/waveforms/).

---

## FPGA synthesis (Vivado, post-synthesis, full top level)

The top level includes the VRC multiplier, reference multiplier, fault injection, error detection and CBG.

| Resource | Used | Available | Utilization |
|---|---:|---:|---:|
| LUT | 83 | 303,600 | 0.03% |
| Flip-flops | 67 | 607,200 | 0.01% |
| I/O | 85 | 600 | 14.17% |
| BUFG | 1 | 32 | 3.13% |

Target device: `[exact part number]`.

### Comparison with the reference paper (4x4, LUTs)

| Design | Device | LUTs |
|---|---|---:|
| Existing hybrid VRC (paper) | A3PE3000 | 225 |
| Optimized VRC (paper) | A3PE3000 | 75 |
| Intrinsic (paper) | A3PE3000 | 86 |
| **This work** | Xilinx | **83** |

This comparison is indicative only. The devices, synthesis tools and design scope differ, so no improvement percentage is claimed.

---

## Repository structure

```
.
├── src/        # RTL: multiplier, PE, adder, fault injection, detector, CBG, top level
├── tb/         # SystemVerilog testbenches
├── docs/
│   ├── waveforms/        # simulation screenshots
│   └── utilization.rpt   # Vivado post-synthesis report
└── README.md
```

`[Adjust to your real folder and file names.]`

## How to run

1. Open Vivado and create a project with the files in `src/`.
2. Add the testbench you want from `tb/` as a simulation source (`[testbench names]`).
3. Run behavioural simulation.
4. For synthesis, set `[top module name]` as top and run synthesis with the `[part number]` device.

Tested with Vivado `[version]`.

---

## Future work

- Replace the ripple-carry adder with the paper's 18-PE programmable VRC adder
- Connect the CBG's adder fields so the adder can be reconfigured
- Add fault diagnosis and automatic recovery driven by `error_detected`
- Inject faults inside the partial-product and adder paths
- Evaluate transient and permanent fault models
- Scale to 8x8 and 16x16, with timing and power analysis

## Reference

R. K. Sakali and S. K. Noor Mahammad, "Fault-tolerant multiplier using self-healing technique," *Microelectronics Reliability*, vol. 160, Art. no. 115458, Sep. 2024.

## Author

Vanshika Gupta, B.Tech ECE, IIIT Guwahati. `[LinkedIn / email]`
