# Specification overview and glossary

**English** | [日本語](Specification-Overview)

> **Scope**: Specification explanation. W2IN 0.1 Beta / protocol v1. Normative sources: `docs/03-spec.md`, `docs/04-protocol.md`, `docs/05-package-format.md`, `schemas/`. Reference commit `e985a50`.
> **Legend**: MUST / SHOULD / MAY are specification requirements. "Reference implementation" means W2IN Box behaviour. "Proposal" means an unapproved future design.

## 1. Scope

W2IN 0.1 defines:

1. **Package layer** — ZIP layout, manifest, optional integrity, optional signature, permission declarations. Implementation-independent.
2. **Session layer** — JSON messages between the WebView (or another HTML execution environment) and the runtime. Implementation-independent, but dependent on runtime capabilities.
3. **Runtime layer** — permissions, approval, held-input ledger, resource limits, UI enforcement.
4. **Transport layer** — the route to the host. **Not part of the W2IN specification.**

HTML/CSS/JS are the primary development technologies. WebView is only one way to build a reference implementation. The SDK is optional, and an implementation may provide its own.

## 2. Glossary

| Term | Definition |
| --- | --- |
| **Package** | `.w2in` (ZIP) containing `manifest.json`, an HTML entry, optional `content/` assets and `META-INF/` |
| **Runtime** | The host that validates and runs packages. Example: W2IN Box |
| **Host** | The RDP display side. Examples: WingRDP Display / SWingRDP |
| **Transport** | The route that carries input from the runtime to the host. Example: legacy TCP adapter |
| **Adapter** | An implementation that connects a transport to W2IN input events |
| **Session** | One package execution and its execution-environment ↔ runtime state |
| **Approval** | The user's explicit consent to run a package and grant permissions |
| **Ledger** | State that tracks sent key/button downs so every one is released |
| **Effective permission** | Declaration ∩ user approval ∩ runtime implementation |
| **Capability** | A feature the runtime implements. Not a permission grant |
| **Handshake** | The `client.hello` / `session.ready` exchange |
| **Active session** | A session that has handshaken, is in the foreground and is not stopped |
| **Held input** | A key or button whose down was sent but whose up has not been sent |
| **Package fingerprint** | SHA-256 of the whole `.w2in` |
| **Signer key fingerprint** | SHA-256 of the public key used for the signature |
| **Unsigned install ID** | A persistent ID identifying an unsigned package installation |
| **Trust identity** | Signer key fingerprint for signed packages, install ID for unsigned ones |
| **TOFU** | Trust On First Use; pinning a key fingerprint at first approval |
| **Conformance** | Meeting the specification's requirements. Not a certification program |

## 3. Security principles (normative)

From `docs/03-spec.md` §3.3:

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

## 5. Version types

These are independent ([Updates and versions](Updates-and-Versions-EN)).

| Name | Current value | Meaning |
| --- | --- | --- |
| `specVersion` | `0.1` (`0.1.x` allowed) | Package specification |
| `protocolVersion` | `1` | Session-layer wire compatibility |
| Package `version` | Per Input | The Input's SemVer |
| SDK version | `0.1` | `window.W2IN.version` |
| W2IN Box version | e.g. `0.1.0-beta.9` | The reference runtime app version |

- Breaking changes increment `protocolVersion` and are negotiated with `protocol.min/max`.
- There is no compatibility guarantee during 0.1.

## 6. Conformance roles

From `docs/03-spec.md` §3.10.

A **runtime**:

- Strictly validates the manifest and rejects unknown permissions.
- Validates session messages and returns acks.
- Computes effective permissions and never forwards unauthorized operations.
- Maintains the held-input ledger and guarantees release.
- Declares implemented capabilities accurately in `session.ready`.
- Does not claim unimplemented features.

A **package**:

- Has a valid manifest and entry.
- Requests the minimum permissions (SHOULD).
- Sends `client.hello` first.
- Does not ignore received `error` events; surfaces them in the UI when appropriate (SHOULD).

An **adapter**:

- Is faithful to the target host protocol and does not break W2IN semantics.
- Documents capability gaps (no authentication, no acks, etc.).
- Avoids duplicate input on disconnect (prefers loss over replay).

## 7. Non-goals

- Reimplementing an RDP client.
- Injecting input into Android (only the untrusted route is in scope).
- Package stores, payment, distribution, DRM.
- Forcing a particular UI framework.
- A complete code port of VN/FX (interaction compatibility is evaluated instead).

## 8. Precedence of normative sources

When sources conflict (`docs/19-specification-maturation.md` §19.17):

1. Normative specification text
2. JSON Schema and protocol definitions
3. Test vectors
4. SDK and type definitions
5. Reference implementation
6. Implementation-specific notes

If implementation and specification disagree, do not change the implementation merely to match a mistaken document. Investigate, record evidence, fix the right artifact, and document compatibility impact. The `pointer.move` scaling incident is the precedent.

## 9. Core principle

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
