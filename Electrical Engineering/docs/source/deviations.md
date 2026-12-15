# Pinnacle rev-A Deviations

| ID | Deviation | Reason | Impact | Rev-B plan |
|---|---|---|---|---|
| DV-1 | PDM microphone pads carry CAN1 FlexCAN, optional analog MEMS footprint MK1 (DNP) on codec input | PDM pads needed for CAN1 alternate function as on EVK | No digital PDM mic; analog mic option retained | Re-evaluate with pin-mux update |
| DV-2 | High-side DO outputs limited to 0.25 A per channel (TPS272C45 ILIM) | Field connector/terminal current rating and thermal budget | External interposing relay required >0.25 A | Higher-current switch family |
| DV-3 | IP20 only; no IP40 claim | Open front service connectors (RJ45/USB/LVDS) | Cabinet provides outdoor ingress protection | Gasketed cover option |
| DV-4 | Ambient rating -30...+50 C; FULL above +45 C capped at 16.0 W sustained | Thermal estimate G_enc 0.65 W/K; enclosure air limit 75 C | Power manager caps sustained dissipation | Prototype chamber test to confirm |
| DV-5 | Cards at bottom wall behind CardFlap; SW_BOOT DNP in production | Front cover service area allocated to ETH/USB/LVDS/NFC/REC/RST | Boot DIP fitted first articles only | Service flap option |
| DV-6 | LTE antenna cables start at M.2 module MHF4 connectors | No board U.FL for LTE per interface contract | Cables routed from module to ANT1/ANT2 bulkheads | Board U.FL option |
| DV-7 | No N-PE GDT in mains zone | No PE-referenced part allowed in mains zone (ISS-010/011) | L-E surge held by reinforced barrier | External SPD at cabinet |
| DV-8 | Socket lock current limit 2.5 A (DRV8871 R_ILIM 24.9k) | Connector/lock actuator rating | Peak lock pulse <=0.3 s | Higher-current driver if needed |
