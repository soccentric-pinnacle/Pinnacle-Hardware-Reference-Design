# Pinnacle rev-A Issues and ⚠ Verification Log

| ID | Item | Status | Resolution / evidence |
|---|---|---|---|
| ISS-016 | USB VBUS divider 30.0k and TXRTUNE 200R per IMX93CEC | RESOLVED | R_VBUS1-4 30.0k, R_TXRT1/2 200R in design.py and check_bom |
| ISS-021 | CT nets all at N potential, 0.5 mm CT-CT, 4 mm to L | RESOLVED | Pinnacle.kicad_dru mains_ct_clearance + mains_ct_phase_barrier; check_hs |
| ISS-022/023 | Mains 8.0 mm band + routed 2.0 mm slot | RESOLVED | interface.yaml, Edge.Cuts slot loops, check_creepage, enclosure fit check 4 |
| ISS-024 | z_datum = pcb_top for YAML | RESOLVED | interface.yaml schema v2, enclosure params derived |
| ISS-025 | Angled terminal header MPN ⚠ | TRACKED | Phoenix MC/MSTB/GMSTBA series MPNs in design.py; verify exact drawing at CM PO |
| ISS-028 | Card slots at bottom wall behind CardFlap | RESOLVED | enclosure CardFlap + Base windows; fit check 8 |
| ISS-029/030 | Light pipes and LED legends | RESOLVED | YAML leds/light_pipe; enclosure drawings + fit check 6 |
| ISS-043/045 | 10-layer 1.6 +/-0.10 stackup | RESOLVED | gen_project stackup, check_hs, enclosure slot clearance 0.125 |
| ISS-046 | Barrier rib 1.5 in 2.0 slot, 0.20..0.33 per side | RESOLVED | enclosure params rib_gap 0.20..0.325, fit check 3 |
| ISS-048 | Board edge copper rules one rule | RESOLVED | Pinnacle.kicad_pro min edge 0.5; check_placement X keepout 2.5 |
| ISS-049 | H4 NPTH no copper | RESOLVED | MountingHole_NPTH, no net, check_placement |
| ISS-051 | Heat sources per BOM ref == YAML == ME §8 | RESOLVED | check_thermal verifies sums; docs/power-budget.md |
| ISS-057 | microSD VDD from SWOUT load switch | RESOLVED | PMIC SWIN/SWOUT nets SD_VDD; design.py |
| ISS-061 | I2C pull-ups to NVCC_AON 3.3 V | RESOLVED | R_I2C1A/B, R_I2C3A/B 2.2k to +3V3_SOC; check_i2c |
| ISS-065 | Straps and unused pins | RESOLVED | R_BM0-3, R_SWB0-3, SW_BOOT, check_bootmodes; NC pads no-connect in schematic |
| ISS-066 | M.2 3042 standoff | RESOLVED | M2_SO in BOM/board-only footprint |
| ISS-071 | "24 V AC NOT SUPPORTED" label | RESOLVED | enclosure rating-label + PCB silkscreen |
| ISS-073 | PT K30 self-forming screws into PC bosses | RESOLVED | enclosure drawings/BOM/fit check |
| ISS-074 | Heat source sum totals | RESOLVED | check_thermal totals 6.52/13.47/18.33/27.97 W |
