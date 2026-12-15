# Pinnacle rev-A Power Budget and Thermal Handoff (EE §6.2)

Input: 9-36 V DC, >=41 W continuous, >=82 W for 0.3 s. VIN_P circuit breaker 11.0 A.
Typical internal dissipation 6.52 W; sustained STD 13.47 W; sustained FULL 18.33 W; peak 27.97 W.
These totals are identical to the YAML `heat_sources` table and ME §8.

| Load | Rail | Variant | Typ W | Sustained W | Peak W |
|---|---|---|---|---|---|
| L1 i.MX 93 all rails | PMIC +5V_SYS | ALL | 1.00 | 2.00 | 2.50 |
| L2 LPDDR4X 2 GB | PMIC +5V_SYS | ALL | 0.20 | 0.50 | 0.60 |
| L3 eMMC + octal NOR | PMIC +5V_SYS | ALL | 0.10 | 0.30 | 0.40 |
| L4 microSD | PMIC SWOUT | ALL | 0.00 | 0.30 | 0.70 |
| L5 logic RTC/TPM/expander/LED/EEPROM/TMP | PMIC +5V_SYS | ALL | 0.15 | 0.25 | 0.30 |
| L6 2x DP83867IR | +3V3_PER | ALL | 0.90 | 1.10 | 1.20 |
| L7 USB2514B + USB2422 + FT4232H | +3V3_PER | ALL | 0.30 | 0.70 | 0.80 |
| L8 codec + 2x MAX31865 + DI logic | +3V3_PER | ALL | 0.10 | 0.15 | 0.20 |
| L9 Wi-Fi 6/BT IW612 | +3V3_PER | FULL | 0.20 | 0.80 | 1.50 |
| L10 NFC PN5180 | +3V3_PER | FULL | 0.05 | 0.20 | 1.00 |
| L11 Green PHY IS32CG5317 | +3V3_PER | FULL | 0.30 | 0.60 | 0.60 |
| L12 LTE M.2 module | +3V3_M2 | FULL | 0.30 | 2.50 | 3.00 |
| L13 USB-A off-board | +5V_PORT | ALL | 0.00 | 2.50 | 2.50 |
| L14 Display harness off-board | +5V_PORT | ALL | 0.00 | 2.50 | 2.50 |
| L15 TPA2013D1 + speaker | +5V_PORT | ALL | 0.05 | 0.30 | 2.50 |
| L16 2x ISOW1044 CAN-FD | +5V_SYS | ALL | 0.40 | 0.80 | 1.00 |
| L17 2x ADM2587E RS-485 | +5V_SYS | ALL | 0.30 | 1.20 | 2.00 |
| L18 ISOW7841 + ADE9000 | +5V_SYS | ALL | 0.40 | 0.50 | 0.50 |
| L19 CP MEJ1D0515SC + LDOs + OPA2991 + ADG1419 | +5V_SYS | ALL | 0.50 | 0.80 | 1.20 |
| L20 Relay coils K1+K2 | +12V_ACT | ALL | 0.00 | 0.80 | 0.80 |
| L21 Lock motor (off-board, <=0.3 s) | +12V_ACT | ALL | 0.00 | 0.00 | 30.00 |
| L22 Field 24 V off-board loads | +24V_FIELD | ALL | 2.50 | 17.00 | 17.00 |
| L23 Field 24 V logic/protection | +24V_FIELD | ALL | 0.05 | 0.15 | 0.15 |

Rails: +5V_SYS LM76005 5 A; +5V_PORT LM76003 3.5 A; +3V3_PER TPS62133 3 A; +3V3_M2 LM76003 3.5 A (FULL); +12V_ACT LM5176 4 A; +24V_FIELD LM5176 1 A; PCA9451A VDD_SOC/VDDQ_DDR/VDD2_DDR/+3V3_SOC/+1V8/NVCC_BBSM_1P8/VDD_ANA_0P8/NVCC_SD2.
Internal dissipation total: typ 6.52 W, sustained STD 13.47 W, sustained FULL 18.33 W, peak 27.97 W.
FULL above +45 C ambient: power manager caps sustained internal dissipation at 16.0 W.
