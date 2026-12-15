# Pinnacle rev-A Production Test Specification (non-destructive)
| # | Test | Limit |
|---|---|---|
| T1 | Supply 9/12/24/36 V, reverse 36 V, 38 V ramp OV cut-off/recovery | Operates; reverse no current; OV 37.5 +/-0.8 V |
| T2 | Rails no-load and T-load; converter efficiency at EE 6.2 points | +/-3%; eta within 3 points |
| T3 | uuu flash eMMC with BOOT_MODE 0000 via FT ch D; boot eMMC/SD/NOR | Console OK |
| T4 | LPDDR4X stress 10 min 25 C; chamber -30/+50 C (FULL +45 C capped) | No errors; Tj <= 100 C |
| T5 | CP states A-F with IEC 61851 test box; PWM 5-96% +/-0.5%; +/-12 V +/-0.6 V; PP 13/20/32/63 A | Pass |
| T6 | ISO 15118 SLAC/V2G with EV simulator (FULL) | Session established |
| T7 | Meter 230/400 V, 0.25-50 mA CT, PF1 and 0.5 ind | Within class 1 indicative (else class 2) |
| T8 | K1/K2 switch 230 V coil load; feedback detect; welding detection | Pass |
| T9 | Hi-pot all mains shorted vs all SELV shorted, 3.0 kV AC 60 s (4.2 kV DC) | No breakdown <1 mA |
| T10 | Interlock every row of EE 7.7; lock ILIM 2.5 A; PT1000 0/100 C +/-1 C; RCD test/fault; DI thresholds; DO 0.25 A ILIM | Pass |
| T11 | ETH1/ETH2 iperf >=900 Mb/s; gPTP <=1 us; USB; FT channels A-D; console quiet before strap latch | Pass |
| T12 | CAN-FD x2, RS-485 x2 loopbacks | Pass |
| T13 | LVDS panel + USB touch on 1 m harness; DSI; CSI (FULL); audio 2 W into 8 ohm | Pass |
| T14 | FULL Wi-Fi/BT, LTE attach, NFC ISO 14443A at 30 mm | Pass |
| T15 | Tamper cover off unpowered -> EVI timestamp next boot; running -> TAMPER0 event | Pass |
| T16 | Secure boot: unsigned image refused; BOOT_MODE 0000 override no effect after close | Pass |
| T17 | Thermal: internal air/SoC/PMIC/LTE case at +25 C sustained, extrapolated to rating | Within ME 8 limits with 3 K margin |
