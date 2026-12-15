# Specification overview and glossary

**English** | [日本語](Specification-Overview)

> **Scope**: Specification explanation. **W2IN 1.0 (adopted 2026-12-15)**, package `specVersion` 0.1, session `protocolVersion` 1. Normative sources: `spec/` (index: `spec/README.md`), `schemas/`, SDK type definitions, `conformance/`. Reference commit `e1abd50` (2026-12-15). The W2IN Box product release is v1.0.0; WOSP is a Draft.
> **Legend**: MUST / SHOULD / MAY are specification requirements (`spec/CONVENTIONS.md`). "Reference implementation" means W2IN Box behaviour. "Proposal" means an unapproved future design. "Unverified" means not confirmed.

## 1. Scope

W2IN 1.0 (adopted 2026-12-15) defines:

1. **Package layer** — ZIP layout, manifest, optional integrity, optional signature, permission declarations. Implementation-independent (`spec/03`).
2. **Session layer** — JSON messages, acks, events and the size contract between the HTML execution environment and the runtime (`spec/02`).
3. **Runtime layer** — permissions, approval, held-input ledger, resource limits, UI enforcement (`spec/04`, `spec/05`).
4. **Web execution environment** — the minimum contract an HTML execution environment must provide (`spec/07`).
5. **Transport layer** — the route to the host. **Not part of the W2IN specification.**

HTML/CSS/JS are the primary development technologies. WebView is only one reference-implementation option. The SDK is optional, and an implementation may provide its own.

> **Language of the normative documents**: `spec/01`–`04` are Japanese; `spec/05`–`08`, `README` and `CONVENTIONS` are English. No official translation status is defined yet. The English edition of this Wiki is an explanatory translation, not normative.

## 2. Glossary

| Term | Definition |
| --- | --- |
| **Package** | `.w2in` (ZIP) containing `manifest.json`, an HTML entry, optional `content/` assets and `META-INF/` |
| **Runtime** | The host that validates and runs packages. Example: W2IN Box |
| **Host** | The RDP display side. Examples: WingRDP Display / SWingRDP |
| **Transport** | The route carrying input from runtime to host. Example: legacy TCP adapter |
| **Adapter** | An implementation connecting a transport to W2IN input events |
| **Session** | One package execution and its execution-environment ↔ runtime state |
| **Approval** | The user's explicit consent to run a package and grant permissions |
| **Ledger** | State that tracks sent key/button downs so every one is released |
| **Effective permission** | Declaration ∩ user approval ∩ runtime implementation |
| **Capability** | A feature the runtime implements. Not a permission grant. In v1 it is an opaque string detected by exact match |
| **Handshake** | The `client.hello` / `session.ready` exchange |
| **Active session** | A session that has handshaken, is in the foreground and is not stopped |
| **Held input** | A key or button whose down was sent but whose up has not been sent |
| **Package fingerprint** | SHA-256 of the whole `.w2in` |
| **Signer key fingerprint** | SHA-256 of the public key used for the signature |
| **Unsigned install ID** | A persistent ID identifying an unsigned package installation |
| **Package ID** | `manifest.id`; self-asserted logical identity |
| **Trust identity** | Signer public-key SHA-256 for signed packages, or a persistent install ID for unsigned ones |
| **Storage principal** | Package ID + trust identity; the isolation unit for storage |
| **Content identity** | SHA-256 of the whole `.w2in`. It does not identify an author |
| **TOFU** | Trust On First Use; pinning a key fingerprint at first approval |
| **Conformance** | Meeting the specification's requirements. Not a certification program |
| **Profile** | The scope of a conformance claim: Package / Runtime / Adapter / SDK (optional) |

## 3. Security principles (normative)

From `spec/01-overview.md` §3.3:

1. Packages are **untrusted by default**. A signature is not a substitute for trust.
2. Permissions are **denied by default**. Only permissions with declaration, approval and implementation are enabled (MUST).
3. Sending input requires a valid execution session (handshaken, foreground, not stopped) (MUST).
4. The only APIs exposed to a package are **permitted input and storage**. Raw RDP, files, sockets, Android input and process APIs MUST NOT be exposed.
5. RDP credentials and session secrets MUST NOT be passed to a package.
6. Networking (internet / LAN / localhost) is disabled by default. A package MUST NOT communicate externally.
7. Permissions MUST NOT be granted without user approval.
8. Every key/button sent down MUST be released on blur, disconnect, stop, permission revocation or explicit request. If release cannot be sent, record that it was not sent.
9. Implementations MUST reject unknown permissions, unknown messages and out-of-range values.
10. Package-specific exceptions MUST NOT be added to the runtime.
11. A permission error MUST NOT terminate input, the session or RDP. Return a structured error.
12. Permission explanations MUST distinguish developer claims from runtime-verified results.

## 4. Identity distinctions

These are **different things**. Do not conflate them.

| Concept | What it represents | Guaranteed by |
| --- | --- | --- |
| Package identity | `manifest.id` + version | Package author (self-asserted) |
| Publisher identity | `manifest.publisher` | Package author (self-asserted) |
| Developer info | `manifest.developer` | Package author (self-asserted) |
| Integrity | SHA-256 in `integrity.files` | Tamper detection only |
| Package fingerprint | SHA-256 of the whole `.w2in` | Tamper detection only |
| Signature | `META-INF/publisher.sig` (Ed25519) | Key identity only; trust needs a separate basis |
| Key continuity | Pinned signer fingerprint | User approval + runtime |
| User approval | Consent to run and grant | User |
| Granted permissions | Permissions actually in effect | Runtime |
| Runtime session auth | Session ID / handshake | Runtime |
| Remote desktop auth | RDP credentials | Host (outside W2IN) |

> **Important**: A signature shows that this manifest was made by the holder of this key and has not been modified. It does **not** prove **who the publisher is**, and it does not bind `publisher.id` to the key.

`spec/04` §6.12 makes it a MUST to treat Package ID, Trust identity and Content identity as separate concepts, and a MUST NOT to use Package ID alone as an authentication or isolation boundary. The concrete mechanism (Web Origin, partition, container, ...) is implementation-defined (MAY).

## 5. Version and release axes

These are **independent** (`spec/06-compatibility.md`).

| Axis | Current value | Meaning |
| --- | --- | --- |
| **W2IN specification** | **1.0 (adopted 2026-12-15)** | Revision of the normative documents. 1.0 is a stability statement, not a feature release |
| **Package `specVersion`** | **0.1** (`0.1.x` accepted) | `.w2in` manifest/package format. **Not the specification version** |
| **Session `protocolVersion`** | **1** | Wire/message compatibility |
| Extension | None | Future capability-gated extensions |
| SDK | 0.1 | Optional official SDK; 0.x until its own 1.0 |
| **W2IN Box** | **1.0.0** (versionCode 13) | Product release of the Android reference implementation |
| Input | Individual | Each package's SemVer |
| **WOSP** | **Draft** | Operating policy for the specification; not adopted |

- **W2IN 1.0 may keep package 0.1 and protocol 1** (MAY).
- `specVersion` is the package-format version; it does not mean W2IN specification 1.0.
- A product version MUST NOT be used to infer specification conformance.
- W2IN Box v1.0.0 is a product release, not the adoption of W2IN 1.0.

## 6. What W2IN 1.0 means and does not mean

**It means (a stability statement):**

- The normative documents are identified and consistent.
- Package-format and protocol semantics are frozen for the 1.x line.
- A 1.x runtime accepts packages that use only 0.1 features at the format/compatibility level.
- Compatibility and deprecation rules are published.
- A conformance test exists for the claimed profile.
- The security boundary is stated.
- WOSP has a defined status.

**It does not mean:**

- Every optional capability or host API.
- Android, WebView or any particular OS.
- Signature trust beyond TOFU / explicit approval.
- RDP session security.
- Freedom from third-party patents.
- That W2IN Box is fully conformant.
- That every 0.2 proposal is implemented.

> **Status note**: W2IN 1.0 was formally adopted on 2026-12-15 (`spec-v1.0`). The normative index is `spec/README.md`; the adoption record is `spec/09-adoption.md`.

### Specification tag history

| Tag | Commit | Meaning |
| --- | --- | --- |
| `spec-v1.0-rc1` | `de66a36` | RC1 public review |
| `spec-v1.0-rc2` | `59d2e15` | RC2 public review |
| **`spec-v1.0`** | **`e1abd50`** | **Adopted (2026-12-15)** |

Product tags (`v1.0.0-rc.1`, `v1.0.0`) are a separate namespace.

## 7. Conformance profiles and claims

From `spec/05-conformance.md`. There is no certification program, and "W2IN certified" must not be used.

| Profile | Subject | Minimum claim |
| --- | --- | --- |
| **Package** | A `.w2in` package | Package format and the protocol messages it uses |
| **Runtime** | A host that runs packages | Package validation, permission enforcement, session and limits |
| **Adapter** | A bridge from W2IN input to a host transport | W2IN semantics preserved and host limits that cannot be |
| **SDK (optional)** | The official SDK or another client library | The API surface implemented |

A claim states the specification version, protocol version, profiles and capabilities, known-unsupported capabilities, and the platform if relevant. A subset claim MUST list any unmet MUST of the profile it claims.

Example:

> "W2IN 1.0 runtime, protocol 1, keyboard and pointer, legacy TCP adapter, no `input.display-touch`."

W2IN Box is not fully conformant (`spec/08-reference-implementation-status.md`).

## 8. Compatibility policy

Summary of `spec/06-compatibility.md`:

- A 1.x runtime MUST accept packages with `specVersion` 0.1 / 0.1.x and a protocol range including 1, at the format/compatibility level.
- "0.1 package" does not mean "run it". Invalid signatures, undeclared or unapproved permissions, missing user consent and out-of-range values are still rejected.
- A 1.x specification MUST NOT remove a permission identifier; deprecate first.
- Unknown messages are rejected, but capability-gated messages may be added.
- The security boundary is kept (no raw RDP, network, filesystem or Android input APIs to packages).
- Breaking changes require a major version and a migration note.
- Deprecated features remain available in 1.x and are removed only in the next major.

## 9. Minimum web execution environment

`spec/07-web-environment.md` requires no particular OS, browser engine or WebView, and makes the following MUST (summary):

- HTML / DOM, CSS (Flexbox / Grid)
- ECMAScript 2017 (including `async` / `await`)
- `Promise`, `JSON`, `Map`, `Set`, `Symbol`, `Array.from`, template literals
- Timers
- Pointer Events and keyboard events
- Focus, text input, IME composition, HTML `<dialog>`
- UTF-8
- Relative package resources from the package origin
- The W2IN message channel

External network, cross-package storage, native APIs, arbitrary filesystem access, clipboard read, camera/microphone/location and RDP credentials MUST NOT be exposed. A manual probe is in `conformance/web-environment/`.

## 10. Normative precedence and document classes

`spec/CONVENTIONS.md` §11 precedence:

1. Normative specification text in `spec/`
2. JSON Schema and protocol definitions
3. Conformance vectors
4. SDK and type definitions
5. Reference implementation
6. Implementation notes and informative documents

Document classes: **Normative** (contains requirements), **Informative** (explains/records), **Implementation note** (one implementation), **Verification record** (evidence), **Proposal** (future design, not implemented).

If implementation and specification disagree, do not change the implementation to match a mistaken document. Investigate, record evidence and fix the right side. The `pointer.move` scaling incident is the precedent.

## 11. Non-goals

- Reimplementing an RDP client.
- Injecting input into Android (only the untrusted route is in scope).
- Package stores, payment, distribution, DRM.
- Forcing a particular UI framework.
- A complete code port of VN/FX (interaction compatibility is evaluated instead).

## 12. Core principle

> Common APIs, individual permissions, non-destructive rejection, transparent trust decisions, and freedom of implementation.

- **Common APIs** — the same API across Inputs.
- **Individual permissions** — consent per permission.
- **Non-destructive rejection** — a rejection does not destroy the session.
- **Transparent trust decisions** — claims and verified facts are separated.
- **Freedom of implementation** — no mandated OS, renderer or SDK.

## Read next

- [Package format](Package-Format-EN)
- [Session protocol](Protocol-EN)
- [Permissions and host services](Permissions-and-HostServices-EN)
- [Conformance and compatibility](Runtime-Conformance-EN)
