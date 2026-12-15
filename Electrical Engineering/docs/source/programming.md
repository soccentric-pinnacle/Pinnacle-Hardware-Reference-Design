# Pinnacle rev-A Programming and Calibration
- Factory service: J_SVC USB-C -> USB2422 -> TS3USB221 -> i.MX 93 USB1 serial download with NXP `uuu` (BOOT_MODE 0001 or FT4232H ch D Q_BM1 pulls BOOT_MODE1 low -> boot-from-fuses/serial download on unprovisioned parts).
- JTAG/SWD: J_JTAG 10-pin Cortex header or J_TC TC2050 pads; FT4232H ch A MPSSE via U_JLS level translator -> OpenOCD reaches A55/M33 through one debug port.
- Console: FT4232H ch B -> LPUART1 (`ttyLP0`), ch C -> LPUART2 M33 console; 115200 8N1.
- Production image: eMMC primary (uSDHC1 8-bit), SD and octal NOR backup; SWUpdate A/B.
- Metering: ADE9000 gain/phase calibration per phase with reference source; coefficients stored in eMMC calibration partition and loaded at boot.
- Secure boot: program SRK hash fuses, boot signed image, verify `ahab_status` no events, burn lifecycle to OEM closed and disable JTAG per fuse map; record board serial against fuse log.
- End-of-line: MAC/EUI-48 from 24AA025E48 EEPROMs, serial number, labels, hi-pot, conformal coat.
