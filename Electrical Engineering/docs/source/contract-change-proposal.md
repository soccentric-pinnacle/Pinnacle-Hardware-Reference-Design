# Pinnacle rev-A Org Contract Change Proposal

The following executable org-contract updates are required by the Pinnacle pin/board contracts (no silent divergence):

| ID | Contract item | Current value / conflict | Proposed Pinnacle rev-A value | Evidence |
|---|---|---|---|---|
| CCP-01 | `meta-pinnacle` kas machine | 11x11 mm FRDM SoC machine | 14x14 mm MIMX9352CVTXMAB, 0.65 mm BGA, LPDDR4X 2 GB | product.md §0, electrical.md §5.1 |
| CCP-02 | Board manifest name | legacy `pinnacle-frdm` | `pinnacle-rev-a`, variants STD/FULL, 202x100, 10 layers | interface.yaml, BOM |
| CCP-03 | HAL GPIO constants | GPIO_IO14/16/18 generic | GPIO_IO14 = LED_SYS, GPIO_IO16 = REC_BTN_N, GPIO_IO18 = CAN0_TERM_EN | electrical.md §7.1, check_pin_map |
| CCP-04 | HAL console names | legacy ttyS0/ttyS1 | LPUART1 (`ttyLP0`) A55 console, LPUART2 M33 console | electrical.md §7.1 |
| CCP-05 | I2C bus numbering | bus 0/1 | Linux `i2c-1` (PMIC/RTC/TMP/codec) and `i2c-3` (expander/LED/EEPROM) | electrical.md §7.2, check_i2c |
| CCP-06 | Boot-mode GPIO control | none | FT4232H ch D open-drain Q_BM1 pulls BOOT_MODE[1] low for serial download | electrical.md §7.3, boot-modes.md |
