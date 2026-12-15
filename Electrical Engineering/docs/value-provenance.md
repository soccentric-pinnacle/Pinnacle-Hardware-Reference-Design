# Pinnacle rev-A Derived Value Provenance

| Value | Formula / source | Result | File |
|---|---|---|---|
| +5V_SYS feedback | LM76005 VREF 1.0 V, R_5VFB1 100k / R_5VFB2 25k | 1.0 x (1+100/25) = 5.00 V | hardware/design.py |
| +5V_PORT feedback | LM76003 VREF 1.0 V, 100k / 25k | 5.00 V | hardware/design.py |
| +3V3_PER feedback | TPS62133 VREF 0.8 V, 100k / 32.4k | 3.269 V (-0.94%) | hardware/design.py |
| +3V3_M2 feedback | LM76003 VREF 1.0 V, 100k / 43.2k | 3.315 V (+0.45%) | hardware/design.py |
| +12V_ACT feedback | LM5176 VREF 0.8 V, 140k / 10k | 12.00 V | hardware/design.py |
| +24V_FIELD feedback | LM5176 VREF 0.8 V, 287k / 10k | 23.76 V (-1.0%) | hardware/design.py |
| CP measurement | R1 200k, R2 24.9k to VREF 1.8 V, R3 28.7k | a=0.0625, b=0.90; +12 V->1.65 V, -12 V->0.15 V | electrical.md §7.6 |
| CP output resistor | IEC 61851-1 source 1 kOhm | R_CP 1.000k 0.5 W 1206 | design.py |
| CT burden | 4 x 10.0R 0.1% 10 ppm in parallel per CT | 2.5 ohm, <=50 mA -> <=0.125 V rms | design.py |
| Voltage divider | 5 x 200k 0.1% 25 ppm + 1k bottom per phase | 1 MOhm / 1 kOhm = 1000:1 | design.py |
| DDR ZQ | JEDEC LPDDR4X 240 ohm 1% | R_DDRZQ 240R | design.py |
| DDR VREF | +1V8 divider 10k/10k + 100nF | VDDQ/2 reference | design.py |
| Y_SOC 24 MHz | Epson FA-128 24 MHz CL 12 pF, 22 pF load caps | 22 pF ~ 2*CL - Cstray | design.py, clocks.md |
| Y_32K 32.768 kHz | Epson FC-135 CL 12.5 pF, 12 pF load caps | PMIC RTC clock | design.py |
| USB VBUS divider | 30.0k / 30.0k 1% per IMX93CEC USB VBUS input | scaled 5 V -> 2.5 V | design.py |
| USB TXRTUNE | 200R 1% per IMX93CEC | 200R to GND | design.py |
| ISO1212 R_IN | 2.2k per TI DS for IEC 61131-2 type 1/3 | 2.2k | design.py |
| Enclosure derived values | params.csv expressions: depth_main 37.0, pipe_len 26.9, guide_gap_min 0.125, rib_gap 0.20..0.325 | asserted by assert_yaml_parity | enclosure/params.csv |
