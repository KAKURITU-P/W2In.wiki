# Welcome to the W2IN Wiki

**English** | [日本語](Home)

**W2IN** (pronounced **W-Twin**) is an implementation-independent package format and restricted runtime specification for **input pads** used with remote desktops. A `.w2in` package contains HTML/CSS/JavaScript and a `manifest.json`; instead of raw RDP or native APIs, the runtime exposes a small, permissioned input API.

> **What this Wiki is**
> This Wiki explains, introduces and guides implementation. The normative sources are the versioned `spec/`, `schemas/` and `conformance/` material plus the SDK type definitions in the [W2In repository](https://github.com/KAKURITU-P/W2In). This Wiki does not define its own specification. The normative index is `spec/README.md`.
> Reference specification: **W2IN 1.0 (adopted 2026-12-15) / package specVersion 0.1 / protocol v1**. Reference commit: **`e1abd50`** (2026-12-15, `spec-v1.0`). [Pinned snapshot](https://github.com/KAKURITU-P/W2In/tree/e1abd50).
> The latest W2IN Box product Release is **v1.0.0** (2026-12-15, versionCode 13). WOSP remains a **Draft**. The normative documents are currently Japanese for `spec/01`–`04` and English for `spec/05`–`09` (`spec/09` is the adoption record); this English Wiki is an explanatory translation, not normative. The adoption record is `spec/09-adoption.md`.

## Start here

| Goal | English | 日本語 |
| --- | --- | --- |
| What W2IN is, and how it differs from W2IN Box | [What is W2IN](What-is-W2IN-EN) | [W2INとは](What-is-W2IN) |
| Build your first Input | [Your first Input](First-Input-EN) | [最初の Input](First-Input) |
| Develop without Android SDK or Gradle | [Develop without Android tooling](No-Android-Toolchain-EN) | [ツールチェーンなしの開発](No-Android-Toolchain) |
| The specification at a glance and the glossary | [Specification overview](Specification-Overview-EN) | [仕様の概要](Specification-Overview) |
| Package format | [.w2in package format](Package-Format-EN) | [.w2in パッケージ形式](Package-Format) |
| Protocol | [Session protocol](Protocol-EN) | [セッション・プロトコル](Protocol) |
| SDK API | [SDK reference](SDK-Reference-EN) | [SDK リファレンス](SDK-Reference) |
| Build a runtime | [Runtime development](Runtime-Development-EN) | [Runtime 開発](Runtime-Development) |
| Use W2IN Box | [W2IN Box](W2IN-Box-EN) | [W2IN Box](W2IN-Box) |

## Documentation map

- **Getting Started** — [What is W2IN](What-is-W2IN-EN) / [Your first Input](First-Input-EN) / [Develop without Android tooling](No-Android-Toolchain-EN)
- **Specification** — [Overview](Specification-Overview-EN) / [Package format](Package-Format-EN) / [Integrity and signing](Integrity-and-Signing-EN) / [Protocol](Protocol-EN) / [Input events](Input-Events-EN) / [Permissions and host services](Permissions-and-HostServices-EN) / [Lifecycle and storage](Lifecycle-and-Storage-EN) / [Updates and versions](Updates-and-Versions-EN)
- **Input Development** — [Input development](Input-Development-EN) / [SDK reference](SDK-Reference-EN) / [Examples](Input-Examples-EN) / [Build, sign, debug](Build-Sign-Debug-EN)
- **Runtime Development** — [Runtime development](Runtime-Development-EN) / [Runtime security](Runtime-Security-EN) / [Conformance and compatibility](Runtime-Conformance-EN)
- **W2IN Box** — [Android reference implementation](W2IN-Box-EN)
- **Additional Resources** — [FAQ](FAQ-EN) / [Troubleshooting](Troubleshooting-EN) / [Resources and licenses](Resources-and-Licenses-EN)

## Current status (summary)

| Item | State |
| --- | --- |
| Specification | **W2IN 1.0 (adopted 2026-12-15)** |
| Package format and manifest | package `specVersion` 0.1; integrity optional, Ed25519 signature optional |
| Session protocol | `protocolVersion` 1 (semantics frozen at 1.0) |
| Reference runtime | W2IN Box **v1.0.0** (Android reference implementation); **not fully conformant** |
| Reference transport | legacy TCP adapter (not the W2IN standard transport) |
| Final input injection into a real RDP session | **Representative confirmed it on 2026-12-15** (input types, device and host not recorded) |
| Trust anchor for signatures | No central CA assumed; the reference implementation uses TOFU key-fingerprint pinning only |
| Conformance test suite | Minimal suite exists (`conformance/`); not exhaustive |
| WOSP | **Draft** (not adopted) |
| Known issues | e.g. Godan flick vs Android Back gesture; no fix date |

### Version axes

| Axis | Current value | Meaning |
| --- | --- | --- |
| W2IN specification | **1.0 (adopted 2026-12-15)** | Revision of the normative documents |
| Package `specVersion` | **0.1** | `.w2in` manifest / format |
| Session `protocolVersion` | **1** | Wire compatibility |
| SDK | 0.1 | Optional official SDK |
| W2IN Box | 1.0.0 | Product release of the Android reference implementation |
| WOSP | Draft | Operating policy for the specification |

W2IN Box v1.0.0 is a product release; it is not the adoption of W2IN 1.0. Nor does adopting W2IN 1.0 mean W2IN Box is fully conformant.

## Keep these distinctions exact

W2IN is **implementation-independent**. None of the following is a specification requirement:

- Android, WebView, WingRDP, FreeRDP, legacy TCP, the official SDK, a particular distributor, or membership in W2IN Family.
- These are parts of reference implementations, hosts and the ecosystem, and are distinct from W2IN itself.

Throughout this Wiki, statements are labelled as:

- **Specification requirement** (MUST / SHOULD / MAY)
- **Reference implementation behaviour** (W2IN Box)
- **Proposal** (an unapproved future design)
- **Unverified** (not confirmed on a device or implementation)

## Licensing

- Implementation: Apache License 2.0 ([LICENSE](https://github.com/KAKURITU-P/W2In/blob/main/LICENSE))
- Specification policy: WOSP (W2IN Open Specification Policy, [WOSP.md](https://github.com/KAKURITU-P/W2In/blob/main/WOSP.md))

See [Resources and licenses](Resources-and-Licenses-EN) for details.

---

Developed by **KAKURITU-P** · Official portal: [W2IN Family](https://kakuritu-p.github.io/W2IN-Family/) · Repository: [KAKURITU-P/W2In](https://github.com/KAKURITU-P/W2In)
