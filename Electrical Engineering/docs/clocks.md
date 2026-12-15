# Pinnacle rev-A Clocks
| Ref | Frequency | Load caps | Device | Note |
|---|---|---|---|---|
| Y_SOC | 24.000 MHz | C_SOCX1/2 22 pF | i.MX 93 | Epson FA-128 CL 12 pF; load caps ~2*CL - Cstray |
| Y_32K | 32.768 kHz | C_32K1/2 12 pF | PCA9451A RTC | Epson FC-135 CL 12.5 pF; CLK_32K_OUT to SoC RTC_XTALI |
| Y_PHY1/2 | 25.000 MHz | C_PHYxX1/2 22 pF | DP83867IR x2 | 10 pF crystal |
| Y_HUB4/HUB2 | 24.000 MHz | C_HUBxX1/2 22 pF | USB2514B / USB2422 | 12 pF crystal |
| Y_FT | 12.000 MHz | C_FTX1/2 22 pF | FT4232HQ | 10 pF crystal |
| Y_ADE | 24.576 MHz | C_ADEX1/2 22 pF | ADE9000 | mains side crystal |
| Y_NFC | 27.12 MHz | C_NFCX1/2 22 pF | PN5180 (FULL) | NDK NX2016SA |
| Y_PLC | 25.000 MHz | per IS32CG5317 reference | PLC (FULL) | verify at CM |
