# Pinnacle rev-A Enclosure Release Report

## Summary
12-module (210 mm) moulded PC V-0 CTI>=600 DIN-rail housing: Base, FrontCover, MainsShield, CardFlap, PlungerREC. Envelope 210 x 106 x 37.0 mm. Injection moulded, draft 1 deg, wall 2.0 mm. Estimated mass ~0.19 kg PC per unit (5 parts).

## Gates
See docs/enclosure/gates.md: phases 1-8 PASS. Fit-check 11/11 passed against the real KiCad-exported build/3d/Pinnacle.step (hash recorded in build/enclosure/fit-check.txt); 0 NOT VERIFIED connectors.

## Fit Check Result
`build/enclosure/fit-check.txt`: assembly interference clean; PCB in guide slots with 0.125 mm minimum clearance; 4 bosses; barrier ribs 0.25 mm per side through routed board slots; cover rib clearance 0.50 mm over U_ISOM1/2 and K1/K2; air clearance 20.05 mm and surface path >8 mm; all openings verified; light pipes length 26.9 mm; tamper preload 1.0 mm; cards travel 2.0 mm; width 210.0 mm.

## Deviations and YCRs
DV-3 IP20, DV-4 thermal rating/cap, DV-5 CardFlap/boot DIP, DV-6 LTE module cables, M-DV-1 prototype MJF not for mains. No YAML change requests.

## Thermal
See docs/enclosure/thermal.md: G_enc 0.65 W/K; STD 13.47 W -> air 70.7 C at +50 C; FULL 18.33 W -> 73.2 C at +45 C; capped 16.0 W -> 74.6 C at +50 C; SoC Tj <=95.9 C. Prototype chamber test required.

## Package
`Pinnacle-rev-A-enclosure.zip` contains step/, stl/, drawings/, bom/, labels/, source/ and README-build-house.md; SHA-256 printed by `make release`. Mandatory: DFM review of every part and test-fit with a real assembled PCB before production tooling.

## Package SHA-256 (make release)
- `build/release/Pinnacle-rev-A-enclosure.zip`: `a3b91a8b383e31bb3fc229be15d01506e755e4288ec628df6f33691d9360d07c`
- Fit check: `build/enclosure/fit-check.txt` 11/11 PASS, PCB SHA-256 `fc28a66b6d7cd183f3f516755049050c51cc5bfc6168081cba474c5f24338de1` (re-exported deterministically on build).
