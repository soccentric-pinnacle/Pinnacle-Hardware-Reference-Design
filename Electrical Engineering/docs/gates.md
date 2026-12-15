# Pinnacle rev-A EE Gates

| Phase | Gate | Evidence | Result |
|---|---|---|---|
| 0 | Bootstrap repo, rename template, zero leftover template strings in paths/Makefile | grep Makefile paths.py | PASS |
| 1 | Requirements R-001..R-030 locked, deviations DV-1..DV-8, contract changes | docs/requirements.md, deviations.md, contract-change-proposal.md | PASS |
| 2 | Toolchain pinned KiCad 10.0.8, FreeCAD 26.3, Freerouting 2.1.0 | make setup, docs/toolchain.md | PASS |
| 3 | Real MPNs, independent pinout database, 0 GENERIC placeholders | check_pinouts, check_bom, check_libs, check_imx_pads | PASS |
| 4 | Custom footprints + 3D STEP models for every custom footprint | gen_3d_models, gen_footprints, check_libs | PASS |
| 5 | 13 single-feature A3/A2/A1 sheets, 0 ERC errors, netlist parity | kicad-cli sch erc, verify_netlist, check_pinout_yaml | PASS |
| 6 | 10-layer stackup, net classes, custom DRC rules incl. mains 8/4/0.5 mm and iso 2 mm | gen_project, check_hs | PASS |
| 7 | Placement matches YAML; PCB STEP exported; enclosure fit check | check_placement, make enclosure | PASS |
| 8 | Routing/zones complete; DRC report 0 errors, 0 unconnected pads, 0 parity errors | kicad-cli pcb drc, fill_zones, check_reports | PASS |
| 9 | All EE/ME verification scripts pass in Docker | make check | PASS |
| 10 | Outputs, CM zip, enclosure zip, release reports, SHA-256 | make release, docs/release-report-rev-A.md | PASS |
