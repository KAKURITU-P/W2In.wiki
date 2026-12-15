# What is W2IN

**English** | [日本語](What-is-W2IN)

> **Scope**: Specification explanation. Reference version: W2IN 1.0 (adopted 2026-12-15) / package 0.1 / protocol v1, commit `e1abd50` (2026-12-15).
> **Legend**: MUST / SHOULD / MAY are specification requirements. "Reference implementation" means W2IN Box behaviour. "Proposal" means an unapproved future design. "Unverified" means not confirmed.

## 1. In one sentence

**W2IN is an implementation-independent package format and restricted runtime specification for distributing and running input pads for remote desktops.**

- A `.w2in` package is a **ZIP** containing `manifest.json`, an HTML entry point, and optional CSS / JavaScript / images.
- The primary development technologies for an Input are **HTML / CSS / JavaScript**.
- The runtime exposes a **small, permissioned input API** rather than raw RDP, filesystem, network or native input APIs.
- The official SDK is **optional**. An Input can follow the protocol without it.

```
.w2in (ZIP) ──► Runtime ──► Transport ──► Host / Remote desktop
   manifest        package validation      (implementation-defined)
   content/        permission intersection
                   input ledger
```

> **Normative point**: The transport layer is not part of the W2IN specification. W2IN defines the package, the session protocol, and the runtime's permission, ledger and limit behaviour.

## 2. What it defines and what it does not

### Defined

| Layer | Content | Source |
| --- | --- | --- |
| Package | ZIP layout, manifest, optional integrity, optional signature, permission declarations | [Package format](Package-Format-EN), [Integrity and signing](Integrity-and-Signing-EN) |
| Session | JSON messages between runtime and Input, acks, events | [Protocol](Protocol-EN), [Input events](Input-Events-EN) |
| Runtime | Approval, effective permissions, held-input ledger, resource limits, package isolation | [Runtime development](Runtime-Development-EN), [Runtime security](Runtime-Security-EN) |
| Conformance | Conditions for runtimes, packages and adapters | [Conformance](Runtime-Conformance-EN) |

### Not defined

- The RDP client itself.
- Input injection into Android (only the untrusted route is in scope).
- Package stores, payment, distribution, DRM.
- A particular UI framework or renderer.
- A complete code port of VN/FX (interaction compatibility is evaluated instead).
- **A particular transport.** Legacy TCP is a reference adapter, not the standard.

## 3. W2IN versus W2IN Box

| | W2IN | W2IN Box |
| --- | --- | --- |
| What it is | A specification (package format, protocol, runtime requirements) | An **Android reference runtime implementation** |
| Depends on | Nothing implementation-specific | Android / WebView |
| Delivered as | Specification documents, JSON Schema, SDK, reference packages | An APK (`W2IN-Box.apk`) |
| Version | W2IN spec 1.0 (adopted 2026-12-15), package `specVersion` 0.1, `protocolVersion` 1 | App version **v1.0.0** (versionCode 13) |
| Relationship | The specification is normative | One implementation of it |

W2IN Box's UI, management screens, Back-key behaviour and version manager are **product-specific** and not mandatory specification behaviour. Conversely, something Box does not support is not necessarily non-conformant unless the specification requires it.

## 4. Clients, runtimes and hosts

There is no "certified client list" in W2IN. Within this repository and its public material:

| Role | Example | State |
| --- | --- | --- |
| **Runtime** (validates and runs packages) | W2IN Box | Reference implementation. Android. **v1.0.0** (not fully conformant) |
| | Independent runtime | Allowed by the specification; no third-party runtime is confirmed in this Wiki |
| **Input** (package) | `packages/sample`, `packages/minimal` | Reference / template |
| | VN / FX | Official Inputs are developed and distributed by [W2In-Pads](https://github.com/KAKURITU-P/W2In-Pads). They get no W2IN privilege |
| **Host** (RDP display side) | WingRDP Display | Target of the reference adapter |
| | SWingRDP | Reuse through public runtime interfaces is described in the docs; integration is not measured here |
| **Transport** | legacy TCP adapter | `127.0.0.1:3390`. No authentication. Not the W2IN standard |
| **SDK** | `sdk/w2in-sdk.js` | Optional. Served by the runtime as `/__w2in/sdk.js` |

> **Common misconceptions**
> - W2IN is not Android-only. Android/WebView is how the reference implementation is built.
> - W2IN does not require WingRDP or FreeRDP.
> - Legacy TCP is an interoperability adapter, not the W2IN standard transport.
> - You can conform without the official SDK.
> - A particular distributor or membership in W2IN Family is not a specification requirement. W2IN Family is an information portal operated by KAKURITU-P.

## 5. Layers

![Diagram](https://raw.githubusercontent.com/wiki/KAKURITU-P/W2In/diagrams/what-is-w2in-en-1.svg)

<details>
<summary>Mermaid source</summary>

```text
flowchart TB
    P["Package layer<br/>.w2in / manifest / integrity / signature"]
    S["Session layer<br/>JSON messages / acks / events"]
    R["Runtime layer<br/>approval / effective permissions / ledger / limits"]
    T["Transport layer<br/>outside the W2IN specification"]
    H["Host / remote desktop"]
    P --> R
    S --> R
    R --> T --> H
```

</details>

- The **package** and **session** layers are implementation-independent.
- The **runtime** layer enforces capabilities and limits.
- The **transport** layer differs per host; W2IN does not standardize it.

## 6. Core principles

The specification's core principle is:

> Common APIs, individual permissions, non-destructive rejection, transparent trust decisions, and freedom of implementation.

- Permissions are **denied by default**.
- A rejection does not terminate input, the session or RDP; it returns a structured error.
- Packages are **untrusted by default**.
- A signature is not a substitute for trust.

## 7. Constraints to know first

- W2IN 1.0 was **adopted on 2026-12-15**. WOSP is a **Draft**.
- Final input injection into a real RDP session was **confirmed by the representative on 2026-12-15** (details not recorded). Earlier Beta evidence stopped at the host input handler and remains as history.
- The **trust anchor for signatures is undefined** by the specification. The reference implementation only pins key fingerprints with TOFU.
- Legacy TCP has no authentication, acknowledgements or automatic release.
- W2IN Box v1.0.0 is a product release, but **not fully conformant** (`spec/08`).
- Conformance tests are minimal and there is no certification program.
- A flick may conflict with the Android Back gesture (no fix date, `docs/32`).
- No security audit has been performed.

## Read next

- [Your first Input](First-Input-EN) — build something
- [Specification overview](Specification-Overview-EN) — terminology and the big picture
- [Runtime development](Runtime-Development-EN) — build the execution side
- [W2IN Box](W2IN-Box-EN) — use the reference implementation
