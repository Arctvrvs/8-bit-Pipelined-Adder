# Design inventory

The `Design` directory is a Cadence OpenAccess filesystem library bound to the
`NCSU_TechLib_tsmc02` technology library. The table below records the views
currently present on disk; it does not claim that DRC, LVS, simulation, or
characterization passes are current.

| Filesystem cell | Intended role | Schematic | Symbol | Layout | Extracted |
| --- | --- | :---: | :---: | :---: | :---: |
| `Inverter` | CMOS inverter | Yes | Yes | Yes | Yes |
| `NAND2` | Two-input NAND gate | Yes | Yes | Yes | Yes |
| `XOR2` | Two-input XOR gate | Yes | Yes | Yes | Yes |
| `Flip#2dFlop` | Flip-flop | Yes | Yes | Yes | Yes |
| `fulladder` | Full-adder implementation | Yes | Yes | Yes | - |
| `1bit_adder` | One-bit adder built from reusable gates | Yes | Yes | Yes | Yes |
| `4#2dbit_adder` | Four-bit physical implementation | Yes | Yes | Yes | Yes |
| `4bit_adder` | Hierarchical four-bit adder | Yes | Yes | - | - |
| `4bit#2dadder` | Alternate four-bit implementation | Yes | Yes | - | - |
| `4bit_reg` | Four-bit register | Yes | Yes | - | - |
| `8#2dbit_adder` | Apparent eight-bit physical implementation | Yes | Yes | Yes | - |
| `8bit_adder` | Upper-level pipelined hierarchy | Yes | Yes | - | - |
| `inverter_simulate` | Inverter simulation schematic | Yes | - | - | - |
| `NAND2_simulate` | NAND simulation schematic | Yes | - | - | - |
| `XOR2_simulate` | XOR simulation schematic | Yes | - | - | - |
| `Flip#2dFlop_simulate` | Flip-flop simulation schematic | Yes | - | - | - |
| `1bit_adder_simulate` | One-bit adder simulation schematic | Yes | - | - | - |
| `4#2dbit_adder_simulate` | Four-bit adder simulation schematic | Yes | - | - | - |

## OpenAccess naming

The OpenAccess filesystem backend escapes punctuation with hexadecimal codes.
`#2d` is the encoding for `-`, so examples include:

| Filesystem name | Logical Cadence name |
| --- | --- |
| `Flip#2dFlop` | `Flip-Flop` |
| `4#2dbit_adder` | `4-bit_adder` |
| `4bit#2dadder` | `4bit-adder` |
| `8#2dbit_adder` | `8-bit_adder` |

Do not rename OpenAccess cell or view directories with ordinary filesystem
tools. Perform logical renames from Cadence so its metadata stays consistent.

## External library references

The database contains references to the following libraries, which must be
provided by the local NCSU CDK installation:

- `NCSU_TechLib_tsmc02`
- `NCSU_Analog_Parts`
- `NCSU_Digital_Parts`

These external technology and component libraries are intentionally not
vendored into this repository.
