# 8-bit Pipelined Adder

<div align="center">
  <p><strong>A hierarchical, full-custom CMOS design built in Cadence Virtuoso.</strong></p>
  <img src="docs/images/expanded-8-bit-adder-layout.png" width="800" alt="Expanded physical layout of the 8-bit adder">
  <p><sub>Fully expanded physical layout showing device-level geometry and top-level routing.</sub></p>
</div>

This repository contains the Cadence/OpenAccess design library for an 8-bit
pipelined adder developed for Texas A&M University's ECEN 454/714 VLSI design
labs. The project follows a bottom-up custom-IC flow: transistor-level cells,
schematic simulation, physical layout, extracted views, and hierarchical
assembly into 1-bit, 4-bit, and 8-bit blocks.

> [!IMPORTANT]
> This is an OpenAccess design archive, not an HDL project. The source views are
> binary Cadence database files and require a compatible Cadence/NCSU CDK
> environment.

## Highlights

- Static-CMOS inverter, NAND, XOR, full-adder, and flip-flop building blocks
- Schematic, symbol, custom-layout, and extracted views where available
- Hierarchical 1-bit, 4-bit, and 8-bit adder construction
- Four-bit register blocks and buffered clock-tree planning for pipelining
- Dedicated simulation schematics for primitive cells and lower-level adders
- Portable repository mapping through the included `cds.lib`

## Design hierarchy

```mermaid
flowchart LR
    CMOS["PMOS / NMOS"] --> GATES["Inverter / NAND2 / XOR2"]
    GATES --> ADD1["Full adder / 1-bit adder"]
    ADD1 --> ADD4["4-bit adder"]
    ADD4 --> ADD8["8-bit adder"]

    CMOS --> FF["Flip-flop"]
    FF --> REG4["4-bit register"]
    REG4 --> PIPE["Pipelined top level"]
    ADD8 --> PIPE
    CLK["Buffered clock tree"] --> PIPE
```

The library contains several implementation variants created during the lab
flow. See [the design inventory](docs/DESIGN_INVENTORY.md) for the exact cell
names and available views.

## Physical implementation

### Hierarchical layout

<div align="center">
  <img src="docs/images/hierarchical-8-bit-adder-layout.png" width="760" alt="Hierarchical layout of the 8-bit adder">
  <p><sub>Eight-bit adder layout assembled from two four-bit adder blocks.</sub></p>
</div>

<details>
<summary>Clock-tree and pipeline planning view</summary>

<br>

<div align="center">
  <img src="docs/images/clock-tree-planning-view.png" width="900" alt="Clock-tree and pipeline planning view">
  <p><sub>Development view of the buffered H-tree clock network and pipeline-stage placement.</sub></p>
</div>

</details>

## Requirements

- Cadence Virtuoso with OpenAccess support
- Cadence Spectre for the included simulation setups
- An NCSU CDK installation that defines:
  - `NCSU_TechLib_tsmc02`
  - `NCSU_Analog_Parts`
  - `NCSU_Digital_Parts`
- A Linux/Unix Cadence environment; the library metadata uses the
  `LibraryUnix` namespace

The repository does not include Cadence software, the NCSU CDK, or foundry
technology files.

## Open the project in Virtuoso

1. Clone the repository and enter its root directory.
2. If your site does not already load the NCSU libraries, create a local
   library mapping:

   ```sh
   cp cds.lib.local.example cds.lib.local
   ```

3. Edit `cds.lib.local` so that it includes your NCSU CDK's `cds.lib`.
4. Start Virtuoso from the repository root:

   ```sh
   virtuoso &
   ```

5. Open the `Design` library in Library Manager. The logical
   `8-bit_adder`/`8bit_adder` cells are the apparent upper-level design views;
   confirm the desired implementation in your Cadence installation before
   running verification.

The committed [`cds.lib`](cds.lib) maps the local `Design` library. Machine- or
site-specific paths belong in the ignored `cds.lib.local` file.

## Verification status

The repository preserves simulation cells and several extracted views, but it
does not contain portable run logs or reports proving current DRC, LVS, timing,
or power closure. Before relying on the design, rerun the following in the
target Cadence/PDK environment:

1. Schematic check-and-save and functional simulations
2. DRC on each physical cell and the assembled layout
3. LVS against the corresponding schematics
4. Extracted-view simulation and characterization
5. Top-level clock, timing, power, and area measurements

## Repository layout

```text
.
|-- Design/                    Cadence OpenAccess library
|   |-- Inverter/              Primitive and reusable cell views
|   |-- NAND2/
|   |-- XOR2/
|   |-- Flip#2dFlop/
|   |-- 1bit_adder/
|   |-- 4#2dbit_adder/
|   `-- 8#2dbit_adder/         Higher-level physical implementation
|-- docs/
|   |-- images/                README figures
|   `-- DESIGN_INVENTORY.md    Cell/view status reference
|-- cds.lib                    Portable Cadence library mapping
`-- cds.lib.local.example      Local NCSU CDK mapping template
```

OpenAccess encodes some punctuation in filesystem names. In particular,
`#2d` represents a hyphen, so `8#2dbit_adder` appears as `8-bit_adder` inside
Cadence. Do not rename these directories outside Virtuoso.

## Academic and third-party notice

This is an educational design archive. If you are currently enrolled in a
related course, follow your institution's academic-integrity and collaboration
rules. Cadence, NCSU CDK, TSMC, and Texas A&M University names belong to their
respective owners; their mention does not imply endorsement. No third-party PDK
or course handout is distributed by this repository.

## License

No license has been selected yet. Until the repository owner adds one, the
contents remain under the owner's default copyright and are not licensed for
reuse.
