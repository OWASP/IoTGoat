# 0001: Hybrid lab: GitHub builds and ships, a local Podman lab runs every target

- **Status:** Decided
- **Date:** 2026-12-13
- **Deciders:** IoTGoat project leaders
- **Discussion:** the v2 RFC issue

## Context

IoTGoat v2 adds an OTA update server, an MQTT broker and a cloud API to the device. Learners must be able to attack all of them, including intercepting, tampering with and replaying updates. The project has no hosting budget, and v1's maintainers have limited time.

## Options considered

| | A. GitHub stack only | B. Self-contained Podman lab | C. Hybrid |
| --- | --- | --- | --- |
| OTA images and manifest | Releases and Pages, public | Local OTA container | Local OTA container |
| MQTT broker and cloud API | Not possible (static hosting only) | Local containers | Local containers |
| Learners can attack the update server | No | Yes | Yes |
| Works offline or in a classroom | No | Yes | Yes, after one download |
| Hosting cost | $0 | $0 | $0 |
| Maintainer effort | Lowest | Highest: images built and shipped by hand | Low: GitHub Actions builds and publishes |
| Real-world risk | Weak devices fetch from a public URL | None | None |

## Decision

Option C. GitHub Actions builds, signs and smoke-tests every tagged release. GitHub Releases hosts the firmware images and SBOMs, and GitHub's container registry hosts the lab images (free for public packages). The OTA server, MQTT broker, cloud API and device run as containers on the learner's machine, on a Podman or Docker network with `internal: true`, so they have no route to the internet. A lab portal and a toolbox container also join an edge network published on 127.0.0.1 only, which is how the learner reaches the lab.

## Consequences

- Learners need Podman or Docker; one compose file supports both.
- The device never contacts GitHub or any public service, so deliberately weak update logic creates no real attack path.
- Each firmware file must stay under GitHub's 2 GiB release-asset limit.
- The lab works offline after the first image pull, which suits classrooms and workshops.

## References

- [GitHub: About releases](https://docs.github.com/en/repositories/releasing-projects-on-github/about-releases)
- [GitHub: About billing for GitHub Packages](https://docs.github.com/en/billing/managing-billing-for-github-packages)
- [Docker Compose networking](https://docs.docker.com/compose/how-tos/networking/)
- [Red Hat: Managing a container network](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html/building_running_and_managing_containers/managing-a-container-network)
