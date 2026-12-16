# Pinnacle rev-A

Product: Pinnacle  
Revision: A

## Board

- Size: 202.0 x 100.0 mm, 10 layers, 1.6 mm
- Corner radius: 1.5 mm
- Max component height: 23.0 mm top, 2.5 mm bottom
- Mounting holes: 4
- Edge connectors: 0
- LEDs: 5

## Design

- Parts: 539 (ALL, DNP, DNP_PROD, FULL variants)
- Nets: 595

## Schematic sheets

| # | Sheet | Content |
|---|---|---|
| 8.1 | Power_In | 9-36 V DC input protection, hot-swap and housekeeping rails (76 parts) |
| 8.2 | PMIC | PCA9451A PMIC, 32.768 kHz crystal and rail bulk decoupling (16 parts) |
| 8.3 | SoC_Power_Boot_Debug | i.MX 93 supplies, straps, POR, JTAG/SWD and test points (29 parts) |
| 8.4 | LPDDR4X | 2 GB LPDDR4X x16 and reference generation (8 parts) |
| 8.5 | Storage | 32 GB eMMC, octal NOR and microSD (12 parts) |
| 8.6 | Ethernet | 2x DP83867IR gigabit PHY and vertical magjacks (22 parts) |
| 8.7 | USB_Service | Service USB-C, USB2422, FT4232H, USB2514B and JTAG (54 parts) |
| 8.8 | Display_Camera_Audio | LVDS/DSI/CSI, NFC antenna, audio codec and speaker amp (28 parts) |
| 8.9 | EV_Control | CP/PP generator and measurement, PLC, lock and PT1000 inputs (53 parts) |
| 8.10 | Field_IO | Isolated 24 V DI/FB inputs, high-side DO outputs and 24 V field (31 parts) |
| 8.11 | Mains_Meter | Three-phase ADE9000 meter front end, reinforced isolation (71 parts) |
| 8.12 | Relays | Contactor relays, drivers and hardware interlock gates (16 parts) |
| 8.13 | Comms_Wireless | Isolated CAN/RS-485, LTE M.2, Wi-Fi 6, TPM, RTC and LEDs (123 parts) |
