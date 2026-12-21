# Verification flow of the Asylum IPs

Every Asylum IP is verified the same way, except
[asylum-utils-generators](https://github.com/deuskane/asylum-utils-generators) (generators and
tools: one `sim_*` target per test, without `TESTS_LIST`) and the two Xilinx repositories
(third-party code, no testbench and no CI). The README of an IP lists its testbenches and scenarios;
this page explains the flow they share. The examples use the timer
([asylum-component-timer](https://github.com/deuskane/asylum-component-timer)).

## Table of Contents

1. [Testbenches and scenarios](#testbenches-and-scenarios)
2. [FuseSoC targets](#fusesoc-targets)
3. [CI and badges](#ci-and-badges)
4. [How to run](#how-to-run)
5. [Add a scenario](#add-a-scenario)

## Testbenches and scenarios

- One self-checking [UVVM](https://github.com/UVVM/UVVM) testbench per DUT, in `sim/<name>/`.
- A testbench runs a list of **scenarios**, chosen by its generic `TESTS_LIST`: names separated
  by `,` without space, for example `rx,tx,rx`. A name may be repeated.
- Each scenario starts from a reset pulse and configures the DUT itself, so scenarios are
  independent and can run in any order.
- The sequencer checks every name before running anything: an unknown name is a `TB_ERROR`.
- The empty list (default) only compiles and elaborates the testbench.
- The log shows `TEST <i>/<N> : <name>` before each scenario and one `=> OK` line per check.

Files of a testbench `tb_<x>`:

| File | Content |
|------|---------|
| `tb_<x>.vhd` | DUT, clock, reset, sequencer |
| `tb_<x>_tests_pkg.vhd` | Scenario names (`C_TESTS`) and dispatch (`run_test`) |
| `tb_<x>_bfm_pkg.vhd` | Helpers: register accesses, bus models, checks |
| `tb_<x>_<name>_pkg.vhd` | One scenario: procedure `run`. Its header describes what it checks |

## FuseSoC targets

| Target | Role |
|--------|------|
| `_sim_<config>` | Build and elaboration only (`TESTS_LIST` empty). Not in the CI. Most IPs have one per testbench, not all (WardRV has none) |
| `sim_<config>_<name>` | One scenario of the reference configuration: one CI job per scenario, so a failure is isolated |
| `sim_<config>` | Other configurations: one target runs the whole list |
| `lint_ghdl` | GHDL `-Wall` analysis and elaboration |
| `lint_ghdl_synth_<config>` | `ghdl --synth`: synthesizable, no latch |
| `syn_<config>` | Yosys synthesis, Artix-7 and sky130 (see [resources.md](resources.md)) |

`make help` and `mk/targets.txt` list the targets of an IP. For the timer: `_sim_timer`,
`sim_timer_one_shot` and the other `sim_timer_<name>`, `lint_ghdl`, `lint_ghdl_synth_timer_default`,
`syn_timer_default`.

## CI and badges

Every `sim_*`, `lint_*` and `syn_*` target is a job of the GitHub CI of the IP, run in the
`asylum-env` image ([asylum-ci](https://github.com/deuskane/asylum-ci): GHDL, FuseSoC, UVVM,
Yosys). The `sim`, `lint` and `syn` badges count the passed and failed targets of the last run on
`main`.

## How to run

From a clone of [asylum-project](https://github.com/deuskane/asylum-project), in an IP directory
(tools installed, or inside the asylum-env image: see
[Prerequisites](using-an-ip.md#prerequisites)):

```bash
make help                       # variables, rules and targets
make sim_timer_one_shot         # one target, log in log/
make nonreg_sim                 # every sim_* target (also nonreg_lint, nonreg_syn)
make TARGETS_FILTER=^sim_timer_a nonreg_sim   # only the targets that match the regex
```

To run a list of scenarios without recompiling, build once, then run with FuseSoC. The same
`--build-root` and `--no-export` as the Makefile reuse the build. Any generic of the target can be
overridden after the VLNV. `<vlnv>` is the full name of the core with its version, as printed by
`make help` (for example `asylum:component:timer:4.1.0`): the version is needed because the local
core and the one of the asylum-cores library have the same name.

```bash
make _sim_timer
fusesoc --cores-root . run --build-root build --no-export --run --target _sim_timer \
        <vlnv> --TESTS_LIST=one_shot,mask,one_shot
```

You can also run the list in the build directory of the target. `EXTRA_OPTIONS` replaces every
generic set by the target, so repeat the generics of the configuration:

```bash
cd build/asylum_component_timer_<version>/_sim_timer-ghdl
make run EXTRA_OPTIONS="-gTESTS_LIST=one_shot,mask,one_shot"
```

Outside the CI, GHDL writes the waveform `dut.fst`.

## Add a scenario

1. Write `tb_<x>_<name>_pkg.vhd` with a procedure `run` and a header that says what it checks.
2. Add its name to `C_TESTS` and its case to `run_test` in `tb_<x>_tests_pkg.vhd`.
3. Add the file to the simulation fileset and a `sim_<config>_<name>` target to the `.core`
   (for the timer: `sim_timer_<name>` in `timer.core`), and the name to the `TESTS_LIST` of the
   other configurations.
4. Run `make mk/targets.txt` and `make ci_generate`.
