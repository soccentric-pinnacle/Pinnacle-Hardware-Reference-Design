# Pinnacle — Mechanical Design

Pinnacle rev-A: NXP i.MX 93 EV-charge controller and energy gateway with enclosure. This folder holds the mechanical design: the FreeCAD enclosure model with STEP and STL exports, drawings, labels, a mechanical BOM and the board-to-enclosure fit check. The board is in [Electrical Design](../Electrical%20Design/). [Back to overview](../README.md).

![Pinnacle enclosure, 3D view](images/Pinnacle-enclosure.png)

## Enclosure

|  |  |
|---|---|
| Overall size | 210.0 x 106.0 x 37.0 mm |
| Parts | base, card-flap, front-cover, mains-shield, plunger-rec |
| Model | Pinnacle-enclosure.FCStd |

## Mechanical bill of materials

| Part | Qty | Description |
|---|---|---|
| Base | 1 | PC V-0 CTI>=600 injection moulded |
| FrontCover | 1 | PC V-0 CTI>=600 injection moulded |
| MainsShield | 1 | PC V-0 CTI>=600 injection moulded |
| CardFlap | 1 | PC V-0 smoke injection moulded |
| PlungerREC | 1 | PC injection moulded |
| PE spring, stainless 1.4310 | 1 | Pinnacle PE-spring rev-A |
| PT K30x8 A2 Torx screw | 3 | EJOT PT K30x8 WN 5412 |
| PA66 plastic-forming screw | 1 | EJOT PT K30x8 PA66 |
| M.2 standoff + M2x3 screw | 1 | Wurth 9774015243R + M2x3 |
| Thermal pad 1.5 mm 20x30 | 1 | Bergquist GP3000S30 1.5 mm |
| Light-pipe array 4x dia 3.0 L=26.9 | 1 | Bivar LPV4-0300D |
| Light-pipe single dia 3.0 L=26.9 | 1 | Bivar LPV1-0300D |
| Pluggable terminal plugs (coding set) | 1 | Phoenix GMSTB/MSTB/MC/FMC set |
| SMA/RP-SMA bulkhead + cables | 3 | Amphenol RF 336306-12-0150 / 132289 |
| Seal wire + lead seal | 1 | Installer seal kit |
| Rating / hazard / card labels | 3 | 3M 7871 laser labels |

The full list is in [`Pinnacle-mech-bom.csv`](Pinnacle-mech-bom.csv).

## Board-to-enclosure fit check

11 of 11 checks pass. Results are published as reported; details and measured values are in [`fit-check.txt`](fit-check.txt).

| # | Check | Result |
|---|---|---|
| 1 | no interference | PASS |
| 2 | params derived values equal YAML | PASS |
| 3 | board in guide slots; on H1-H4; ribs through slots >=0.20/side; cover rib clears bridge parts 0.5 mm | PASS |
| 4 | creepage/clearance | PASS |
| 5 | every opening sized per rule; webs >= 1.5 mm; plugs insert/pull along facing | PASS |
| 6 | light pipes seated on LEDs +/-0.1 mm, tip flush with cover +/-0.2 mm | PASS |
| 7 | tamper SW_TAMP closed with 1.0 mm preload home, open when cover lifted 1.0 mm | PASS |
| 8 | SD/SIM insertion | PASS |
| 9 | outer width 210 +/-0.2 mm; DIN TS35 EN 60715; PE spring touches H1 pad and rail | PASS |
| 10 | fit checks use the real KiCad-exported PCB STEP | PASS |
| 11 | every connector/opening verified in 3D, 0 NOT VERIFIED | PASS |

## Folder guide

| Path | Contents |
|---|---|
| `*.FCStd` | FreeCAD parametric enclosure model |
| `*.step` | Part and assembly STEP models |
| `*.stl` | Part STL meshes |
| `*mech-bom.csv` | Mechanical bill of materials |
| `drawings/` | 2D drawings of each part and the assembly (PDF/SVG) |
| `labels/` | Label and legend artwork (PDF/SVG) |
| `reference/` | The board's STEP model the enclosure was fitted against |
| `fit-check.txt` | Board-to-enclosure fit check results and assumptions |
| `images/` | Images used by this README |
| `interface.yaml` | Electrical-to-mechanical interface contract (identical to the copy in the electrical folder) |

## Drawings

- [`Pinnacle-assembly-instructions.pdf`](drawings/Pinnacle-assembly-instructions.pdf)
- [`base.pdf`](drawings/base.pdf)
- [`card-flap.pdf`](drawings/card-flap.pdf)
- [`front-cover.pdf`](drawings/front-cover.pdf)
- [`mains-shield.pdf`](drawings/mains-shield.pdf)
- [`plunger-rec.pdf`](drawings/plunger-rec.pdf)

## Using this as a starting point

This is a complete reference design. To build your own product from it:

1. Open the `.FCStd` model in FreeCAD, or start from the STEP files in any CAD tool.
2. Change the enclosure to match your board: outline, openings and mounting positions.
3. Replace `reference/*.step` with your own board's STEP export from Electrical Design/3d/ and check the board against the enclosure for interference.
4. Keep `interface.yaml` identical in both folders; it is the contract between them.

The design files are native KiCad and FreeCAD projects, so they can be edited directly. The scripts that generated them are not part of this repository. Re-verify everything before you order boards or tooling.

## Changelog

### rev-A

- Initial release: schematic, routed PCB, fabrication and assembly outputs, and enclosure model.

## License

Copyright 2026 Soccentric. This source describes Open Hardware and is licensed under the CERN-OHL-P v2 (permissive). You may use, modify and distribute it, including commercially, provided the license text and notices are kept. See [LICENSE](../LICENSE) for the full text.
