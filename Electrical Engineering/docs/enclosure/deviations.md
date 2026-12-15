# Pinnacle rev-A Enclosure Deviations

| ID | Deviation | Reason | Impact |
|---|---|---|---|
| DV-3 | IP20 only (no IP40) | Open front connectors RJ45/USB/LVDS/NFC | Cabinet provides outdoor ingress rating |
| DV-4 | Ambient -30...+50 C; FULL above +45 C capped at 16.0 W | Thermal G_enc 0.65 W/K, air limit 75 C | Prototype chamber test confirms; cap updated with EE/ME/spec/YAML |
| DV-5 | Cards at bottom wall behind CardFlap; SW_BOOT DNP in production | Cover area used for front connectors/LEDs | Boot DIP fitted first articles |
| DV-6 | LTE antenna cables from M.2 module MHF4 connectors | No board LTE U.FL per interface contract | Cables route to ANT1/ANT2 bulkheads |
| M-DV-1 | Prototype MJF PA12 is not CTI 600 and is labelled NOT FOR MAINS | Fit-only prototypes before production tooling | Production parts PC V-0 CTI>=600 required |
