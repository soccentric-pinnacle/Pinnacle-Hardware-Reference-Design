# Pinnacle rev-A Secure-Boot Provisioning
1. Build signed FIT image with NXP CST/CST-lite keys; store SRK hash in provisioning station.
2. Connect J_SVC and J_JTAG (or FT ch A); verify unprovisioned serial download works.
3. Program SRK hash fuses (OCOTP) once; verify read-back hash.
4. Boot signed image; check `ahab_status` reports no events and image authenticated.
5. Program SIT/field-return lifecycle to OEM closed; disable external JTAG per fuse map (and remove/omit J_JTAG if required).
6. Re-test unsigned image is refused and BOOT_MODE 0000 override has no effect; record board serial, fuse log and signed image hash in production database.
7. Tamper policy: TAMPER0 / RV-3028 EVI timestamp and cover switch policy per docs/tamper-policy.md.
