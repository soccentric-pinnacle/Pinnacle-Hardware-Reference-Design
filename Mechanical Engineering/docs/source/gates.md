# Pinnacle rev-A ME Gates

| Phase | Gate | Evidence | Result |
|---|---|---|---|
| 1 | Requirements REQ-001..REQ-020 from ME sections 1-13/A-F | docs/enclosure/requirements.md | PASS |
| 2 | Purchased part MPNs/drawings or logged verification items | enclosure/Pinnacle-mech-bom.csv, docs/issues.md | PASS |
| 3 | Parametric skeleton, YAML parity asserted | params.csv, pinnacle_params.py assert_yaml_parity | PASS |
| 4 | Main parts + features, every YAML opening cut | generate.py, fit-check opening probes | PASS |
| 5 | Zero interference, clearances, rib/slot, creepage/clearance checks | export.py fit-check 11/11 | PASS |
| 6 | Drawings per manufactured part + assembly instructions | enclosure/drawings/*.pdf | PASS |
| 7 | STEP/STL per part, assembly STEP, mech BOM, labels, fit-check | build/enclosure/ | PASS |
| 8 | Report complete, build-house zip + SHA-256 | docs/enclosure/release-report-rev-A.md, make release | PASS |
