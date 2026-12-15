# Conformance and compatibility

**English** | [日本語](Runtime-Conformance)

> **Scope**: Specification explanation. Normative sources: `spec/05-conformance.md`, `spec/06-compatibility.md`, `spec/CONVENTIONS.md`, `spec/08-reference-implementation-status.md`. Reference commit `e1abd50`. W2IN 1.0 was **formally adopted on 2026-12-15**.
> **Legend**: MUST / SHOULD / MAY are specification requirements. "Reference implementation" means W2IN Box behaviour. "Proposal" means an unapproved future design. "Unverified" means not confirmed.

## 1. What conformance means

W2IN "conformance" means meeting the specification's requirements. **It is not a certification program.** There is no certification body, and "W2IN certified" must not be used. Passing tests is not a safety certificate.

`spec/05-conformance.md` separates specification adoption from implementation certification:

- Adopting the specification certifies no runtime.
- An implementation passing tests does not adopt the specification.
- "W2IN 1.0 is adopted" does not mean "W2IN Box is fully conformant".

## 2. Conformance profiles

| Profile | Subject | Minimum claim |
| --- | --- | --- |
| **Package** | A `.w2in` package | Package format and the protocol messages used |
| **Runtime** | A host that runs packages | Package validation, permission enforcement, session and limits |
| **Adapter** | A bridge from W2IN input to a host transport | W2IN semantics preserved and host limits that cannot be |
| **SDK (optional)** | The official SDK or another client library | The API surface implemented |

A profile claim can state a subset, for example:

> "W2IN 1.0 runtime, protocol 1, keyboard and pointer, legacy TCP adapter, no `input.display-touch`."

Claim only what you implement. If a MUST of the claimed profile is unmet, the claim is **"partial, not fully conformant"** and must list the unmet requirement.

## 3. Claim requirements

A claim states:

- the W2IN specification version,
- the protocol version,
- the profiles and capabilities implemented,
- capabilities known to be unsupported,
- the host/platform if relevant (e.g. "Android reference implementation").

A claim must not:

- imply that a signature means safe,
- imply that a runtime is official or required,
- claim an unimplemented capability,
- use a product version as the specification version.

## 4. What is checked

### Package

- `manifest.json` is at the ZIP root and parses.
- The entry exists and is an HTML file inside the package.
- Paths, sizes, entry count and reserved paths are valid.
- Integrity, if present, lists every content file and matches.
- A signature, if present, verifies and integrity is present.
- Declared permissions are known and minimal (SHOULD).
- Messages used by the package are valid protocol messages.
- The package handles denied optional permissions and `message_too_large`.

### Runtime

- Rejects unknown permissions, unsafe paths, oversized packages and invalid signatures.
- Computes effective permissions as declaration ∩ approval ∩ implementation.
- Requires an active, foreground session for input.
- Keeps a held-input ledger and releases on blur, disconnect, stop, revocation and explicit disconnect.
- Enforces message and payload limits.
- Returns structured errors and does not terminate the session on permission or size errors.
- Separates packages by trust identity (or an equivalent storage principal).
- Exposes no raw RDP, network, filesystem or Android input APIs.
- Lists implemented capabilities honestly in `session.ready`.

### Adapter

- Maps W2IN events faithfully to the host protocol.
- Documents host limitations (no authentication, no ack, one client, button set).
- Prefers losing an event over duplicate input after disconnect.
- Applies no undocumented scaling.

## 5. Conformance test suite

The repository has a minimal suite:

```text
conformance/
  README.md
  manifest/           JSON vectors for manifest.schema.json
  protocol/           JSON vectors for protocol.schema.json
  web-environment/    manual web execution environment probe
tools/
  run_conformance.py  Schema-level runner
runtime-core/src/test/.../ConformanceVectorsTest.kt
                      Runtime-level vectors (manifest + client messages)
```

Run:

```powershell
python tools\run_conformance.py
.\gradlew.bat :runtime-core:test --console=plain
```

- It is the minimal suite for W2IN 1.0 and targets core MUSTs that can be tested without a device.
- The Schema is necessary but not sufficient. It cannot express UTF-8 byte lengths, cross-field totals, integrity coverage, permissions or session state. Runtime tests cover those.
- Passing is not a safety certification.

## 6. Conditions the Schema cannot express

Recorded in `docs/26-phase3-verification.md` and `docs/28`:

- UTF-8 byte limits vs JSON Schema code-point `maxLength`.
- The combined 16-permission limit and duplicates across required/optional.
- Integrity coverage of the entry and every file.
- `protocol.min <= max` and inclusion of the current protocol.
- Effective permission state.
- The 16 KiB whole-message limit.

Schema/runtime differences are recorded intentionally:

- `pointer.button.down` and `display.touch.enabled` are Schema-required, while the v1 runtime accepts defaults.
- The runtime can send bulk events larger than 16 KiB (separate from the control-message limit).

## 7. Compatibility policy (1.x)

From `spec/06-compatibility.md`.

A 1.x runtime:

- MUST accept packages with `specVersion` 0.1 / 0.1.x and protocol 1 at the format/compatibility level.
- MUST keep the meanings of v1 messages defined at 1.0.
- MUST NOT remove a permission identifier in 1.x (deprecate first).
- MUST reject unknown messages, but MAY add capability-gated messages.
- MUST keep the security boundary (no raw RDP, network, filesystem or Android input APIs).
- MUST keep the package format it claims.

A 1.x specification:

- MUST NOT change an existing MUST into its opposite without a major version.
- SHOULD add optional capabilities rather than mandatory ones.
- MUST document deprecations and migrations.

"Accepts a 0.1 package" does not bypass signature verification, permission approval, user consent, size/path/range/integrity checks or host API availability. "It is 0.1" is neither permission to run nor a trust reason.

## 8. Version axes and deprecation

| Axis | At 1.0 | Meaning |
| --- | --- | --- |
| W2IN specification | 1.0 (adopted 2026-12-15) | Revision of the normative documents |
| Package `specVersion` | 0.1 | `.w2in` format |
| Session `protocolVersion` | 1 | Wire compatibility |
| Extension | None | Capability |
| SDK | 0.x | Optional |
| Runtime | Per product | W2IN Box is 1.0.0 |
| Input | Individual | Package SemVer |
| WOSP | Draft | Operating policy |

- A product version does not imply a specification version; a specification version does not require a product release.
- Deprecated features stay available in 1.x and are removed only in the next major.
- Deprecation notices state the replacement and earliest removal.
- A runtime SHOULD warn but must not silently change behaviour.

## 9. Implementing an independent runtime

1. Follow source precedence (`spec/CONVENTIONS.md` §11).
2. Keep Android types out of the core. `runtime-core` has no Android dependency except `org.json`.
3. Separate transport from the specification; write an adapter per host.
4. Own the consent UI; never let package HTML control it.
5. Enforce the permission intersection and never forward unauthorized operations.
6. Implement the ledger and release guarantee.
7. Separate storage and origins by storage principal (Package ID + trust identity).
8. Prevent stale page messages from entering a new session (generations).
9. Require real user action for host APIs.
10. Return `NOT_SUPPORTED` for unimplemented features; never misrepresent capabilities.
11. Record verification as source-confirmed / measured / unverified.

Also meet the minimum contract in `spec/07-web-environment.md` (HTML/DOM, CSS, ES2017, Pointer Events, IME, `<dialog>`, UTF-8, relative resources, message channel).

## 10. Capabilities and extensions

- In v1 a capability is an opaque string detected by exact match (MUST). Unknown ones are ignored (MUST).
- A capability is not a permission grant.
- Extension namespaces are a proposal (`docs/19` §19.9): `w2in.*`, `std.*`, vendor reverse DNS, `experimental.*`.
- An extension should carry id, version, capabilities, permissions, resource limits and required/optional status.
- Unknown extension messages are rejected.
- A missing optional extension degrades; a missing required extension rejects only that feature.

## 11. Manual checklist

- [ ] ZIP/manifest: valid, traversal, duplicate, oversize, missing entry
- [ ] integrity/signature: valid, mismatch, incomplete signature
- [ ] protocol: hello, permission denial, revocation, malformed JSON, rate limit, extended keys, pointer values
- [ ] ledger: down/up order, release on stop, duplicate down
- [ ] storage: namespace separation, migration approval, deletion
- [ ] host APIs: one-shot gesture, stale document result, clipboard/share
- [ ] web environment: network denial, origin isolation, reserved paths
- [ ] 16 KiB message limit and its minimum with payload limits
- [ ] 0.1 package acceptance and conditions that must still be rejected

Each item has input, expected output/error, state transition, side effects and required/optional capability.

## 12. Known divergences and limits

- WebView vendor differences are not fully absorbed.
- `session.ready.limits` may have extra implementation fields.
- Schema/runtime differences (§6).
- Extension mechanism, lifecycle events and chunked transfer are proposals.
- No accessibility audit or performance evaluation.
- The normative documents are split between Japanese and English (official translation status undefined).
- `spec/README.md` and `spec/01`–`04` still carry RC1 / Beta wording.
- The conformance tests are minimal, not exhaustive.
- W2IN Box is not fully conformant (`spec/08`).
- Third-party Input execution has been reported but not systematically verified (`docs/33`).

## 13. If you find a contradiction

1. Do not silently fill the gap or "fix" it yourself.
2. Record the version/commit and the exact files and statements that disagree.
3. Investigate using the precedence order (normative text > schema > test vectors > SDK > implementation).
4. Report it (for example as an issue) with the compatibility impact.

## Read next

- [Runtime development](Runtime-Development-EN)
- [Runtime security](Runtime-Security-EN)
- [Updates and versions](Updates-and-Versions-EN)
- [FAQ](FAQ-EN)
