# Pinnacle rev-A 10-Layer Stackup and Routings
Board 202 x 100 mm, 1.6 +/-0.10 mm, ENIG, matte black mask #08080A, white silk, Tg >=170, CTI >=600 (material group I), impedance coupons required.
| Layer | Use | Plane / routing |
|---|---|---|
| L1 F.Cu | Components + signals | routing, 35 um |
| L2 In1.Cu | GND reference | solid GND (SELV outline) |
| L3 In2.Cu | Signals (LPDDR4X, RGMII, USB, LVDS) | routing |
| L4 In3.Cu | GND reference | solid GND |
| L5 In4.Cu | Power A: +5V_SYS (SELV) + GND_MTR (mains zone) | power plane / limited routing |
| L6 In5.Cu | Power B: +3V3_SOC (SELV) | power plane / limited routing |
| L7 In6.Cu | GND reference | solid GND |
| L8 In7.Cu | Signals | routing |
| L9 In8.Cu | GND reference | solid GND |
| L10 B.Cu | Signals + low components <=2.5 mm | routing |
Mains zone all layers: only MAINS_* and GND_MTR; no SELV copper in mains outline or 8 mm band. Per-rail pours: +5V_SYS In4, +3V3_SOC In5, GND In1/In3/In6/In8; GND_MTR In4 mains area. Net classes per gen_project.py; length/skew limits documented in docs/length-report.csv.
