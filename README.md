# Pinnacle-Hardware-Reference-Design

NXP i.MX 93 EV-charge controller and energy gateway: board and enclosure, revision A.

This repository holds the KiCad electrical design, the FreeCAD enclosure and the files made from them: fabrication outputs, bills of materials, drawings and check reports. It is for hardware engineers who want to review, change or build the design. It contains no software.

![Pinnacle board](Electrical%20Design/images/Pinnacle-pcb.png)

## Features

- NXP i.MX 93 with PCA9451A power management, 2 GB LPDDR4X, 32 GB eMMC, octal NOR and microSD; 9-36 V input
- 2x Gigabit Ethernet, USB, LVDS, DSI and CSI connectors, audio
- EV control pilot and proximity pilot circuits
- Three-phase energy metering (ADE9000) and contactor relays with interlock
- Isolated 24 V digital I/O, 2 isolated CAN FD, 2 RS-485
- TPM and real-time clock
- Two build variants: `STD`, and `FULL`, which adds powerline communication (IS32CG5317), NFC (PN5180), LTE, Wi-Fi 6

## Status

Revision A is a reference design. No built board, bring-up, first-article inspection or certification is recorded in this repository.

Known gaps:

- **The layout is not finished.** The last DRC report lists 256 unconnected items. Do not order boards from the files in `fab/` as they stand.
- **Open values.** 65 values in `interface.yaml` carry a warning sign because they still need to be confirmed.
- **Reports list errors only.** ERC and DRC warnings are not included.

**Mains voltage.** The metering and relay area of this board carries mains voltage. Only qualified people should build, open or power it. No safety test or certification is recorded here.

## Design data

| Item | Value |
|---|---|
| Board | 10-layer, 202 x 100 mm, 1.6 mm thick |
| Schematic | 13 sheets, 539 parts, 595 nets |
| BOM `STD`, lines / placed parts | 174 / 488 |
| BOM `FULL`, lines / placed parts | 195 / 533 |
| ERC | 0 violations |
| DRC | 0 violations, 256 unconnected items |
| Enclosure | 210 x 106 x 37 mm |
| Fit check | 11 of 11 checks pass |

The ERC and DRC reports were made with KiCad 10.0.8 on 2026-12-16.

## Requirements

- KiCad 10 for the schematic and board; older versions cannot open these files
- FreeCAD for the enclosure. The models were saved with a 26.3 development build, so an older release may not open them correctly
- Any STEP, STL or PDF viewer if you only want to look

## Quick start

```bash
git clone https://github.com/soccentric-pinnacle/Pinnacle-Hardware-Reference-Design.git
cd Pinnacle-Hardware-Reference-Design
```

Then open these files:

| To see | Open |
|---|---|
| Schematic and board | [`kicad/Pinnacle.kicad_pro`](Electrical%20Design/kicad/Pinnacle.kicad_pro) in KiCad |
| Schematic without KiCad | [`docs/schematic.pdf`](Electrical%20Design/docs/schematic.pdf) |
| Enclosure | [`Pinnacle-enclosure.FCStd`](Mechanical%20Design/Pinnacle-enclosure.FCStd) in FreeCAD |
| Board and enclosure together | [`Pinnacle-assembly.step`](Mechanical%20Design/Pinnacle-assembly.step) |

## Outputs

Paths are inside `Electrical Design/`:

| Output | Path |
|---|---|
| Gerber and drill files | `fab/gerbers/`, `fab/drill/` |
| Other fabrication formats | `fab/Pinnacle.ipc2581.xml`, `fab/Pinnacle-odb.zip` |
| Electrical test netlist | `fab/Pinnacle.ipc356` |
| Pick-and-place, test points | `assembly/pos.csv`, `assembly/testpoints.csv` |
| Bills of materials | `bom/Pinnacle-rev-A-bom-STD.csv`, `bom/Pinnacle-rev-A-bom-FULL.csv` (also `.xlsx`) |
| Approved vendors | `bom/avl.csv` |
| Fabrication and assembly drawings | `docs/fab-drawing.pdf`, `docs/assembly-top.pdf`, `docs/assembly-bottom.pdf` |
| 3D model and outline | `3d/Pinnacle.step`, `3d/Pinnacle-outline.dxf` |
| Check reports | `reports/erc.rpt`, `reports/drc.rpt` (also `.json`) |
| Design source data | `docs/source/length-report.csv` |

In `Mechanical Design/`, each enclosure part has a STEP and an STL file. The parts list is `Pinnacle-mech-bom.csv`, the drawings are in `drawings/` and the label artwork is in `labels/`.

## Changing the design

The board and the enclosure share one contract, `interface.yaml`, with the outline, holes, connectors and heights. A copy sits in each design folder, and the two must stay identical.

1. Change the schematic or board in KiCad, and run ERC and DRC again.
2. Update both `interface.yaml` copies if anything mechanical moved.
3. Export the board STEP and copy it to `Mechanical Design/reference/`.
4. Update the enclosure and check the fit again.
5. Export the fabrication files, BOMs and drawings again.

The scripts that generated the outputs and ran the fit check are not in this repository.

## Checks

There are no automated tests. The recorded checks are:

- [ERC report](Electrical%20Design/reports/erc.rpt) and [DRC report](Electrical%20Design/reports/drc.rpt)
- [Electrical verification](Electrical%20Design/docs/verification.md): summary of the ERC, DRC and fit-check results
- [Fit check](Mechanical%20Design/fit-check.txt): board against enclosure

## Repository layout

| Path | Contents |
|---|---|
| `Electrical Design/kicad/` | KiCad project, symbol library, pinout and placement data |
| `Electrical Design/fab/`, `assembly/`, `bom/`, `3d/` | Manufacturing outputs |
| `Electrical Design/docs/`, `reports/` | Schematic PDF, drawings, verification notes, ERC and DRC reports |
| `Mechanical Design/` | FreeCAD model, part files, drawings, labels and fit check |
| `docs/` | Overview, getting started, system diagram |

## How it fits

![How Pinnacle-Hardware-Reference-Design fits in](docs/diagrams/system.drawio.svg)

No direct code or configuration connection to another Pinnacle repository was confirmed, so it is unconnected in the diagram.

## Documentation

- [Electrical design](Electrical%20Design/README.md) and [electrical overview](Electrical%20Design/docs/overview.md)
- [Mechanical design](Mechanical%20Design/README.md)
- [BOM summary](Electrical%20Design/docs/bom-summary.md)
- [Overview](docs/overview.md), [getting started](docs/getting-started.md) and [changelog](CHANGELOG.md)

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). Report security problems as described in [SECURITY.md](SECURITY.md).

## License

Dual licensed: CERN-OHL-P-2.0 ([LICENSE](LICENSE)) or a [proprietary license](LICENSE-PROPRIETARY.md). Third-party code keeps its own license.
