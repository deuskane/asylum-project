# README model of the Asylum IPs

Every IP README follows this model. Start from [readme-template.md](readme-template.md): it holds
the fixed text (comment line, badges, links, license line) and every section with placeholders.
This page gives the rules that the template cannot show.

## Table of Contents

1. [Placeholders](#placeholders)
2. [Sections, in this order](#sections-in-this-order)
3. [Writing rules](#writing-rules)
4. [Diagrams](#diagrams)
5. [Tables](#tables)
6. [Alerts](#alerts)

## Placeholders

| Placeholder | Meaning | Timer | UART |
|-------------|---------|-------|------|
| `<repo>` | Repository name | `asylum-component-timer` | `asylum-communication-uart` |
| `<Title>` | Title of the README | `Timer` | `UART` |
| `<core>` | Core name, without version | `asylum:component:timer` | `asylum:communication:uart` |
| `<top>` | Top-level entity | `sbi_timer` | `sbi_UART` |
| `<ip>` | IP name in lower case: package `<ip>_pkg`, C helpers, files of `doc/` | `timer` | `uart` |
| `<IP>` | IP name in upper case: `<IP>_BASE` | `TIMER` | `UART` |
| `<X>` | Register bank name, as in `hdl/csr/<X>.hjson` | `timer` | `UART` |
| `<version>` | IP version, from the `.core` | `4.1.0` | `4.0.0` |

## Sections, in this order

| Section | Content |
|---------|---------|
| Comment, badges | Fixed (template) |
| Title, pitch | One bold sentence, then the fixed "Part of the Asylum project" line |
| Table of Contents | The 13 sections below, numbered, always kept |
| Overview | What the IP is for, in 3 to 5 sentences |
| Features | 4 to 8 short bullets, one fact each |
| Block Diagram | `doc/<ip>-Overview.png` |
| Getting Started | Fixed sentence with `<core>` and the link to using-an-ip.md, then a VHDL instantiation of `<top>` |
| Hardware Interfaces | "Top-level entity" line, then one table `Group \| Name \| Direction \| Type \| Description`. Groups in this order: Clock, reset; Bus; the groups of the IP; Interrupt; Debug. Then one `###` subsection per unit that a user can instantiate alone |
| Configuration | `Name \| Type \| Default \| Description` |
| Resources | Two tables, sky130 then ECP5 (see [Tables](#tables)), then the fixed link to resources.md, optionally followed by one sentence about a figure |
| Theory of Operation | First the hierarchy table `File \| Unit \| Role` (every unit of `hdl/`, the generated register bank included), then one `###` subsection per topic (data path, FSM, interrupts...) |
| Registers | One sentence with the register names and offsets, then the fixed three links to `hdl/csr/<X>_csr.md`, `.h` and `.hjson` |
| Programmer's Guide | Numbered steps, optional alerts for the pitfalls (see [Alerts](#alerts)), then `### Example`: one short C example that compiles with `gcc -Wall -fsyntax-only -I hdl/csr`. It copies the helpers of the template verbatim, so that it compiles on its own |
| Design Verification | One sentence per testbench (file, DUT, what it drives), one scenario table per testbench, then "Not simulated: ..." and the fixed link to verification.md |
| Dependencies and Related IPs | One table `Core \| Repository \| Purpose`, with the minimum version in the Core column when the `.core` sets one; then one line: "Used by ...", the related IPs if any, "All the IPs: ..." |
| License | Fixed line |

A section with nothing to say is one line ("This IP has no software-visible registers."), never
removed.

Target length: about 250 lines for a simple IP, about 400 for a complex one. The tables (Resources,
scenarios) follow the IP and are never cut to reach the target.

Details that would make the README longer go to a page of their own next to the code, linked
from the section that needs them (e.g. `sim/README.md` for mutation testing). Such a page also has
a Table of Contents.

## Writing rules

- English. Every statement backed by the sources: regenerate from `hdl/`, `hdl/csr/*.hjson`, the
  `.core`, `sim/`, `syn/`, never from the previous README text alone.
- Say each fact once, in the section where the reader looks for it.
- One idea per sentence. No chains of parentheses.
- Describe what a user must know. Corner cases belong to the scenario headers of the testbench,
  unless they change how the IP is used.
- Let the diagrams carry the explanation: the text adds what they cannot show.
- No version history (no "since 3.2.0", "before 4.0.0", "now"): it is in the `.core` and in git.
- Things common to every IP (FuseSoC setup, SBI, verification flow, synthesis method) are linked
  with the fixed sentences of the template, never copied. The links to these pages are absolute
  (`https://github.com/deuskane/asylum-project/blob/main/doc/...`): an IP repository has no
  `doc/` of the project.
- Internal units are named in the hierarchy table. Their ports are documented only if a user can
  instantiate them alone.
- No VLNV line: the version badge shows it.
- No CPU named (OpenBlaze, PicoBlaze, RISC-V) outside the CPU and SoC IPs. No comparison with
  other cores.
- Spelling: "top level" as a noun, "top-level" as an adjective.

## Diagrams

- Block diagram and FSM: pages Overview and FSM of `doc/<ip>.drawio`, exported to
  `doc/<ip>-Overview.png` and `doc/<ip>-FSM.png` (`make -C doc`).
- Timing diagrams: WaveDrom source `doc/<ip>-<what>.json`, rendered `doc/<ip>-<what>.svg`
  (`make -C doc`), shown as images. No ASCII timing diagrams.

## Tables

- Every table of figures (area, frequency, performance) gives the IP version in its title. Its
  first columns are Rule (the target name, without `make`) and Description.
- Description: the unit, then the generics that differ from their default, as
  `` `GENERIC = value` `` (e.g. `` `timer_v1`, `TICK = 10`, `IT_ENABLE = true` ``). A unit with
  its default generics is the unit alone.
- Resources: one row per `syn_*` target, in the order of the `.core`. Column Objective is
  `speed<br>area`, and each figure cell gives the speed value, then the area value after a `<br>`.
- Scenarios: one row per scenario, `Scenario | Checks`, in the order of `C_TESTS`. Checks is one
  line.
- Registers: link to the generated `hdl/csr/<X>_csr.md`, never copy its tables.

## Alerts

GitHub renders `> [!NOTE]`, `> [!TIP]`, `> [!IMPORTANT]`, `> [!WARNING]` and `> [!CAUTION]` as
colored boxes. Use them for the few facts that a reader must not miss, at most about 3 per README,
1 or 2 sentences each:

| Alert | For | Example |
|-------|-----|---------|
| `NOTE` | A useful fact outside the main flow | The asynchronous inputs are synchronized inside |
| `TIP` | A shortcut or a good practice | Compare two versions on the FF column first |
| `IMPORTANT` | An order or a condition needed for a correct result | Write `timer_byte3` last |
| `WARNING` | Something that can hang or break the system | A blocking access to a full FIFO stalls the CPU |

`CAUTION` is not used. A fact said in an alert is not repeated in the text around it.
