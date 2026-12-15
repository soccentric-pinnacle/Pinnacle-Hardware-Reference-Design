# Pinnacle rev-A Device-Tree Pinmux Summary (i.MX 93)
| Function | Instance | Pads | Net | Bank |
|---|---|---|---|---|
| A55 console | LPUART1 | UART1_RXD/UART1_TXD | LPUART1_RXD/LPUART1_TXD | NVCC_AON 3.3 V |
| M33 console | LPUART2 | UART2_RXD/UART2_TXD | LPUART2_RXD/LPUART2_TXD | NVCC_AON 3.3 V |
| eMMC | uSDHC1 8-bit | SD1_CLK/CMD/D0-7/STROBE | EMMC_* | NVCC_WAKEUP 1.8 V |
| microSD | uSDHC2 | SD2_* | SD2_* | NVCC_SD2 3.3/1.8 V |
| Wi-Fi SDIO | uSDHC3 | SD3_* | SD3_* | NVCC_WAKEUP 1.8 V |
| BT HCI | LPUART5 | GPIO_IO ALT | BT_UART_TX/RX | NVCC_GPIO 3.3 V |
| Octal NOR | FlexSPI1 | XSPI1_* | XSPI_* | XSPI_1V8 1.8 V |
| ETH1 TSN | ENET_QOS RGMII | ENET1_* | ENET1_* | NVCC_WAKEUP 1.8 V |
| ETH2 | ENET RGMII | ENET2_* | ENET2_* | NVCC_WAKEUP 1.8 V |
| MDIO | ENET_QOS | ENET1_MDC/MDIO | ENET1_MDC/MDIO | NVCC_WAKEUP 1.8 V |
| CAN-FD1/2 | FlexCAN1/2 | PDM/GPIO ALT | CAN1_*, CAN2_* | NVCC_AON/GPIO 3.3 V |
| RS-485 1/2 | LPUART3/4 | GPIO ALT | RS485_* | NVCC_GPIO 3.3 V |
| Meter SPI | LPSPI3 | GPIO ALT | METER_* | NVCC_GPIO 3.3 V |
| PLC/NFC/PT/TPM | LPSPI4/5/6/7 | GPIO ALT | PLC_*, NFC_*, PT_*, TPM_* | NVCC_GPIO 3.3 V |
| CP PWM | TPM channel | GPIO_IO ALT | CP_PWM | NVCC_GPIO 3.3 V |
| ADC | ADC1 CH0-3 | ADC_IN0-3 | ADC_CP/PP/VIN/24V | VDD_ANA_1P8 |
| USB1/2 | USB OTG | USB1/2 D+/D- | USB1_*, USB2_* | dedicated |
| Debug | DAP | DAP_TCLK/TMS/TDI/TDO | JTAG_* | NVCC_DAP 3.3 V |
| LVDS/CSI/DSI | dedicated | LVDS/CSI/DSI_* | LVDS_*/CSI_*/DSI_* | dedicated |
Verify exact pad ALT macros against pinned `imx93-pinfunc.h` before production; all contract nets land on the named pads (check_pin_map).
