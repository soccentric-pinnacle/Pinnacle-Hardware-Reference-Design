# Pinnacle rev-A I/O Voltage Domain Map
| Supply pin | Voltage | Pads / nets |
|---|---|---|
| NVCC_GPIO | 3.3 V | GPIO_IO00-29: CAN2, LPUART3/4/5, LPSPI3/4/5/6/7, TPM, LEDs, recovery, relays, lock, RCD, field I/O control |
| NVCC_AON | 3.3 V | I2C1, UART1/2, PDM (CAN1), SAI1, PMIC control |
| NVCC_WAKEUP | 1.8 V | ENET1/2 RGMII, SD1 eMMC, SD3 Wi-Fi |
| NVCC_SD2 | 3.3/1.8 V | SD2 microSD (SD_VSEL from SoC -> PMIC LDO5) |
| NVCC_BBSM_1P8 | 1.8 V | ONOFF, POR_B, TAMPER0/1, RTC |
| XSPI_1V8 | 1.8 V | FlexSPI1 octal NOR |
| NVCC_DAP | 3.3 V | DAP JTAG/SWD (U_JLS level translates FT 3.3 V service domain) |
| VDD_ANA_1P8 | 1.8 V | ADC reference/supply, CP/PP buffers |
| VDD_ANA_0P8 | 0.8 V | SoC analog |
Cross-domain signals: FT4232H service domain -> U_FTBUF1/2 (LPUART1/2 RX) and U_JLS (JTAG); ISO1212/ISOW/ADM2587 isolate field; CP uses isolated +/-15 V module; no external 5 V signal drives unpowered SoC I/O (U_FTBUF Ioff, U_SW5A/D reverse blocking).
