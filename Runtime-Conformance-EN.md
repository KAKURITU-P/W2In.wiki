# Conformance and compatibility

**English** | [日本語](Runtime-Conformance)

> **Scope**: Specification explanation. Normative sources: `docs/03-spec.md` §3.10–3.11, `docs/19-specification-maturation.md` §19.9, §19.16–19.18. Reference commit `e985a50`.
> **Legend**: MUST / SHOULD / MAY are specification requirements. "Proposal" means an unapproved future design. "Unverified" means not confirmed.

## 1. What conformance means

W2IN "conformance" means meeting the specification's requirements. **It is not a certification program.** A conformance test suite does not exist yet; it is a proposal (§19.16).

Requirements by role:

### Runtime

- Strictly validate the manifest and reject unknown permissions.
- Validate session messages and return acks.
- Compute effective permissions and never forward unauthorized operations.
- Maintain the held-input ledger and guarantee release.
- Declare implemented capabilities accurately in `session.ready`.
- Never claim unimplemented features.

### Package

- Have a valid manifest and entry.
- Request minimal permissions (SHOULD).
- Send `client.hello` first.
- Surface received `error` events in the UI when appropriate (SHOULD).

### Adapter

- Be faithful to the target host protocol without breaking W2IN semantics.
- Document capability gaps (no authentication, no acks, ...).
- Avoid duplicate input on disconnect (prefer loss over replay).

## 2. Version compatibility

| Name | Current | Negotiation |
| --- | --- | --- |
| `specVersion` (package spec) | `0.1` (`0.1.x` allowed) | `specVersion` in the manifest |
| `protocolVersion` (session layer) | `1` | `protocol.min/max` and `client.hello.protocolVersion` |
| Extension | Undefined | Proposal |
| SDK | `0.1` | Served by the runtime |
| W2IN Box | `0.1.0-beta.9` | App version |
| Input | Individual | `manifest.version` (SemVer) |

- Breaking changes raise `protocolVersion` and are negotiated via `protocol.min/max`.
- There is no compatibility guarantee during 0.1.
- `specVersion`, protocol version, Input version, SDK version and Box version are managed independently.
- Optional fields are not automatically backward compatible. Check how readers handle unknown fields.

## 3. Capabilities and graceful degradation

`session.ready.capabilities` is everything the runtime implements. It is not a permission grant.

- An Input checks capabilities and disables or substitutes missing features.
- Example: without `display.info`, use a default theme.
- Example: without `input.display-touch`, hide the toggle.
- Example: do not confuse `transport.legacy-tcp-v1` with an actual RDP connection.
- A runtime must not list capabilities it does not implement.
- Permissions remain separate, decided by manifest declaration and user approval.

## 4. Implementing an independent runtime

1. Follow the source precedence (normative text > schema > test vectors > SDK > reference implementation > notes).
2. Keep Android types out of the core. `runtime-core` has no Android dependency except `org.json`.
3. Separate transport from the specification; write an adapter per host.
4. Own the consent UI; never let package HTML control it.
5. Enforce the permission intersection and never forward unauthorized operations.
6. Implement the ledger and release guarantee.
7. Separate origins and storage per package/trust identity.
8. Prevent stale page messages from entering a new session (generations).
9. Require real user action for host APIs.
10. Return `NOT_SUPPORTED` for unimplemented features; never misrepresent capabilities.
11. Record verification as "source-confirmed / measured / unverified".

## 5. Extension namespaces (proposal)

Proposed in `docs/19-specification-maturation.md` §19.9. **Not normative.**

- `w2in.*` — normative/core extensions
- `std.*` — standard optional extensions
- Vendor reverse-DNS prefix (e.g. `com.example.feature`)
- `experimental.*` — unstable experiments

An extension declaration should carry id, version, capabilities, permissions, resource limits and required/optional status. Unknown extension messages are rejected. A missing optional extension degrades; a missing required extension rejects only that Input feature, not unrelated core use. The proposal requires no central registry.

## 6. Conformance checklist

There is no test suite yet, so these are manual checks (summarizing the §19.16 proposal).

- [ ] ZIP/manifest: valid, traversal, duplicate, oversize, missing entry
- [ ] integrity/signature: valid, mismatch, incomplete signature
- [ ] protocol: hello, permission denial, revocation, malformed JSON, rate limit, extended keys, pointer values
- [ ] ledger: down/up order, release on stop, duplicate down
- [ ] lifecycle: suspend/resume (proposal), target change, stale generation
- [ ] storage: namespace separation, migration approval, deletion
- [ ] host APIs: one-shot gesture, stale document result, clipboard/share
- [ ] web environment: network denial, origin isolation, reserved paths

Each vector has input, expected output/error, state transition, side effects, and required/optional capability. Passing is not a safety certification.

## 7. Claiming conformance

Claim only what you implement.

- "Implements W2IN 0.1 protocol version 1, keyboard and pointer"
- "Supports W2IN packages but not `input.display-touch`"
- "`session.disconnect` is unsupported and returns `NOT_SUPPORTED`"

Do not claim:

- "W2IN certified" — no certification exists.
- "Official runtime" — confusing official SDK or reference implementation with the spec.
- "Guaranteed RDP connection" — transport is outside the spec.
- "Signed, therefore safe".

## 8. Known divergences and limits

- Message-size inconsistency ([Protocol](Protocol-EN#8-known-message-size-inconsistency)).
- WebView vendor differences are not fully absorbed.
- `session.ready.limits` may have extra implementation fields.
- The `capabilities` event is not declared in the SDK `.d.ts`.
- Extension mechanism, lifecycle events and chunked transfer are proposals.
- No accessibility audit or performance evaluation.

## 9. If you find a contradiction

When specification, schema, SDK and reference implementation disagree:

1. Do not silently fill the gap or "fix" it yourself.
2. Record the version/commit and the exact files and statements that disagree.
3. Investigate using the precedence order (normative text > schema > test vectors > SDK > implementation).
4. Report it (for example as a repository issue) with the compatibility impact.

This Wiki marks such spots with "the sources disagree".

## Read next

- [Runtime development](Runtime-Development-EN)
- [Runtime security](Runtime-Security-EN)
- [Updates and versions](Updates-and-Versions-EN)
- [FAQ](FAQ-EN)
