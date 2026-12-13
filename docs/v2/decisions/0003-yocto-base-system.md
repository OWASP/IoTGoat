# 0003: Base system: Yocto Project 6.0 "Wrynose" LTS

- **Status:** Decided
- **Date:** 2026-12-13
- **Deciders:** IoTGoat project leaders
- **Discussion:** the v2 RFC issue

## Context

v1 is built on OpenWrt 18.06.2, from 2019. v2 needs a maintained base that builds the same image for QEMU and a real ARM board, produces an SBOM for every image (the outdated-components challenge depends on it), and stays supported for v2's whole life.

## Options considered

- **OpenWrt:** familiar from v1 and router-shaped, but ties v2 to LuCI and a router-centric layout.
- **Buildroot:** simple and fast to build, but less suited to package-level SBOMs and layered customisation.
- **Yocto Project:** the most common way to build custom embedded Linux for real products, with layers for board support and SBOM output built in.

## Decision

Yocto Project 6.0 "Wrynose", the long-term-support release from May 2026, supported until April 2030. IoTGoat's changes live in its own `meta-iotgoat` layer with an `iotgoat-image` recipe, built for three machines: `qemux86-64`, `qemuarm64` and `raspberrypi0-2w-64`.

## Consequences

- SPDX SBOMs are generated for every image by default.
- The device web UI is v2's own, not LuCI, as in the mockups.
- Builds are heavy: Yocto's quick-build guide asks for at least 140 GB of free disk, far more than a free GitHub runner has. Decision 0005 covers where CI builds run.
- Yocto is what many device makers use, so learners see a realistic build and update stack.

## References

- [Yocto Project releases](https://wiki.yoctoproject.org/wiki/Releases)
- [Yocto: Creating a Software Bill of Materials](https://docs.yoctoproject.org/dev-manual/sbom.html)
- [Yocto Project Quick Build 6.0](https://docs.yoctoproject.org/6.0/brief-yoctoprojectqs/index.html)
