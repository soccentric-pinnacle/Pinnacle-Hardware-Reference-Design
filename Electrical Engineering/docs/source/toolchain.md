# Pinnacle rev-A Toolchain (pinned Docker)

| Tool | Pinned version | Mechanism |
|---|---|---|
| KiCad CLI / pcbnew / libraries / 3D models | 10.0.8 | `kicad/kicad:10.0.8-full@sha256:4ae56a2c3202334383ab70ad698c649d7a9e2b7ba207088b2a38eca40a2b4e84` |
| FreeCAD | 26.3 | official AppImage, SHA-256 `e2028091b1e4168ce75f62f49e9a6694932f7865911a712efed1368ee96c39b2`, unpacked no FUSE |
| Freerouting | v2.1.0 | `freerouting-2.1.0.jar` + default-jre-headless |
| Python | Debian trixie | python3-numpy, python3-yaml, python3-pil |
| GNU Make | host + container | public Makefile wrappers, in-container docker/Makefile guarded by PINNACLE_IN_CONTAINER |

`make setup` prints kicad-cli 10.0.8, pcbnew 10.0.8, FreeCAD 26.3.0 and Python libs. Builds run only inside the container with `--user $(id -u):$(id -g)`.
