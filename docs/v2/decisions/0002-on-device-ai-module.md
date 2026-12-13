# 0002: A small on-device AI module in v2.0, an AI assistant in v2.1

- **Status:** Decided
- **Date:** 2026-12-13
- **Deciders:** IoTGoat project leaders
- **Discussion:** the v2 RFC issue

## Context

Edge devices increasingly ship machine-learning models, and testers need to find, identify and attack them. OWASP's Machine Learning Security Top 10 and Top 10 for LLM Applications describe these risks. The IoT Security Testing Guide (ISTG) and IoT Security Verification Standard (ISVS) have no AI categories yet. The lab must still run on an ordinary laptop, inside QEMU, without a GPU.

## Decision

- **v2.0:** the device runs one small TensorFlow Lite model that flags unusual network traffic, on the CPU, served by an inference API. Model updates travel the same OTA path as firmware.
- **v2.1:** an optional support assistant in the cloud API, backed by a small local language model, in its own compose profile and off by default because of its download size.

## Challenges this adds

| Priority | Challenge | OWASP AI mapping |
| --- | --- | --- |
| P2 | Find the AI: identify the model file, runtime and version from the firmware and SBOM | ML06:2023 AI Supply Chain Attacks, LLM03:2025 Supply Chain |
| P2 | Steal the model through the unauthenticated inference API | ML05:2023 Model Theft |
| P2 | Swap the model through the unsigned update path | ML10:2023 Model Poisoning |
| P2 | Craft traffic that scores just under the alert threshold | ML01:2023 Input Manipulation Attack |
| P3 | Inject instructions into the assistant through a device name or telemetry | LLM01:2025 Prompt Injection, LLM07:2025 System Prompt Leakage |

## Consequences

- The challenges can seed AI test cases for ISTG and AI requirements for ISVS.
- The model is one TensorFlow Lite file under 5 MB, trained on synthetic lab traffic (decision 0006).
- Keeping the language model optional keeps the default lab download small.

## References

- [OWASP Machine Learning Security Top 10](https://owasp.org/www-project-machine-learning-security-top-10/)
- [OWASP Top 10 for LLM Applications 2025](https://genai.owasp.org/llmrisk/llm01-prompt-injection/)
