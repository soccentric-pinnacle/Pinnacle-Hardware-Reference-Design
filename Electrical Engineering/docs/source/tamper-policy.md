# Pinnacle rev-A Tamper Policy
- SW_TAMP Omron D2F-01 is pressed by a compliant FrontCover finger with 1.0 mm preload; opening the cover releases it.
- Powered: SW_TAMP drives TAMPER0 on the i.MX 93 BBSM/secure-enclave tamper input and logs a secure event; firmware wipes keys/raises alert per policy.
- Unpowered: BAT54C dual diode routes cover-open event to RV-3028 EVI; supercap CPH3225A keeps RTC alive; EVI timestamp is read at next boot.
- TAMPER1 tied to GND; R_TAMP 100k pull-up to NVCC_BBSM_1P8; R_EVI 100k to RTC_VBACKUP.
- Production: tamper event test T15 in docs/test-spec.md; seal labels and mains shield seal wire provide evidence of entry.
