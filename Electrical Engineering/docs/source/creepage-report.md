# Pinnacle rev-A Creepage and Clearance Report
- Mains zone outline x2.5..80.0, y0..40.0 mm; reinforced gap 8.0 mm all layers; SELV boundary x>=88 or y>=48.
- Routed slot 2.0 +/-0.10 mm along YAML segments: x83-85 y1-16; union x83-85 y40-43 + x37.5-85 y43-45; x17.5-22.5 y43-45. No slot under bridge parts.
- Bridge parts: U_ISOM1 ISOW7841 (VIORM reinforced, pins 1-8 SELV x=89.6, pins 9-16 mains x=78.4, 11.2 mm across); U_ISOM2 ISO7741 (pins 1-8 mains x=78.4, pins 9-16 SELV x=89.6); K1/K2 G2RL-1A-E contacts y=34, coils y=54 (20 mm).
- Custom DRC rules: mains_selv_barrier 8.0 mm, mains_ct_selv_barrier 8.0 mm, mains_phase_barrier 4.0 mm, mains_ct_phase_barrier 4.0 mm, mains_ct_clearance 0.5 mm, iso_field_barrier 2.0 mm.
- Enclosure: base barrier rib 1.50 +0/-0.05 mm in 2.0 mm slot (0.20 min / 0.325 max per side), cover rib overlap 3.0 mm, creepage >=8.0 mm, air clearance >=5.5 mm; enclosure fit check check 4 passes.
- Hi-pot: 100% 3.0 kV AC 60 s (or 4.2 kV DC) mains shorted vs SELV shorted, trip 1 mA.
