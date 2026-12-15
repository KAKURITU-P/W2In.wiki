# Welcome to the W2IN Wiki

**English** | [日本語](Home)

**W2IN** (pronounced **W-Twin**) is an implementation-independent package format and restricted runtime specification for **input pads** used with remote desktops. A `.w2in` package contains HTML/CSS/JavaScript and a `manifest.json`; instead of raw RDP or native APIs, the runtime exposes a small, permissioned input API.

> **What this Wiki is**
> This Wiki explains, introduces and guides implementation. The normative sources are the versioned `docs/` and `schemas/` in the [W2In repository](https://github.com/KAKURITU-P/W2In). This Wiki does not define its own specification.
> Reference specification: **W2IN 0.1 Beta / session protocol v1**. Reference commit: **`e985a50`** (2026-12-15, `main`). [Pinned snapshot](https://github.com/KAKURITU-P/W2In/tree/e985a50). Latest public release: **v0.1.0-beta.9** (tag `2b0fed6`).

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
| Specification | **Beta (provisional)**; 0.1 is expected to be revised from implementation findings |
| Package format and manifest | Implemented; integrity optional, Ed25519 signature optional |
| Session protocol v1 | Implemented (reference implementation) |
| Reference runtime | W2IN Box (Android reference implementation) |
| Reference transport | legacy TCP adapter (not the W2IN standard transport) |
| Final injection into a real RDP session | **Unverified** |
| Trust anchor for signatures | **Undefined by the specification**; the reference implementation uses TOFU key-fingerprint pinning only |
| Conformance test suite | Not established (proposal stage) |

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
