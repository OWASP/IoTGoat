# 0006: Keep v2 small

- **Status:** Decided
- **Date:** 2026-12-13
- **Deciders:** IoTGoat project leaders
- **Discussion:** the v2 RFC issue

## Context

The v2 RFC left several questions open. Each was decided on one test: what gives learners the most value for the least effort to deliver.

## Decisions

| Question | Decision | Why |
| --- | --- | --- |
| Hardware debug ports | Serial console only in v2.0; JTAG may come later | The serial console works on every Zero 2 W with a $5 adapter; JTAG over GPIO needs more setup and testing |
| v1 challenges | Carry over the 11 about services and the web UI; retire the 2 tied to OpenWrt | They port to Yocto with little change and keep v1's proven teaching value |
| Companion app | A web version that runs in the lab, in v2.1; no native Android build | One codebase, nothing to install, runs inside the existing lab network |
| On-device AI model | One TensorFlow Lite file under 5 MB, trained on synthetic lab traffic | Fits the Zero 2 W's 512 MB, runs in QEMU, keeps the download small |
| Assistant language model | Chosen when v2.1 starts | Small models change fast; choosing now would date quickly |
| One-click Codespaces lab | Not planned for v2.0 | QEMU performance there is untested; Podman covers the need |
| Owners | Aaron Guzman owns every area until a volunteer claims one | Nothing waits on staffing; one help-wanted issue lists the six areas |

## v1 challenges

| v1 challenge | In v2 |
| --- | --- |
| Hard-coded credentials in the firmware | Keep |
| miniupnp configuration lets devices change firewall rules | Keep |
| Legacy network services listening at startup | Keep |
| Secret developer diagnostics page with shell access | Keep |
| Persistent backdoor daemon | Keep |
| Cross-site scripting in the web UI | Keep |
| Personal data stored insecurely | Keep |
| Weak encryption settings | Keep |
| No logging, monitoring or auditing | Keep |
| No framing protection or CSRF tokens | Keep |
| Outdated components with known CVEs | Keep, found through the SBOM |
| Insecure package-update defaults (CVE-2020-7982, OpenWrt's opkg) | Retire: replaced by the OTA challenges |
| Dnsmasq heap and stack overflows | Retire as its own challenge: folded into outdated components |

## Consequences

- v2.0 needs no JTAG hardware and no mobile build tooling.
- Each decision can be superseded by a later record if RFC feedback changes it.

## References

- [IoTGoat v1 challenges](https://github.com/OWASP/IoTGoat/wiki/IoTGoat-challenges)
