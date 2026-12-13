# IoTGoat v2 spec

**Status:** RFC draft for review · December 13, 2026 · Aaron Guzman ([@scriptingxss](https://github.com/scriptingxss)) · Discussion: the v2 RFC issue

IoTGoat v2 is a deliberately vulnerable firmware for modern edge devices. It ships as a self-contained lab that learners run on their own machine, with GitHub used only to build and distribute it, so it costs nothing to host.

Each decision has a short record in [`docs/v2/decisions/`](decisions/); remaining work is tracked as GitHub issues labeled `v2`.

| Decision | Status | Record |
| --- | --- | --- |
| Hybrid lab: GitHub builds and ships, a local Podman lab runs every target | Decided | [0001](decisions/0001-hybrid-lab.md) |
| A small on-device AI module in v2.0, assistant in v2.1 | Decided | [0002](decisions/0002-on-device-ai-module.md) |
| Base system: Yocto Project 6.0 "Wrynose" LTS | Decided | [0003](decisions/0003-yocto-base-system.md) |
| Reference board: Raspberry Pi Zero 2 W | Decided | [0004](decisions/0004-reference-board.md) |
| CI: tuned free GitHub runners, local builds as fallback | Decided | [0005](decisions/0005-yocto-ci-build-host.md) |
| Keep v2 small: serial console only, 11 v1 challenges carried over, web companion app, one small AI model, one owner until areas are claimed | Decided | [0006](decisions/0006-keep-v2-small.md) |

![The problem: IoTGoat v1 today vs. what testers face now](images/v2-1-problem.png)

## Goals and non-goals

v2 teaches testers to find the weaknesses they meet on devices shipping now, in a lab anyone can run for free.

**Goals**

- **Modern device:** built with the Yocto Project 6.0 "Wrynose" LTS (supported to April 2030) for QEMU x86-64, QEMU ARM64 and one reference board, the Raspberry Pi Zero 2 W.
- **Whole ecosystem:** the device plus its update server, MQTT broker, cloud API and companion app, all deliberately vulnerable.
- **Runs offline:** one command starts the whole lab on a laptop, with no accounts, no cloud bills and no traffic to the internet.
- **Mapped:** every challenge links to the OWASP IoT Top 10 category, the ISTG test that finds it and the ISVS requirement that prevents it.
- **Maintainable:** built, signed and published by GitHub Actions on every tag, so a release takes no manual steps.

![The solution: one modern device, every layer vulnerable on purpose](images/v2-2-solution.png)

**Non-goals for v2.0**

- A hosted or shared online lab
- Physical hardware kits beyond the one reference board
- A public scoreboard or user accounts

## Architecture decision: where the OTA server and cloud run

**Decision: a hybrid.** GitHub builds and distributes the lab for free. The OTA server, MQTT broker and cloud API run as containers on the learner's machine, on a Podman network with no internet access. The device never talks to GitHub or any other public service.

The vulnerable update channel is the deciding factor. Learners must be able to intercept, tamper with and replay updates. They can't do that safely against files hosted on GitHub, and pointing thousands of deliberately weak devices at a public update URL would create a real attack path.

|  | A. GitHub stack only | B. Self-contained Podman lab | **Hybrid (chosen)** |
| --- | --- | --- | --- |
| OTA images and manifest | Releases and Pages, public | Local OTA container | Local OTA container |
| MQTT broker and cloud API | Not possible (static hosting only) | Local containers | Local containers |
| Learners can attack the update server | No | Yes | Yes |
| Works offline or in a classroom | No | Yes | Yes, after one download |
| Hosting cost | $0 | $0 | $0 |
| Maintainer effort | Lowest | Highest: build and ship images by hand | Low: Actions builds and publishes everything |
| Real-world risk | Weak devices fetch from a public URL | None: no route to the internet | None |

**What GitHub does in the hybrid:** Actions builds the firmware and lab images on every tag. Releases host the firmware images (each file under 2 GiB). GitHub's container registry hosts the lab's container images, which is free for public packages. Issues and Discussions stay the community hub.

**What changes for learners:** they need Podman or Docker installed. The lab ships one compose file that works with both.

## Platform: Yocto and the reference board

**Base system: Yocto Project 6.0 "Wrynose" LTS.** It was released in May 2026 and is supported until April 2030, which covers v2's whole life. It builds the same image for QEMU and real hardware, and it writes an SPDX SBOM for every image by default, which the outdated-components challenge needs. It replaces v1's OpenWrt 18.06.2 and LuCI, so the device web UI is v2's own, as in the mockups.

| Target | Yocto machine | Used for |
| --- | --- | --- |
| QEMU x86-64 | qemux86-64 | The default lab on any laptop |
| QEMU ARM64 | qemuarm64 | ARM binaries and the AI model, without hardware |
| Raspberry Pi Zero 2 W | raspberrypi0-2w-64 (meta-raspberrypi layer) | The hardware challenges |

**Reference board: Raspberry Pi Zero 2 W.** It is the simplest well-supported option: the official meta-raspberrypi Yocto layer supports it as raspberrypi0-2w-64, it costs about $15 ($17 to $21 at retailers, more with headers), and it has a quad-core 64-bit Arm Cortex-A53, 512 MB of RAM, Wi-Fi and Bluetooth Low Energy built in. Bluetooth LE means the P3 pairing challenge runs on real radio. Raspberry Pi lists it in production until at least January 2028.

**Hardware kit per learner, about $35:** a Zero 2 W with headers soldered (the "WH" version), a microSD card, a 5 V micro-USB power supply, and a 3.3 V USB-to-serial adapter for the serial-console challenge. The serial console uses the header's UART pins. v2.0 uses the serial console only; JTAG may come later.

**The catch is CI disk space.** Yocto's quick-build guide asks for at least 140 GB free, while a free GitHub runner has about 25 to 29 GB, or around 60 GB after removing preinstalled software. [Decision 0005](decisions/0005-yocto-ci-build-host.md) uses free runners tuned for Yocto (disk clean-up, the upstream shared-state mirror, a minimal image, one machine per job) for tagged releases, with images built on a maintainer's machine as the fallback.

## Lab architecture

Everything a challenge touches sits on one internal Podman network that has no gateway to the internet. Only the portal and toolbox also join an edge network, published on 127.0.0.1, so the learner's browser and terminal can reach the lab and nothing else can.

![Lab architecture: GitHub builds and ships it, the lab runs on the learner's machine](images/v2-4-architecture.png)

The portal is the learner's front door: it lists the challenges and proxies the device's web UI. The toolbox holds the attack tools and is reached with `podman exec`. GitHub is touched once, at setup, to pull images.

## OTA update design

The update path works like a real device's and carries four deliberate weaknesses, each a P1 challenge. The OTA server is a static web server in the lab that serves a JSON manifest and the signed images from the release.

```mermaid
flowchart LR
  A["Fetch manifest<br/>W1: plain HTTP"]:::weak --> B["Compare versions<br/>W2: no rollback check"]:::weak
  B --> C["Download image<br/>URL from the manifest"]
  C --> D["Check signature<br/>W3: unsigned passes"]:::weak
  D --> E["Write spare slot<br/>A/B partitions"] --> F["Reboot<br/>into the new slot"] --> G["Report version<br/>over MQTT"]
  K["W4: signing key ships<br/>inside the firmware"]:::weak -.-> D
  classDef weak stroke:#d93a2e,stroke-width:2px
```

Each weakness has a matching fix in the lab's solution notes, so learners also see what secure updates look like: HTTPS with certificate checks (W1), a minimum version kept in secure storage (W2), a mandatory signature check (W3) and a key that never leaves the build system (W4).

## On-device AI module

**Proposed: yes, as a small P2 module in v2.0.** Edge devices increasingly ship machine-learning models, and testers need to find them, identify them and test them. OWASP's Machine Learning Security Top 10 and Top 10 for LLM Applications describe the risks, but ISTG and ISVS have no AI categories yet, so these challenges are also a chance to draft them.

**Keep it lightweight:**

- **On the device:** one small TensorFlow Lite model that flags unusual network traffic, CPU only so it runs in QEMU, served by an inference API on port 8081. Model updates use the same OTA path as firmware.
- **In the cloud API (v2.1, optional):** a support assistant backed by a small local language model, in its own compose profile and off by default because of its download size.

| Priority | Challenge | What learners do | OWASP AI mapping |
| --- | --- | --- | --- |
| P2 | Find the AI | Identify the model file, runtime and version from the firmware and SBOM | ML06:2023 AI Supply Chain Attacks, LLM03:2025 Supply Chain |
| P2 | Steal the model | Download it from the unauthenticated inference API | ML05:2023 Model Theft |
| P2 | Swap the model | Replace it through the unsigned update path so it stops flagging traffic | ML10:2023 Model Poisoning |
| P2 | Evade detection | Craft traffic that scores just under the alert threshold | ML01:2023 Input Manipulation Attack |
| P3 | Inject the assistant | Put instructions in a device name or telemetry that the assistant reads | LLM01:2025 Prompt Injection, LLM07:2025 System Prompt Leakage |

![On-device AI page mockup](images/mockup-device-ai.png)

The model is one TensorFlow Lite file under 5 MB, trained on synthetic lab traffic, so it fits the Zero 2 W's 512 MB and runs in QEMU. The assistant's language model is chosen when v2.1 starts.

## Challenge catalog

v2.0 ships the P1 and P2 challenges; P3 follows in v2.1. The mapping columns name ISTG categories and ISVS chapters; exact test case and requirement IDs get filled in during phase 2.

| Priority | Challenge | Where it lives | IoT Top 10 (2018) | ISTG category | ISVS chapter |
| --- | --- | --- | --- | --- | --- |
| P1 | Device accepts an unsigned update image | OTA server and device | I4 Lack of Secure Update Mechanism | ISTG-FW, update mechanism | V3 Software Platform |
| P1 | Device accepts an older, vulnerable image (rollback) | OTA server and device | I4 | ISTG-FW, update mechanism | V3 Software Platform |
| P1 | Update manifest fetched over plain HTTP | OTA server and device | I4, I7 Insecure Data Transfer | ISTG-FW, update mechanism | V4 Communication |
| P1 | Root shell on the serial console | Device | I10 Lack of Physical Hardening | ISTG-INT, ISTG-PHY | V5 Hardware Platform |
| P1 | Boot loader loads an unsigned kernel | Device | I10 | ISTG-FW, installed firmware | V5 Hardware Platform |
| P1 | Known-vulnerable package found through the SBOM | Device | I5 Insecure or Outdated Components | ISTG-FW, installed firmware | V3 Software Platform |
| P2 | Hard-coded credentials in the firmware | Device | I1 Weak or Hardcoded Passwords | ISTG-FW, installed firmware | V2 User Space Application |
| P2 | Broken authorization and command injection in the web UI | Device | I3 Insecure Ecosystem Interfaces | ISTG-DES | V2 User Space Application |
| P2 | Hard-coded MQTT credentials, no TLS certificate check | Device and broker | I1, I7 | ISTG-DES | V4 Communication |
| P2 | Cloud API lets one user control another user's device | Cloud API | I3 | ISTG-DES | V1 IoT Ecosystem |
| P3 | Companion app stores secrets in plain text | Companion app | I3, I7 | (outside the device) | V1 IoT Ecosystem |
| P3 | Bluetooth LE pairing uses a fixed PIN | Device and app | I3 | ISTG-WRLS | V4 Communication |
| P3 | Telemetry leaks personal data to the cloud | Device and cloud API | I6 Insufficient Privacy Protection | ISTG-DES | V1 IoT Ecosystem |

**v1 challenges in v2.** v1's challenge list marks its OTA update and hardware challenges as never finished; those are exactly v2's P1 work. Of the rest, v2 keeps the 11 that are about services and the web UI, rebuilt on Yocto, and retires the 2 tied to OpenWrt.

| v1 challenge | In v2 |
| --- | --- |
| Hard-coded credentials in the firmware | Keep (P2) |
| miniupnp configuration lets devices change firewall rules | Keep |
| Legacy network services listening at startup | Keep |
| Secret developer diagnostics page with shell access | Keep, on the AI page |
| Persistent backdoor daemon | Keep |
| Cross-site scripting in the web UI | Keep |
| Personal data stored insecurely | Keep (I6) |
| Weak encryption settings | Keep (I7) |
| No logging, monitoring or auditing | Keep (I8) |
| No framing protection or CSRF tokens | Keep (I9) |
| Outdated components with known CVEs | Keep, found through the SBOM (P1) |
| Insecure package-update defaults (CVE-2020-7982, OpenWrt's opkg) | Retire: replaced by the OTA challenges |
| Dnsmasq heap and stack overflows | Retire as its own challenge: folded into the outdated-components challenge |

## Screens to build

Five screens carry the learner's journey, plus v2 versions of v1's login and diagnostics pages; the mockups follow the table. Red dashed outlines mark the deliberate weaknesses each screen exposes. All values shown are sample data.

| Screen | Runs in | What it does | Weaknesses it exposes |
| --- | --- | --- | --- |
| Lab portal | Portal container, browser at 127.0.0.1 | Lists challenges with their IoT Top 10, ISTG and ISVS mapping, hints, flag submission and the matching fix | None: it is the learner's safe front door |
| Device web UI: firmware update | Device, proxied by the portal | Shows installed and spare slots, the update server, update settings, manual upload and update history | W1 plain-HTTP update server, W2 older versions allowed, W3 signature check optional |
| Device web UI: on-device AI | Device, proxied by the portal | Shows the model, its inference API, detection settings and recent detections; keeps v1's developer diagnostics | Unsigned model updates, open inference API and model download, evasion near the threshold, prompt injection (v2.1) |
| Companion app: pairing (v2.1) | Web version in the lab | Finds gateways over Bluetooth LE and pairs with a PIN | Fixed PIN shared by every device |
| Companion app: device (v2.1) | Web version in the lab | Device status, firmware update, sharing and account | Device ID alone grants control (cloud API), cloud token kept in app storage |

| Lab portal | Device web UI: firmware update |
| --- | --- |
| ![Lab portal mockup](images/mockup-lab-portal.png) | ![Device firmware update mockup](images/mockup-device-firmware-update.png) |

| Companion app: pairing | Companion app: device |
| --- | --- |
| ![Companion app pairing mockup](images/mockup-app-pairing.png) | ![Companion app device mockup](images/mockup-app-device.png) |

**Build notes:** the portal is the only screen learners must have on day one, so it ships in phase 1 with the lab. The device web UI replaces v1's LuCI pages in phase 2. The two app screens wait for v2.1.

**Branding from v1 to v2:** v2 keeps what people recognise from v1: the IoTGoat wordmark with the goat-globe O, the lightbulb of connected devices, brand blue #1E53A1 and navy #12427C, the IoTGoat menu tab and the secret developer diagnostics page. It replaces LuCI's default theme with clear, accessible forms, adds Firmware and AI pages, and keeps default credentials as a challenge. 

| v1 today | v2 |
| --- | --- |
| ![v1 login](../../images/IoTGoat_login.png) | ![v2 login mockup](images/mockup-v2-login.png) |
| ![v1 secret diagnostics page](../../images/IoTGoat_cmd.png) | ![v2 AI page with diagnostics](images/mockup-device-ai.png) |

## Build and release pipeline

A version tag is the only manual step; GitHub Actions does the rest and nothing is hosted outside GitHub.

1. **Build:** build the Yocto images for qemux86-64, qemuarm64 and raspberrypi0-2w-64 with BitBake, reusing a shared-state cache, on a pinned build host (the lesson from v1's six failed weekly builds). Where that host runs is [decision 0005](decisions/0005-yocto-ci-build-host.md).
2. **Generate the SBOM:** produce an SBOM for each image and attach it to the release. Learners use it in the outdated-components challenge.
3. **Sign:** sign each image with the lab's training key, which ships with the lab on purpose. The device's weak signature check is part of the challenges, so this key protects nothing real.
4. **Build the lab containers:** the OTA server, broker, cloud API, portal and toolbox images, pushed to GitHub's container registry.
5. **Publish the release:** firmware images, SBOMs, checksums and the compose file attached to a GitHub release.
6. **Smoke test:** start the lab in CI with the compose file and check that the device boots and the portal answers.

**Learner setup:** `git clone`, then `podman compose up` (or `docker compose up`). The first start downloads the images; after that the lab runs offline.

## Project health and learning

v2 is planned so IoTGoat meets OWASP's Production-level criteria, and so a first-time learner or contributor knows exactly where to start.

| OWASP Production criterion | v2 plan |
| --- | --- |
| A major release each year, plus regular minor or patch releases | Tag v1.1 now with the CI fix and troubleshooting docs, then v2.0 and CI-built minor releases |
| Fully scoped usage docs and contribution guidelines | This spec, a one-page lab guide, a doc per challenge, and the existing CONTRIBUTING.md |
| A monitored support channel and issues worked on | OWASP Slack for questions; issues triaged weekly with `v2`, `track` and `priority` labels |
| Contributor onboarding and an event such as GSoC or the Project Summit | A challenge issue form and `good first issue` labels; propose v2 challenges as a GSoC project |
| Evidence of significant use | Release download counts, container pulls, stars and forks, reported in each release |
| OpenSSF Best Practices passing badge | Register now; aim for passing by v2.0 |
| Security reporting | A SECURITY.md: planted weaknesses are not bugs, but a lab escape, a build-tooling flaw or a leaked real key is |

**Learning tracks**

| Track | Example challenges | Skills |
| --- | --- | --- |
| Beginner | Default credentials, web UI command injection | Web testing, reading firmware files |
| Intermediate | Plain-HTTP manifest, outdated components via the SBOM, MQTT credentials | Traffic interception, SBOM analysis |
| Advanced | Unsigned updates and rollback, boot chain, on-device AI | Firmware signing, boot security, model attacks |

Every challenge doc carries a difficulty, a time estimate, three hints and a fix-it note that points to the ISVS requirement. A learner works through each one like this:

```mermaid
flowchart LR
  P["Pick a challenge<br/>in the lab portal"] --> T["Test with the toolbox<br/>following the ISTG test"]
  T --> F{"Flag found?"}
  F -- no --> H["Open the next hint<br/>(3 per challenge)"] --> T
  F -- yes --> S["Submit the flag"] --> X["Read the fix-it note<br/>and the ISVS requirement"]
  X --> P
```

A new challenge reaches learners like this:

```mermaid
flowchart LR
  I["Idea<br/>challenge issue form"] --> L["Triage<br/>labels: v2, track, priority"]
  L --> PR["Pull request<br/>challenge, flag, 3 hints, fix-it note, mapping"]
  PR --> CI["CI<br/>builds the lab and runs a smoke test"]
  CI --> R{"Maintainer<br/>review"}
  R -- changes --> PR
  R -- approved --> M["Merged"] --> V["Tagged release<br/>appears in the portal"]
```

An instructor kit, a lab guide and timings for a two-hour workshop, follows in phase 4. A one-click GitHub Codespaces option is not planned for v2.0.

## Roadmap and scope decisions

Phase 1 is the priority: a lab that builds in CI and starts with one command is what every later challenge needs.

![Roadmap: foundation first, then grow the challenges release by release](images/v2-3-roadmap.png)

**Decided to keep v2 small ([decision 0006](decisions/0006-keep-v2-small.md))**

- **CI build host:** tuned free GitHub runners for tagged releases; a maintainer's machine as the fallback.
- **Hardware:** serial console only in v2.0; JTAG may come later.
- **v1 challenges:** carry over the 11 that are about services and the web UI; retire the 2 tied to OpenWrt (see the challenge catalog).
- **Companion app:** a web version that runs in the lab, in v2.1; no native Android build.
- **AI model:** one TensorFlow Lite file under 5 MB; the assistant's language model is chosen in v2.1.
- **Owners:** Aaron Guzman owns every area until a volunteer claims one on the help-wanted issue.

## Next steps

Each step has an owner placeholder until the owners issue is settled.

**This week: get the RFC in front of people**

- [ ] Open the docs PR with this spec, decision records 0001 to 0006 and the images
- [ ] Post the v2 RFC issue and one help-wanted issue listing the six areas to claim
- [ ] Reply to Andrea on OWASP Slack with starter tasks; ask co-leaders to review the RFC
- [ ] Tag IoTGoat v1.1 (CI fix and troubleshooting docs)

**Phase 0, about two weeks: settle the decisions**

- [ ] Collect RFC feedback on decisions 0001 to 0006; supersede any that change
- [ ] Run a CI spike for [decision 0005](decisions/0005-yocto-ci-build-host.md): build core-image-minimal for qemux86-64 on a free runner with disk clean-up, rm\_work and the upstream shared-state mirror; record time and disk used
- [ ] Buy two Zero 2 W boards and serial adapters for the maintainers
- [ ] Register for the OpenSSF Best Practices badge; add SECURITY.md

**Phase 1: the foundation**

- [ ] Create the meta-iotgoat Yocto layer with an iotgoat-image recipe for the three machines
- [ ] Boot the image in QEMU on both architectures and on the Zero 2 W
- [ ] Build the lab compose file: device, OTA server, MQTT broker, cloud API, portal and toolbox, on an internal network
- [ ] CI: build images per [decision 0005](decisions/0005-yocto-ci-build-host.md), attach images and SBOMs to releases, push lab images to the container registry, run the smoke test
- [ ] Lab portal first version and the challenge issue form

**Phase 2: the first challenges**

- [ ] Plant and document the P1 challenges (OTA W1 to W4, serial console, boot, outdated components)
- [ ] Add the P2 challenges, including the on-device AI module
- [ ] Release v2.0

## Sources

- [GitHub: About releases](https://docs.github.com/en/repositories/releasing-projects-on-github/about-releases): each release file must be under 2 GiB; no limit on total size or bandwidth
- [GitHub: About billing for GitHub Packages](https://docs.github.com/en/billing/managing-billing-for-github-packages): free for public packages
- [Docker Compose networking](https://docs.docker.com/compose/how-tos/networking/): `internal: true` networks have no route out
- [Red Hat: Managing a container network](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html/building_running_and_managing_containers/managing-a-container-network): Podman internal networks
- [GitHub changelog: Ubuntu 26 and the ubuntu-latest migration](https://github.blog/changelog/2026-09-17-ubuntu-26-generally-available-and-latest-migration): why v1's CI broke
- [OWASP/IoTGoat](https://github.com/OWASP/IoTGoat): v1 source, releases and Actions history
- [OWASP Machine Learning Security Top 10](https://owasp.org/www-project-machine-learning-security-top-10/): ML01 to ML10 (2023)
- [OWASP Top 10 for LLM Applications 2025](https://genai.owasp.org/llmrisk/llm01-prompt-injection/): LLM01 to LLM10
- [Yocto Project releases](https://wiki.yoctoproject.org/wiki/Releases): 6.0 Wrynose LTS, supported until April 2030
- [Yocto: Creating a Software Bill of Materials](https://docs.yoctoproject.org/dev-manual/sbom.html): SPDX generated by default
- [Yocto Project Quick Build 6.0](https://docs.yoctoproject.org/6.0/brief-yoctoprojectqs/index.html): at least 140 GB of free disk
- [meta-raspberrypi supported machines](https://meta-raspberrypi.readthedocs.io/en/latest/layer-contents.html): includes raspberrypi0-2w-64
- [Raspberry Pi Zero 2 W](https://www.raspberrypi.com/products/raspberry-pi-zero-2-w/): $15, quad-core Cortex-A53, Wi-Fi and Bluetooth LE
