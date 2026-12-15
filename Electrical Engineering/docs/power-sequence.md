# Pinnacle rev-A Power Sequencing and Reset
1. VIN rises on J_PWR; D_TVSIN clamps; LM74700/Q_IN1 ideal diode produces VIN_P; LM5069/Q_IN2 soft-starts VIN_PROT under 11.0 A circuit breaker.
2. LM76005 starts +5V_SYS; PCA9451A VSYS receives +5V_SYS and runs its internal sequence (BUCK1/3 VDD_SOC -> BUCK2/6 DDR -> BUCK5 +1V8 -> BUCK4 +3V3_SOC -> LDOs) per IMX93CEC power-up figure.
3. PCA9451A PGOOD (PG_3V3) enables TPS62133 +3V3_PER after +3V3_SOC. +5V_PORT, +3V3_M2, +12V_ACT, +24V_FIELD start from GPIO/expander enables after Linux boot (pull-downs default off).
4. POR_B released by PMIC; BOOT_MODE latched on rising edge. FT4232H ch D open-drain Q_BM1 can pull BOOT_MODE1 low for serial download on unprovisioned boards; Q_POR/Q_ONOFF allow service reset/power control without push-pull drive.
5. Back-power isolation: FT4232H and USB2422 are powered from J_SVC VBUS -> +3V3_SVC, so console works with board off. FT TX lines to SoC pass U_FTBUF1/2 (SN74LVC1G125 powered from +3V3_SOC, Ioff); FT ch A JTAG passes U_JLS TXS0104E level translator. J_EXP 3V3 is switched by U_SWEXP; 5 V by F_EXP5V PTC. ISO1212/isolation barriers prevent field back-power.
6. Relays and lock are disabled in hardware until PG_3V3, RCD_OK, RELAY_EN_EXP, RELAY_EN_SOC and Kx_CMD are all true (D19).
