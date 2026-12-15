# Pinnacle rev-A Compliance and Protection

Target standards: CE / UKCA, FCC Part 15 Class A, EN 62368-1 / IEC 61010-1, IEC 60664-1 (CAT III 300 V, PD2), IEC 61851-1 Annex A/B, IEC 61851-21-2, ISO 15118-3, RoHS 3, REACH, RED + EN 18031-1 for FULL radios.

| Area | Requirement | Implementation | Evidence |
|---|---|---|---|
| Mains barrier | Reinforced insulation mains-SELV, creepage >=8.0 mm, air >=5.5 mm | 8.0 mm copper-free band, routed 2.0 mm slot, base barrier rib 1.5 mm + cover rib overlap 3.0 mm; bridge parts ISOW7841/ISO7741/K1/K2 | check_creepage, enclosure fit check 4 |
| Input protection | Surge 36 V TVS + 80 V hot-swap 11 A CB + reverse ideal diode | D_TVSIN SMCJ36CA, U_IN LM74700, U_HSC LM5069, Q_IN1/Q_IN2 CSD19534Q5A, R_SNS 2 mOhm | design.py, power-input |
| Comms surge | CAN/RS-485 TVS + 90 V GDT; mains MOV L-N; CT TVS | PESD2CAN/SM712, Bourns 2038-09-SM, TMOV14RP300E, SMBJ6.0CA | check_bom |
| ESD | IEC 61000-4-2 on all external ports | D_USB1-4, D_ETH1/2, D_SD, D_SIM, D_LVDS1-3, D_TC1-6, D_SPK | check_bom |
| Safety interlock | Relays only with PG_3V3 + RCD_OK + RELAY_EN_EXP + RELAY_EN_SOC and Kx_CMD | U_RLY2/U_RLY/U_RLY3 hardware AND chain | verify_netlist, electrical.md §7.7 |
| Fire | PC UL94 V-0, GWIT >=775 C, CTI >=600 V (PLC 0) | enclosure materials/spec | enclosure drawings |
| Hi-pot | 3.0 kV AC 60 s (4.2 kV DC), mains shorted vs SELV shorted, trip 1 mA | CM package instruction | test-spec.md T9, gen_cm_zip |
| Metering / billing | Class 1 indicative, external MID meter for billing on RS-485 | ADE9000 + 0.1% burdens/dividers; billing note | meter-accuracy.md |
| Radios | Antennas external; SMA x2 LTE + RP-SMA Wi-Fi bulkheads (FULL) | ANT1-3 bulkheads; module MHF4 cables | interface.yaml, enclosure fit check 11 |
| Materials | RoHS 3 / REACH, lead-free ENIG, halogen-free laminate option | BOM/AVL declaration | compliance/rohs-reach-requirements.md |
