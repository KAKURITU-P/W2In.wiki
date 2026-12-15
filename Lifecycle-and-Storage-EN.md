# Lifecycle and storage

**English** | [日本語](Lifecycle-and-Storage)

> **Scope**: Specification explanation + reference implementation behaviour. Normative: `spec/02-protocol.md` and `spec/04-identity-permissions.md` §6.10 and §6.12. Reference: `docs/21-package-updates.md`, `docs/19-specification-maturation.md` §19.5 and §19.13. Reference commit `e1abd50`.
> **Legend**: MUST / SHOULD / MAY are specification requirements. "Reference implementation" means W2IN Box behaviour. "Proposal" means an unapproved future design.

## 1. Session lifecycle

![Diagram](https://raw.githubusercontent.com/wiki/KAKURITU-P/W2In/diagrams/lifecycle-and-storage-en-1.svg)

<details>
<summary>Mermaid source</summary>

```text
stateDiagram-v2
    [*] --> Selected: package selected
    Selected --> Approved: permissions approved
    Approved --> Loading: WebView load
    Loading --> Handshaken: client.hello
    Handshaken --> Active: session.ready + foreground
    Active --> Background: background / management UI
    Background --> Active: foreground again
    Active --> Released: stop / disconnect / revocation
    Background --> Released: stop / disconnect / revocation
    Released --> [*]: release → flush → stop
```

</details>

### Normative points

- Sending input requires a **handshaken, foreground, non-stopped** session (MUST).
- `client.bye` releases all held input and withdraws execution authorization. A new hello is required afterwards.
- A permission error does not terminate the session.
- Session shutdown order is release → flush → stop (for `session.disconnect`).

### Reference implementation behaviour

- One package session at a time. Running multiple packages concurrently is not supported.
- Opening the management UI releases held input and blocks package input. Closing it resumes the same session without reloading the WebView.
- `RuntimeBinding` generation numbers bind the bridge, listeners and host dialogs; late messages from an old generation are rejected.
- The WebView is reused for a normal update of the same storage/origin subject and recreated when the subject changes.
- On renderer crash, held input is released and Reload recreates the WebView.

### Proposal (not implemented)

`docs/19-specification-maturation.md` §19.5 proposes these events. **They are not normative.**

```text
session.suspended   runtime -> client  (reason, targetGeneration)
session.resumed     runtime -> client  (targetGeneration)
session.terminating runtime -> client  (reason)
session.targetChanged runtime -> client (targetGeneration, display config)
```

Proposed rules: suspension rejects new input and releases held input; no held input is replayed after resume; old target-generation input and async results are discarded.

## 2. Viewport

`session.ready.viewport` and `viewport.changed` report:

| Field | Meaning |
| --- | --- |
| `widthCss`, `heightCss` | Available area in CSS px |
| `devicePixelRatio` | Device density scale |
| `densityDpi` | Density |
| `orientation` | Orientation |
| `displayId` | Display identifier |
| `insetsCss {top,right,bottom,left}` | Safe-area insets |

- CSS px is the layout unit. On Android WebView at default zoom it roughly corresponds to dp. Physical px = CSS px × `devicePixelRatio`.
- Do not assume the same pixel size across devices.
- Rotation, split-screen and IME changes emit `viewport.changed`. Do not cache the first value forever.
- While W2IN Box management is open, it is not part of the Input viewport (the Input is paused underneath).

## 3. Storage: `storage.private`

### Messages

```json
{ "v": 1, "type": "storage.get", "requestId": 1, "key": "preset.main" }
```

```json
{ "v": 1, "type": "storage.set", "requestId": 2, "key": "preset.main", "value": "..." }
```

Responses:

```json
{ "v": 1, "type": "storage.value", "requestId": 1, "key": "preset.main", "value": null }
```

```json
{ "v": 1, "type": "storage.ack", "requestId": 2, "ok": true, "key": "preset.main" }
```

### Rules

- Permission: `storage.private`.
- `requestId` is client-assigned and correlates the response (number or string).
- `key`: `^[A-Za-z0-9._-]{1,64}$`.
- `value`: UTF-8, max **64 KiB**. Total over **256 KiB** returns `storage_full`.
- Storage is key/value only. Schema and migration are the package's responsibility.
- On failure both `storage.ack` (`ok:false`) and `error` may arrive.
- Do not store RDP credentials, tokens or secrets in `storage.private` (they are not available to the package anyway).

> **Size note**: The session message limit is 16 KiB, so a full 64 KiB value cannot be sent in one message (`spec/02-protocol.md` §4.9). The effective limit is the smaller of the message and payload limits. String `requestId` values are at most 256 characters. A package MUST handle data it can read but cannot write back.

## 4. Storage namespaces

`spec/04-identity-permissions.md` §6.12 is a normative requirement in W2IN 1.0. In the reference implementation, storage and WebView origins are separated by:

- **Signed package**: package ID + **SHA-256 of the signer public key**
- **Unsigned package**: package ID + **persistent install ID**

Normative:

- Different trust identities MUST NOT share storage.
- A normal update of the same trust identity MUST keep the storage principal.
- Cross-trust migration requires explicit approval, an empty target and keeping the source (MUST).
- The concrete mechanism is implementation-defined (MAY).

Consequences:

- A normal update by the same signer with the same ID keeps the namespace.
- A different signer, or a signed↔unsigned switch, gets a different namespace and origin.
- Another package using the same self-asserted ID cannot read existing presets.
- Legacy Beta id-only storage is copied only after **explicit user approval**. The original data is kept.

> **Residual risk**: Two unsigned packages with the same ID share a namespace if the user chooses the same install. Old-origin localStorage is not migrated automatically.

## 5. Deleting saved data

- When deleting an Input, the user chooses "keep settings" or "remove settings".
- Uninstalling a package and deleting its data are separate operations.
- Reinstalling (same ID + signer) can recover `storage.private`. A data-management UI is future work.
- `WebStorage.deleteOrigin()` / `deleteAllData()` are **deletion requests**. Actual removal of WebView localStorage / IndexedDB is unverified, and complete deletion is not guaranteed.
- Logs also record only that deletion was requested.

## 6. WebView localStorage vs W2IN storage

- `storage.private` is the W2IN storage API, keyed by signer/install ID.
- WebView `localStorage` / IndexedDB are implementation-specific per-origin stores. W2IN does not define them as its storage API.
- The reference implementation separates package origins, but does not guarantee migration or selective deletion across a trust change.
- Use `storage.private` for durable presets.

## 7. Document storage (host service)

`document.open` / `document.save` handle only documents the user selects.

- UTF-8 text, max 256 KiB.
- Requires user action.
- The host mediates the picker; the package never receives a URI.
- The result is asynchronous `document.result`.

This is not filesystem access.

## 8. Held input release in the lifecycle

See [Input events](Input-Events-EN#4-ledger-and-release-order-normative) for triggers and ordering. `input.released.count` and `sent` are different values.

## Read next

- [Session protocol](Protocol-EN)
- [Permissions and host services](Permissions-and-HostServices-EN)
- [Updates and versions](Updates-and-Versions-EN)
- [Runtime development](Runtime-Development-EN)
