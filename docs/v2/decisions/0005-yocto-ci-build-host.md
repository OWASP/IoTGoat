# 0005: Where Yocto images are built in CI

- **Status:** Decided
- **Date:** 2026-12-13
- **Deciders:** IoTGoat project leaders
- **Discussion:** the CI build host issue

## Context

Decision 0001 has GitHub Actions build every release, and decision 0003 picks Yocto. Yocto's quick-build guide asks for at least 140 GB of free disk. A free GitHub-hosted runner offers about 25 to 29 GB free, or roughly 60 GB after clean-up actions remove preinstalled software. v1's weekly firmware build already took about 50 minutes on a much smaller OpenWrt tree.

## Options

| | A. Free runners, tuned | B. Donated self-hosted runner | C. GitHub larger runners |
| --- | --- | --- | --- |
| Cost | $0 | $0 to the project | Paid per minute |
| Disk | About 60 GB after clean-up | As much as the donor provides | Large |
| How it fits | `core-image-minimal` base, `rm_work`, upstream shared-state mirror, one machine per job | Normal Yocto build with a persistent shared-state cache | Normal Yocto build |
| Risk | May still run out of disk or time | Depends on a donor; self-hosted runners on a public repo need care with untrusted pull requests | Ongoing cost with no budget today |

## Decision

Option A, the least effort at no cost. Tagged releases build each machine (`qemux86-64`, `qemuarm64`, `raspberrypi0-2w-64`) as its own job on a free runner, after a disk clean-up step, with `rm_work`, the upstream shared-state mirror and an image based on `core-image-minimal`. Pull-request CI builds only the lab containers and runs the smoke test, so contributors get fast feedback.

**Fallback:** if a machine's build does not fit, a maintainer builds it locally and attaches the image to the release, and the project asks OWASP or a sponsor for a self-hosted runner (option B).

**First step:** a spike building `qemux86-64` this way, recording build time and peak disk use.

## References

- [Yocto Project Quick Build 6.0](https://docs.yoctoproject.org/6.0/brief-yoctoprojectqs/index.html)
- [Yocto: Conserving disk space](https://docs.yoctoproject.org/dev-manual/disk-space.html)
