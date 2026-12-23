# How the Resources figures of the Asylum IPs are measured

The `Resources` section of an IP README comes from its `syn_*` targets (`make nonreg_syn`). Each
target synthesizes the toplevel of one configuration (the IP or a wrapper `syn/*_wrapper.vhd`)
with Yosys and its GHDL plugin (core `asylum:utils:yosys_synth`).

We use two technologies, **sky130** and **ECP5**, each with two objectives, **area** and
**speed**: one table per technology, where each cell gives the speed figure, then the area figure
below it. The reports are in the build directory of each target.

The title of each table gives the IP version. The Rule column is the FuseSoC target, run by
`make <rule>`; the Description column gives its configuration.

## Table of Contents

1. [Methodology](#methodology)
2. [Objectives](#objectives)
3. [SkyWater sky130 tables](#skywater-sky130-tables)
4. [Lattice ECP5 tables](#lattice-ecp5-tables)
5. [Limits](#limits)

## Methodology

![The toplevel between registers clocked by clk_i](resources-Methodology.png)

- The toplevel is placed between registers: one register on each input and each output, clocked
  by `clk_i`. The Fmax therefore includes the paths from and to the ports.
- The resets and the other clocks are not registered.
- The area and the cell counts cover the toplevel alone, without these port registers.
- The area and the Fmax of a row come from the same netlist.
- `-` means no figure: a toplevel without a `clk_i` port has no Fmax and no speed objective, and
  a toplevel without any cell has no Fmax.

## Objectives

| Objective | Optimizes | Constraint |
|-----------|-----------|------------|
| area | The smallest area | No delay target |
| speed | The highest frequency | No area target |

Neither objective has a frequency constraint, so the flow needs no per-IP clock setting.

## SkyWater sky130 tables

Example with two building blocks of asylum-utils-generators:

**SkyWater sky130, version 2.12.0**

| Rule | Description | Objective | Area (µm²) | kGE | Fmax (MHz) |
|---|---|---|---|---|---|
| `syn_csr_reg_rw` | `csr_reg`, `rw`, 8 bits | speed<br>area | 452<br>390 | 0.12<br>0.10 | 1023.5<br>900.6 |
| `syn_csr_fifo_blocking` | `csr_fifo`, 8 bits, FIFOs 4 / 4 | speed<br>area | 3128<br>2970 | 0.83<br>0.79 | 628.2<br>441.6 |

- SkyWater sky130 `sky130_fd_sc_hd`, typical corner (tt, 25 °C, 1.80 V).
- Yosys 0.33 `synth` + `dfflibmap` + `abc -liberty`, with 4 ABC scripts. The area objective
  keeps the smallest area (fanout limited to 20 by buffers, gates downsized). The speed objective
  keeps the highest Fmax (buffers, gates sized for the delay).
- kGE: thousands of NAND2 gate equivalents (`sky130_fd_sc_hd__nand2_1` = 3.7536 µm²).
- Fmax: OpenSTA before placement (ideal clock, wire load model of the liberty, no clock tree).
- Memories become flip-flops (no SRAM macro).

## Lattice ECP5 tables

Example with the same blocks:

**Lattice ECP5, version 2.12.0**

| Rule | Description | Objective | LUT4 | FF | CCU2C | LUTRAM | MUX | BRAM | DSP | Fmax (MHz) |
|---|---|---|---|---|---|---|---|---|---|---|
| `syn_csr_reg_rw` | `csr_reg`, `rw`, 8 bits | speed<br>area | 19<br>19 | 10<br>10 | 0<br>0 | 0<br>0 | 0<br>0 | 0<br>0 | 0<br>0 | 456.4<br>456.4 |
| `syn_csr_fifo_blocking` | `csr_fifo`, 8 bits, FIFOs 4 / 4 | speed<br>area | 80<br>36 | 12<br>12 | 0<br>0 | 4<br>4 | 46<br>0 | 0<br>0 | 0<br>0 | 284.3<br>240.3 |

- Lattice ECP5 `LFE5U-85F`, speed grade 6 (the slowest).
- Yosys 0.33 `synth_ecp5`. The area objective uses the area-oriented LUT mapping (`if -a`), the
  speed objective the default delay-oriented mapping.
- Fmax: after place and route by `nextpnr-ecp5` 0.6, out of context (no I/O), best of 4 seeds.
- `CCU2C`: carry chain. `LUTRAM`: `TRELLIS_DPR16X4`. `MUX`: `PFUMX` + `L6MUX21`.
- A memory that Yosys infers goes to LUTRAM or BRAM. Any other array stays in flip-flops.

## Limits

> [!IMPORTANT]
> The figures are estimates from open tools. They compare the configurations and versions of an
> IP synthesized with the same flow; they are not a sign-off. A vendor tool or another family
> gives other figures.

The figures also move slightly between runs of equivalent designs:
- ABC has no seed, but its result depends on the structure of its input. Two equivalent netlists
  can differ by up to about 2.5 % in area.
- The ECP5 Fmax changes by a few % with the placer seed.

> [!TIP]
> To compare two versions, look first at the FF column of the ECP5 table: it depends neither on
> ABC nor on the placer.

Details of the flow:
[asylum-utils-generators](https://github.com/deuskane/asylum-utils-generators#synthesis-scripts-of-the-asylum-cores-asylumutilsyosys_synth)
(`yosys_synth`).
