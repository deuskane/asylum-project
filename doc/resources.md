# How the Resources figures of the Asylum IPs are measured

The `Resources` table of an IP README comes from its `syn_*` targets (`make nonreg_syn`). Each
target synthesizes a wrapper of the IP (`syn/*_wrapper.vhd`) with the generics of one
configuration, using Yosys and its GHDL plugin (core `asylum:utils:yosys_synth`). The reports are
in the build directory of each target.

Each row gives the version of the IP, its configuration and the `make` rule that reproduces it.

## Table of Contents

1. [FPGA columns: LUT, LUTRAM, FF, CARRY4, MUXF7/F8, BRAM, DSP](#fpga-columns-lut-lutram-ff-carry4-muxf7f8-bram-dsp)
2. [ASIC columns: Area, kGE](#asic-columns-area-kge)

## FPGA columns: LUT, LUTRAM, FF, CARRY4, MUXF7/F8, BRAM, DSP

- Xilinx Artix-7 (LUT6), Yosys 0.33 `synth_xilinx -flatten -noiopad -noclkbuf`, before place and
  route. Vivado may give different numbers.
- Identical cells are merged, as a vendor tool does (`opt_merge -share_all`). For example, the
  inverters of an active-low reset net become one.
- Every remaining cell is counted. An `INV` counts as a `LUT1`.
- Memories (FIFO storage, register files) are mapped to LUTRAM (`RAM32M`) or BRAM. A memory of
  depth 1 and an array with a reset stay in flip-flops.

## ASIC columns: Area, kGE

- SkyWater sky130 `sky130_fd_sc_hd`, typical corner (tt, 25 °C, 1.80 V).
- Yosys 0.33 `synth` + `dfflibmap` + `abc -liberty`. The figure is the best of the ABC scripts of
  `ASIC_ABC_SCRIPTS` (default: 4 scripts).
- Standard-cell area only: no timing constraint, no buffering, no clock tree, no placement.
- Memories become flip-flops (no SRAM macro).
- kGE: area in thousands of NAND2 gate equivalents (`sky130_fd_sc_hd__nand2_1` = 3.7536 µm²).

ABC has no seed, but its result depends on the structure of its input. Two equivalent netlists can
differ by up to about 2.5 % in area. To compare two versions, look at the flip-flops first.

Details of the flow: [asylum-utils-generators](https://github.com/deuskane/asylum-utils-generators)
(`yosys_synth`).
