# Permissions and host services

**English** | [日本語](Permissions-and-HostServices)

> **Scope**: Specification explanation. Normative sources: `spec/01-overview.md` §3.5, `spec/04-identity-permissions.md`, `spec/02-protocol.md` §4.4.6. Reference commit `e1abd50`.
> **Legend**: MUST / SHOULD / MAY are specification requirements. "Reference implementation" means W2IN Box behaviour.

## 1. The permission model

```
Effective permission = manifest declaration ∩ user approval ∩ runtime implementation
Input delivery       = effective permission ∧ valid execution session (handshaken, foreground, not stopped)
```

- Permissions are **denied by default**.
- Only permissions satisfying all three conditions are effective (MUST).
- Declaring a permission does not grant it.
- Approval does not help if the runtime does not implement it.
- Sending input additionally requires a **foreground execution session**.
- `capabilities` in `session.ready` are what the runtime implements, not permission grants.

### Identity and storage requirements (W2IN 1.0 normative)

From `spec/04-identity-permissions.md` §6.12:

- A runtime MUST treat Package ID, Trust identity and Content identity as separate concepts.
- A Package ID MUST NOT be used alone as an authentication or isolation boundary.
- Different Trust identities MUST NOT share package-private storage or origin-scoped storage, even with the same Package ID.
- A normal update of the same Trust identity MUST keep the storage principal.
- Migration to another Trust identity MUST require explicit user approval, MUST copy only into an empty target, and MUST keep the source.
- The concrete mechanism (Web Origin, storage partition, container, ...) is implementation-defined (MAY).

See [Lifecycle and storage](Lifecycle-and-Storage-EN) and [Updates and versions](Updates-and-Versions-EN).

![Diagram](https://raw.githubusercontent.com/wiki/KAKURITU-P/W2In/diagrams/permissions-and-hostservices-en-1.svg)

<details>
<summary>Mermaid source</summary>

```text
flowchart LR
    M["Manifest declaration"] --> I{"Intersection"}
    U["User approval"] --> I
    R["Runtime implementation"] --> I
    I --> E["Effective permission"]
    E --> G{"Foreground, handshaken, not stopped?"}
    G -->|yes| S["Input delivery"]
    G -->|no| N["NOT_ACTIVE"]
```

</details>

## 2. Core permissions

| Permission | Allows | Main messages |
| --- | --- | --- |
| `input.keyboard` | Key down/up/tap | `key.*` |
| `input.pointer` | Pointer movement, left/right buttons, clicks | `pointer.*` |
| `input.scroll` | Wheel / scroll | `wheel` |
| `input.text` | Printable Unicode (BMP) text | `text` |
| `storage.private` | Package-private key/value storage | `storage.*` |
| `display.info` | Host display settings (language, theme, sensitivity, ...) | `display.config`, `session.ready.display` |
| `storage.document` | Read/save explicitly user-selected documents | `document.*`, `document.result` |
| `feedback.haptic` | Short haptic feedback | `haptic.pulse` |
| `clipboard.write` | Clipboard writes accompanying user action | `clipboard.write` |
| `system.share` | Standard OS share UI | `share.text` |

## 3. Host extension permissions

Host-adapter-specific operations follow the same rules.

| Permission | Allows | Main messages |
| --- | --- | --- |
| `input.display-touch` | Toggle display-side touch input | `display.touch` |
| `session.disconnect` | Release input and disconnect the transport | `session.disconnect` |

`text.unicode` and `transport.legacy-tcp-v1` are **capabilities**, not package permissions. `input.releaseAll` and `client.bye` need no permission because they only move to a safer state.

## 4. Declaration and approval

- A manifest may distinguish `required` and `optional` (MAY).
- Each permission may carry a developer `reason` (MAY). It is recommended (SHOULD) but not mandatory.
- Installation is possible without reasons; the runtime shows fallback text.
- The user can approve and revoke required/optional permissions individually.
- Optional permissions can be approved later, or existing permissions revoked, while running (SHOULD).
- In the reference implementation required permissions are checked and locked on the consent screen; optional ones start unchecked.

### Approval flow (reference implementation)

1. The user selects a `.w2in` (or a bundled package).
2. `PackageReader` validates syntax, paths, sizes, integrity and signature.
3. The runtime-generated consent screen shows:
   - package name / id / version
   - developer identity claims (marked unverified)
   - developer description (or fallback text)
   - requested capabilities
   - developer reason and runtime description for each
   - required / optional
   - known package source, if any
   - SHA-256 fingerprint of the whole `.w2in`
   - signature verification result
   - key trust state (new / matches pin / changed)
   - remote-input and automation risk warnings
4. The user approves required/optional individually.
5. The approval is bound to "package fingerprint + signer fingerprint + permission set".
6. The session starts; `session.ready` reflects effective permissions.
7. Permissions can be changed from the Permissions UI at any time; revocation applies from the next message.

The consent UI is **runtime-owned** and must not be controlled by package content.

### Warning text (reference implementation)

- An approved Input can generate actions without direct physical input.
- A malicious Input can cause unintended actions or data loss on the remote computer.
- A valid signature does not guarantee safe behaviour.
- A developer's description does not guarantee actual behaviour.

## 5. Automation

Manual input, macros, timers and automation are indistinguishable from the resulting input events. The `input.*` permissions therefore **explicitly include the possibility of automation**. The runtime enforces **capability**, not the purpose behind an action. There is no separate "automation" permission.

## 6. API availability and authorization

SDK APIs exist even without permission. On every call the runtime checks:

1. The execution session and message source
2. Method name and arguments
3. Manifest declaration
4. User approval
5. Runtime capability and connection state

Only then is the operation forwarded to the adapter. Unauthorized operations MUST NOT be forwarded. A structured error is returned instead.

| Situation | Code |
| --- | --- |
| Not declared | `PERMISSION_NOT_DECLARED` |
| Declared, not approved | `PERMISSION_DENIED` |
| Revoked after approval | `PERMISSION_REVOKED` |
| Not implemented | `NOT_SUPPORTED` |
| Transport not connected | `NOT_CONNECTED` |
| Background, stopped, or no handshake | `NOT_ACTIVE` |

`OK` means the runtime accepted it; it does not guarantee remote execution.

## 7. Host services

Abstract operations implemented by the host. **Android classes or Intents are not part of the specification interface.** A host that does not support one returns `NOT_SUPPORTED`.

| API | Abstract operation | Limits |
| --- | --- | --- |
| `document.open` / `document.save` | Read/save a user-selected document | Requires user action, 256 KiB, UTF-8 text |
| `haptic.pulse` | Short haptic effect | Foreground session only, short |
| `clipboard.write` | Text write only | 8 KiB, no read permission, foreground only |
| `share.text` | Standard OS share UI | User sees the content, no arbitrary Intent |

- No direct filesystem access. The host mediates a picker and returns only the chosen content.
- Automatic file selection/saving is prohibited.
- Haptics and clipboard in the background are prohibited.
- There is no clipboard **read** permission.
- Sharing is limited to text and a subject, not arbitrary Intents.
- Only one `requestId` may be pending at a time.
- The `document.open/save` ack only means the host picker was started; the result arrives as `document.result`.

### Native user action requirement (reference implementation)

- Only **real touch/key events** recorded by the Activity count. Synthetic DOM events do not.
- `clipboard.write`, `storage.document` and `system.share` each **consume** one native gesture; the same gesture cannot authorize a second call.
- `feedback.haptic` requires a foreground session but not the one-shot rule (so a delayed hold-complete effect can work).
- Rate limits: haptic 45 ms coalescing and at most 6/s; clipboard 250 ms coalescing; document 750 ms cooldown; share 1 s cooldown.

## 8. Security notifications

When the runtime blocks an undeclared, unapproved, revoked or unimplemented operation, it can notify the user independently of the Input (SHOULD). Notifications distinguish:

- Undeclared capability
- Declared but not approved
- Revoked
- Unimplemented
- Ordinary connection/lifecycle state

Repeats are aggregated to avoid notification floods (MUST). An unauthorized API call MUST NOT automatically open a permission dialog.

## 9. Revocation and release

- On revocation the runtime releases held input.
- Blur, WebView destruction, app stop, rotation and transport disconnect also release.
- If release fails (for example no connection), `input.released.sent` reports how many were actually sent. The runtime does not claim success it did not have.
- Held input is not replayed after reconnecting (loss is preferred over duplicate input).

## 10. Prohibitions (normative)

- Passing RDP credentials, cookies or tokens to a package (MUST NOT).
- Auto-granting permissions because a package is signed (MUST NOT).
- Presenting the `publisher` string as an authenticated issuer (MUST NOT).
- Forwarding unauthorized operations to the input adapter (MUST NOT).
- Terminating the session or RDP because of a permission error (MUST NOT).
- Weakening Android-side protections because legacy TCP is "untrusted" (MUST NOT).

## Read next

- [Session protocol](Protocol-EN)
- [Lifecycle and storage](Lifecycle-and-Storage-EN)
- [Runtime security](Runtime-Security-EN)
- [SDK reference](SDK-Reference-EN)
