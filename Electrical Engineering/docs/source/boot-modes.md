# Pinnacle rev-A Boot Modes (IMX93RM boot chapter)
BOOT_MODE[3:0] is latched on POR_B rising edge from straps on UART1_TXD/UART2_TXD/SAI1_TXFS/SAI1_TXD0-like pads via SW_BOOT (first articles; DNP in production). R_BM0/R_BM2/R_BM3 10k pull-downs, R_BM1 10k pull-up to +3V3_SOC; R_SWB0-3 2.2k series to SW_BOOT DIP.

| BOOT_MODE[3:0] | Mode | Selection |
|---|---|---|
| 0010 | eMMC (uSDHC1) | default straps (R_BM1 high, others low) |
| 0011 | SD (uSDHC2) | SW_BOOT position 0 on first articles |
| 0001 | Serial download (USB1) | SW_BOOT positions 1/0; FT4232H ch D can also pull BOOT_MODE1 low via Q_BM1 |
| 0000 | Boot from fuses (falls back to serial download while unprovisioned) | FT ch D Q_BM1 pulls BOOT_MODE1 low |
| 0100 | FlexSPI NOR backup | SW_BOOT position 2; field fuse boot configuration |

Unprovisioned boards: FT4232H pulls BOOT_MODE[1] low through Q_BM1 -> boot-from-fuses defaults to serial download with NXP uuu over J_SVC. Production images: eMMC primary, SD/NOR recovery. Secure-boot provisioning closes the part at end of line (docs/secure-boot-provisioning.md).
