# Pinnacle — Electrical Design

Pinnacle rev-A: NXP i.MX 93 EV-charge controller and energy gateway with enclosure. This folder holds the electrical design: the KiCad project for the 10-layer 202 × 100 mm 1.6 mm thick PCB, with the fabrication, assembly, BOM, 3D and ERC/DRC outputs generated from it. The enclosure is in [Mechanical Design](../Mechanical%20Design/). [Back to overview](../README.md).

![Pinnacle PCB, 3D view](images/Pinnacle-pcb.png)

## Board

- Size: 202 × 100 mm, 10 layers, 1.6 mm thick
- Corner radius: 1.5 mm
- Max component height: 23.0 mm top, 2.5 mm bottom
- Mounting holes: 4

The design has 539 parts and 595 nets across 13 schematic sheets.

## Schematic sheets

| # | Sheet | Content |
|---|---|---|
| 8.1 | Power_In | 9-36 V DC input protection, hot-swap and housekeeping rails (76 parts) |
| 8.2 | PMIC | PCA9451A PMIC, 32.768 kHz crystal and rail bulk decoupling (16 parts) |
| 8.3 | SoC_Power_Boot_Debug | i.MX 93 supplies, straps, POR, JTAG/SWD and test points (29 parts) |
| 8.4 | LPDDR4X | 2 GB LPDDR4X x16 and reference generation (8 parts) |
| 8.5 | Storage | 32 GB eMMC, octal NOR and microSD (12 parts) |
| 8.6 | Ethernet | 2x DP83867IR gigabit PHY and vertical magjacks (22 parts) |
| 8.7 | USB_Service | Service USB-C, USB2422, FT4232H, USB2514B and JTAG (54 parts) |
| 8.8 | Display_Camera_Audio | LVDS/DSI/CSI, NFC antenna, audio codec and speaker amp (28 parts) |
| 8.9 | EV_Control | CP/PP generator and measurement, PLC, lock and PT1000 inputs (53 parts) |
| 8.10 | Field_IO | Isolated 24 V DI/FB inputs, high-side DO outputs and 24 V field (31 parts) |
| 8.11 | Mains_Meter | Three-phase ADE9000 meter front end, reinforced isolation (71 parts) |
| 8.12 | Relays | Contactor relays, drivers and hardware interlock gates (16 parts) |
| 8.13 | Comms_Wireless | Isolated CAN/RS-485, LTE M.2, Wi-Fi 6, TPM, RTC and LEDs (123 parts) |

## Bill of materials

| Variant | Line items | Parts placed | Manufacturers |
|---|---|---|---|
| STD | 174 | 488 | 37 |
| FULL | 195 | 533 | 43 |

CSV and XLSX lists are in [`bom/`](bom/). The same data is in `docs/bom-summary.md`.

## Verification

| Check | Result |
|---|---|
| ERC | 0 violations |
| DRC | 0 violations, 256 unconnected items, 0 schematic parity errors |

Full reports are in [`reports/`](reports/). Results are published as reported.

## Folder guide

| Path | Contents |
|---|---|
| `kicad/` | KiCad project: hierarchical schematic, PCB, symbol and footprint libraries, design rules |
| `fab/` | Fabrication data: Gerbers and drill files, IPC-2581, IPC-D-356 netlist, ODB++ |
| `assembly/` | Pick-and-place and test-point lists |
| `bom/` | Bills of materials per variant (CSV, XLSX) and the approved vendor list |
| `3d/` | 3D model (STEP), board outline (DXF) and renders |
| `reports/` | ERC and DRC reports (JSON and text) |
| `docs/` | Schematic, fabrication and assembly PDFs, plus generated overview, BOM and verification summaries |
| `images/` | Images used by this README |
| `interface.yaml` | Electrical-to-mechanical interface contract (identical to the copy in the mechanical folder) |

## Using this as a starting point

This is a complete reference design. To build your own product from it:

1. Open `kicad/Pinnacle.kicad_pro` in KiCad.
2. Change the board outline, connectors and parts for your product, then update the schematic and layout.
3. Re-run ERC and DRC and regenerate the Gerbers, drill files, BOM and pick-and-place.
4. If the outline, mounting holes or connector positions moved, update `interface.yaml` in both folders (Electrical Design and Mechanical Design), then re-run the enclosure fit check.

The design files are native KiCad and FreeCAD projects, so they can be edited directly. The scripts that generated them are not part of this repository. Re-verify everything before you order boards or tooling.

## Changelog

### rev-A

- Initial release: schematic, routed PCB, fabrication and assembly outputs, and enclosure model.

## License

Copyright 2026 Soccentric. This source describes Open Hardware and is licensed under the CERN-OHL-P v2 (permissive). You may use, modify and distribute it, including commercially, provided the license text and notices are kept. See [LICENSE](../LICENSE) for the full text.
