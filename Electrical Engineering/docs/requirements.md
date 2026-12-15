# Pinnacle rev-A Requirements Baseline

IDs map spec/product.md, spec/electrical.md and spec/interface.yaml to executable gates.

| ID | Domain | Requirement | Quantitative Limit | Source | Verification Gate |
|---|---|---|---|---|---|
| R-001 | Product | Production NXP i.MX 93 silicon MIMX9352CVTXMAB (14x14, 0.65 mm, industrial) | Tj <= 105 C | product.md §0/§1 | check_bom, check_rails |
| R-002 | Product | Variants STD and FULL; FULL adds LTE M.2, Wi-Fi/BT, NFC, Green PHY | exact BOM split | product.md §0 | check_bom, check_outputs |
| R-003 | Debug | Fitted 10-pin Cortex JTAG/SWD header + TC2050 pads | 10-pin, 1.27 mm | product.md §2 | check_bootmodes, verify_netlist |
| R-004 | Programming | Service USB-C -> USB2422 -> USB1 serial download (`uuu`) + FT4232H | VBUS 5 V, CC 5.1k | product.md §0 | check_backpower |
| R-005 | Debug | FT4232H ch B LPUART1, ch C LPUART2, ch D POR/ONOFF/BOOT_MODE1 | 3.3 V logic | product.md §0 | check_pin_map, check_backpower |
| R-006 | Storage | 32 GB industrial eMMC 5.1 on uSDHC1, octal NOR backup, microSD | 8-bit, 1.8 V I/O | product.md §2 | check_rails, verify_netlist |
| R-007 | Power | Input 9-36 V DC, 24 V AC not supported, TVS + hot-swap 11 A | 41 W cont / 82 W 0.3 s | electrical.md §6.2/6.4 | check_power, check_bom |
| R-008 | Power | Rails +5V_SYS, +5V_PORT, +3V3_PER, +3V3_M2, +3V3_SOC, +12V_ACT, +24V_FIELD | see power-budget.md | electrical.md §6.1 | check_power, check_rails |
| R-009 | Power | PCA9451A PMIC VDD_SOC dual-phase 0.90 V OD / 0.85 ND / 0.80 LD | 6.0 A | electrical.md §6.1 | check_rails, verify_netlist |
| R-010 | Power | LPDDR4X 2 GB x16 on VDD1/VDD2/VDDQ, ZQ 240R, VREF divider | 16-bit | product.md §2 | check_rails, check_hs |
| R-011 | Signals | 2x GbE DP83867IR RGMII + magjacks, ETH1 TSN | 1000BASE-T | product.md §2 | check_pin_map, check_hs |
| R-012 | Signals | USB2 -> USB2514B -> USB-A, M.2 LTE, touch, LVDS touch | 4 ports | product.md §2 | verify_netlist |
| R-013 | Signals | LVDS 4-lane lock I-PEX 40-pin default, DSI 30-pin FPC, CSI 22-pin FPC | 100 ohm diff | product.md §2 | check_hs |
| R-014 | Signals | CP/PP generator +/-12.00 V and ratiometric ADC measurement | +/-0.6 V, 0.0625 slope | electrical.md §7.6 | check_power, cp-design.md |
| R-015 | Isolation | Mains zone <=80x40 mm, 8.0 mm reinforced band all layers, routed 2.0 mm slot | >=8.0 mm creepage, >=5.5 air | interface.yaml mains_zone | check_creepage, check_hs |
| R-016 | Isolation | ISOW7841/ISO7741 bridge parts straddle x=84; K1/K2 straddle y=44 | body barrier | interface.yaml | check_placement, check_creepage |
| R-017 | Metering | ADE9000 3-phase meter, CT burden 4x10R, dividers 5x200k+1k, TVS/MOV | class 1 indicative | electrical.md §3, §6.4 | check_bom, check_creepage |
| R-018 | Relays | K1/K2 12 V coils, reinforced contacts, hardware AND interlock | PG & RCD_OK & EN_EXP & EN_SOC | electrical.md §7.7 | verify_netlist, check_bom |
| R-019 | Field I/O | 4 isolated 24 V DI (common DI_COM), 2 FB inputs, 2 DO 0.25 A, 24V_OUT 0.1 A | IEC 61131-2 type 1/3 | electrical.md §5/§6.4 | check_bom, verify_netlist |
| R-020 | Comms | 2x isolated CAN-FD (ISOW1044), 2x isolated RS-485 (ADM2587E) with TVS/GDT | 500 V functional isolation | interface.yaml keepout | check_creepage, verify_netlist |
| R-021 | Wireless | FULL: LTE M.2 B-key 3042 USB + nano-SIM/eSIM, Murata 2EL Wi-Fi 6/BT, PN5180 NFC | module MPNs | product.md §3 | check_bom, verify_netlist |
| R-022 | Security | TPM 2.0 SLB9672, RV-3028 EVI RTC + supercap, cover tamper switch | EVI timestamp unpowered | product.md §3 | check_bom, verify_netlist |
| R-023 | Audio | SAI1 codec TLV320AIC3104 + TPA2013D1 speaker <=2 W | 4-8 ohm | product.md §2 | verify_netlist |
| R-024 | Protection | ESD on all external ports; TVS on comms/power; no PE in mains zone | IEC 61000-4-2 | electrical.md §6.4 | check_bom, compliance.md |
| R-025 | Thermal | Internal dissipation budget equals YAML heat_sources and ME §8 | 6.52/13.47/18.33/27.97 W | electrical.md §6.2 | check_thermal, enclosure fit check |
| R-026 | Geometry | Board 202 x 100 x 1.6 +/-0.10 mm, 10 layers, ENIG, matte black mask | 210 mm DIN housing | interface.yaml board | check_placement |
| R-027 | Mechanical | DIN housing base/cover/shield/flap/plunger fit real PCB STEP, 11/11 checks | IP20, TS35 | interface.yaml enclosure | make enclosure, check_outputs |
| R-028 | Test | T1-T17 test spec, hi-pot 3.0 kV AC 60 s trip 1 mA, secure-boot provisioning | <1 mA | electrical.md §17/§18 | test-spec.md, release checks |
| R-029 | Compliance | CE/UKCA/FCC, EN 62368-1/IEC 61010-1, IEC 61851-1, RoHS 3, REACH | CAT III 300 V PD2 | electrical.md §3 | compliance.md |
| R-030 | Release | CM mfg zip and build-house enclosure zip with SHA-256 and complete reports | SHA-256 printed | README Definition of Done | make release |
