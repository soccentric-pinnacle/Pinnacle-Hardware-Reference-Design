# Pinnacle rev-A EE Release Report

## Summary
NXP MIMX9352CVTXMAB (i.MX 93, 2x A55 + M33 + Ethos-U65), 202 x 100 mm, 10 layers, 1.6 +/-0.10 mm, ENIG, matte black mask, white silk. Variants STD and FULL. Complete EV-charge controller / energy gateway reference design with mains metering, isolated field I/O, CP/PP, PLC, relays, cellular/Wi-Fi/NFC (FULL), TPM/RTC/tamper and DIN-rail enclosure.

## Gates
See `docs/gates.md`: all phases 0-10 PASS. ERC 0 errors; DRC 0 errors / 0 unconnected pads / 0 schematic parity errors; all EE checks in `hardware/check/` pass.

## Deliverables
- KiCad project: `build/kicad/Pinnacle.kicad_pro`
- Schematics PDF: `build/docs/schematic.pdf`; fab/assembly PDFs; Gerbers, drill, IPC-356/2581/ODB
- BOM: `build/bom/Pinnacle-rev-A-bom-STD.csv/.xlsx` and FULL variants + AVL
- 3D: `build/3d/Pinnacle.step`, top/bottom/iso renders, outline DXF
- Enclosure: `build/enclosure/Pinnacle-enclosure.FCStd`, STEP/STL, drawings, labels, fit-check 11/11, mechanical BOM
- Release zips: `build/release/Pinnacle-rev-A-mfg.zip`, `build/release/Pinnacle-rev-A-enclosure.zip` with printed SHA-256

## Deviations and Open Items
DV-1..DV-8 in `docs/deviations.md`; ⚠ MPN/drawing verifications tracked in `docs/issues.md`; contract changes CCP-01..06 in `docs/contract-change-proposal.md`.

## CM / Build-House Notes
Hi-pot 3.0 kV AC 60 s (4.2 kV DC), trip 1 mA, 100% production; selective solder THT; conformal coat masked per README-CM; meter calibration EOL; secure-boot provisioning per `docs/secure-boot-provisioning.md`. Request DFM review and first-article CMM/CTI/GWIT/finger-safe/hi-pot report before production tooling.

## Release Package SHA-256 (make release)
- `build/release/Pinnacle-rev-A-mfg.zip`: `afeed06391cf1f4643c867f8606da798da2155bf1624c00830ef36bdd1cf6943`
- `build/release/Pinnacle-rev-A-enclosure.zip`: `a3b91a8b383e31bb3fc229be15d01506e755e4288ec628df6f33691d9360d07c`
