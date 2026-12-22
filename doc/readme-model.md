# README model of the Asylum IPs

Every IP README follows this model. Each IP README starts with a one-line HTML comment that links
here.

## Table of Contents

1. [Sections, in this order](#sections-in-this-order)
2. [Writing rules](#writing-rules)
3. [Other rules](#other-rules)

## Sections, in this order

| Section | Content | Size (simple IP) |
|---------|---------|------------------|
| Badges | Line 1: version, license. Line 2: CI, lint, sim, syn | |
| Title, pitch | One bold sentence, then "Part of the Asylum project, a collection of small IP cores, written to be read and learned from." | 3 lines |
| Table of Contents | Numbered links to the 13 sections below, always kept | 15 lines |
| Overview | What the IP is for, in 3 to 5 sentences | |
| Features | At most about 8 short bullets, one fact each | |
| Block Diagram | `doc/<NAME>-Overview.png` (page Overview of `doc/<NAME>.drawio`) | |
| Getting Started | Core name, VHDL instantiation, link to [using-an-ip.md](using-an-ip.md) | |
| Hardware Interfaces | One table `Group \| Name \| Direction \| Type \| Description` | |
| Configuration | `Name \| Type \| Default \| Description` | |
| Resources | Two tables (sky130, ECP5), each titled with the IP version, columns `Rule \| Description \| Objective` then the figures; each cell gives the speed figure, then the area figure after a `<br>`; then one line linking to [resources.md](resources.md) | |
| Theory of Operation | What a user needs to understand the behavior, around the figures (FSM, WaveDrom) | |
| Registers | Register list in one sentence, links to `hdl/csr/<X>_csr.md`, `.h`, `.hjson` | |
| Programmer's Guide | Steps, then one short C example that compiles (`gcc -fsyntax-only -I hdl/csr`), with the helpers `reg_wr` / `reg_rd` (base, offset) and `<ip>_wr` / `<ip>_rd` (offset, on `<IP>_BASE`) of [using-an-ip.md](using-an-ip.md#registers) | |
| Design Verification | Testbenches, one line per scenario, what is not simulated, link to [verification.md](verification.md) | |
| Dependencies and Related IPs | One table `Core \| Repository \| Purpose` | |
| License | One line | |

A section with nothing to say is one line ("This IP has no software-visible registers."), never
removed.

Target: about 220 lines for a simple IP, about 350 for a complex one.

## Writing rules

- English. Every statement backed by the sources: regenerate from `hdl/`, `hdl/csr/*.hjson`, the
  `.core`, `sim/`, `syn/`, never from the previous README text alone.
- Say each fact once, in the section where the reader looks for it.
- One idea per sentence. No chains of parentheses.
- Describe what a user must know. Corner cases belong to the scenario headers of the testbench,
  unless they change how the IP is used.
- Let the figures carry the explanation: the text adds what they cannot show.
- No version history in the README (no "since 3.2.0", "before 4.0.0"): it is in the `.core` and
  in git.
- Things common to every IP (FuseSoC setup, SBI, verification flow, synthesis method) are linked,
  never copied: [using-an-ip.md](using-an-ip.md), [verification.md](verification.md),
  [resources.md](resources.md).
- Internal units are named in the hierarchy table. Their ports are documented only if a user can
  instantiate them alone.

## Other rules

- No VLNV line: the version badge shows it.
- Block diagram and FSM: pages Overview and FSM of `doc/<NAME>.drawio`, exported to
  `doc/<NAME>-Overview.png` and `doc/<NAME>-FSM.png` (`make -C doc`).
- Timing diagrams: WaveDrom source `doc/<NAME>-<what>.json`, rendered `doc/<NAME>-<what>.svg`
  (`make -C doc`), shown as images. No ASCII timing diagrams.
- No CPU named (OpenBlaze, PicoBlaze, RISC-V) outside the CPU and SoC IPs. No comparison with
  other cores.
- Registers: link to the generated `hdl/csr/<X>_csr.md`, never copy its tables.
- Every table of figures (area, performance, frequency) gives the IP version in its title, then
  the columns Rule (the target name, without `make`) and Description (the configuration).
