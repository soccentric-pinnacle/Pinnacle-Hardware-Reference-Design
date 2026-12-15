# Pinnacle rev-A Bring-Up Procedure
1. Visual inspection, no power: check no solder bridges on 0.65 mm BGA, 10-layer board, mains barrier slots, terminal polarity.
2. Resistance checks: VIN to GND >10 kOhm; each rail to GND >100 Ohm; no short mains L1/L2/L3/N to SELV; PTC/fuses intact.
3. Apply 24 V / 0.5 A current-limited supply to J_PWR (pin1/2 VIN, pin3 0V, pin4 PE); verify +5V_SYS 5.0 V +/-3%, +3V3_SOC 3.3 V, +1V8, VDD_SOC 0.90 V OD, VDDQ_DDR 0.6 V, VDD2_DDR 1.1 V.
4. Check POR_B release, LPUART1 console 115200 8N1 via J_SVC FT4232H ch B; verify uuu serial download with BOOT_MODE 0001/0000 (FT ch D).
5. Enable +3V3_PER, +5V_PORT, +12V_ACT, +24V_FIELD via expander; measure rails and record.
6. Program eMMC image over J_SVC; boot Linux; verify ETH1/ETH2 link, USB-A, service USB, TPM, RTC, I2C buses (i2c-1/i2c-3), LEDs.
7. EV tests: CP states A-F +/-12 V, PP codes, RCD fault interlock, relay K1/K2, lock motor, PT1000 0/100 C, DI/DO thresholds, CAN/RS-485 loopback, RS-485 external MID meter.
8. FULL: Wi-Fi/BT, LTE attach/eSIM/nano-SIM, NFC read 30 mm, Green PHY SLAC.
9. Thermal soak at +25 C sustained loads; verify internal air and SoC/PMIC/LTE case limits after extrapolation.
