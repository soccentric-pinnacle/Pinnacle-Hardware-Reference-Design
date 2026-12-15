# Pinnacle rev-A Thermal Design (ME §8)

Heat-source table is identical to EE §6.2 and YAML `heat_sources` (per BOM refdes):
U_SOC 1.00/2.00/2.00/2.50 W; U_PMIC 0.26/0.59/0.59/0.79; U_DDR 0.20/0.50/0.50/0.60; U_EMMC 0.10/0.30/0.30/0.40; J_SD 0.00/0.30/0.30/0.70; MISC 0.15/0.25/0.25/0.30; U_PHY1 0.45/0.55/0.55/0.60; U_PHY2 0.45/0.55/0.55/0.60; U_USB 0.30/0.70/0.70/0.80; U_CODEC 0.10/0.15/0.15/0.20; U_WIFI 0.20/0.00/0.80/1.50; U_NFC 0.05/0.00/0.20/1.00; U_PLC 0.30/0.00/0.60/0.60; J_M2 0.30/0.00/2.50/3.00; U_AMP 0.01/0.06/0.06/0.50; U_CAN 0.40/0.80/0.80/1.00; U_485 0.21/0.84/0.84/1.40; U_ISOM1 0.40/0.50/0.50/0.50; U_PM15 0.50/0.80/0.80/1.20; K1 0.00/0.40/0.40/0.40; K2 0.00/0.40/0.40/0.40; U_DO 0.05/0.15/0.15/0.15; U_3V3P 0.21/0.22/0.39/0.59; U_5V 0.60/1.05/1.24/1.76; U_5VP 0.01/0.59/0.59/0.83; U_3V3M 0.04/0.00/0.34/0.41; U_12V 0.00/0.07/0.07/2.68; U_24V 0.22/1.49/1.49/1.49; U_IN 0.01/0.21/0.27/1.07; TOTAL 6.52 typ / 13.47 sustained STD / 18.33 sustained FULL / 27.97 peak W.

| Case | Sustained W | dT air = W / 0.65 W/K | Ambient | Internal air (limit 75 C) | SoC Tj = air + W_SoC*11.4 C/W (limit 105 C) |
|---|---|---|---|---|---|
| STD | 13.47 | 20.7 K | +50 C | 70.7 C | 93.4 C |
| FULL | 18.33 | 28.2 K | +45 C | 73.2 C | 95.9 C |
| FULL capped above +45 C | 16.0 | 24.6 K | +50 C | 74.6 C | 91.7 C (A55 1.4 GHz) |

Outer area 0.068 m2 x 6.2 W/m2K = 0.42 W/K + vents 0.23 W/K (SELV only: inlet cover slots y2-10 x100-150 + bottom wall x152-159; outlet top wall x135-200) = G_enc 0.65 W/K (prototype test required). M.2 thermal boss 20x30 with 1.5 mm pad to cover; LTE case ~80.9 C worst; PMIC ~98.2 C <=125 C; relays <=85 C. Prototype test: +25 C room FULL sustained loads, thermocouples internal air/SoC/PMIC/LTE/relays/ADE9000, extrapolate to +45/+50 C with 3 K margin or lower cap.
