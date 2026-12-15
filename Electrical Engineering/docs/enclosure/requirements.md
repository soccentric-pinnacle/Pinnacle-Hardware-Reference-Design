# Pinnacle rev-A Enclosure Requirements

| ID | Requirement | Limit / value | Source | Verification |
|---|---|---|---|---|
| REQ-001 | 12-module DIN housing outer dimensions | 210 x 106 x 37.0 mm | interface.yaml enclosure_reference | fit check 2/9 |
| REQ-002 | Base, FrontCover, MainsShield, CardFlap, PlungerREC manufactured by script | 5 parts | ME §5.1 | generate.py, drawings |
| REQ-003 | Material PC V-0, CTI >=600 V (PLC 0), GWIT >=775 C | UL 94 V-0 | ME §1 | drawings, BOM |
| REQ-004 | PCB 202 x 100 x 1.6 +/-0.10 in guide slots | 1.0 mm capture/side, 0.125 min clearance | interface.yaml guide_slot | fit check 3 |
| REQ-005 | Bosses H1-H4 under PCB, PT K30 A2 / PA66 screw | OD 7.5/6.0, core 2.4, Zenc 0..6 | ME §5.1 | fit check 3/9 |
| REQ-006 | Mains barrier rib 1.50 +0/-0.05 through 2.0 slot | gap 0.20 min / 0.325 max | interface.yaml mains_zone | fit check 3 |
| REQ-007 | Cover rib overlap 3.0 mm, step over bridge parts 0.5 mm | U_ISOM/K1/K2 | ME §5.1 | fit check 3 |
| REQ-008 | Mains-SELV creepage >=8.0 mm, air >=5.5 mm | CAT III 300 V PD2 | IEC 60664-1 | fit check 4 |
| REQ-009 | All terminal windows per YAML rule +0.5 mm/side | plug envelope | ME §7.1 | fit check 5/11 |
| REQ-010 | All cover openings per YAML rule +0.5 mm/side | front_items/light pipes/antennas | ME §7.2 | fit check 5/11 |
| REQ-011 | Webs between openings >=1.5 mm | min_web 1.5 | interface.yaml board | fit check 5 |
| REQ-012 | Light pipes Ø3.0 OD, Ø3.1 holes, length 26.9 mm | tip flush +/-0.2 | interface.yaml light_pipe | fit check 6 |
| REQ-013 | Tamper finger presses SW_TAMP 1.0 mm preload, opens +1 mm | D2F-01 travel | ME §7.2 | fit check 7 |
| REQ-014 | Card slots SD/SIM at bottom wall behind CardFlap | travel 2.0, recess 1.7 | interface.yaml card_slots | fit check 8 |
| REQ-015 | MainsShield finger-safe IP20, seal wire holes | IEC 60529 IP20 | ME §5.1/§3 | drawing, fit check 11 |
| REQ-016 | PE spring contacts H1 bottom pad and DIN rail | H1 net GND_PE | interface.yaml mounting_holes | fit check 9 |
| REQ-017 | Thermal conductance G_enc=0.65 W/K, ambient rating | -30..+50 C, FULL cap 16 W >45 C | ME §8 | thermal.md |
| REQ-018 | Real PCB STEP fit test 11/11, 0 NOT VERIFIED connectors | no placeholder | README DoD | fit-check.txt |
| REQ-019 | Drawings per part, assembly instructions, 1:1 labels, mech BOM | all outputs | ME §10/E.1 | check_outputs |
| REQ-020 | Build-house release zip with SHA-256 and README-build-house | build release | ME §12 | make release |
