# Session protocol v1

**English** | [日本語](Protocol)

> **Scope**: Specification explanation. Normative sources: `spec/02-protocol.md` and `schemas/protocol.schema.json`; numeric values are authoritative in `runtime-core/.../Protocol.kt`. Reference commit `e1abd50`.
> **Legend**: MUST / SHOULD / MAY are specification requirements. "Reference implementation" means W2IN Box behaviour.

## 1. Transport-independent

The session protocol defines **logical messages** between the HTML execution environment and the runtime. Whether the lower layer is a JS bridge or `postMessage` is not specified.

The Android reference implementation uses `W2INNative.post(String) -> String`, exchanging one JSON string per message.

- Encoding: **UTF-8**
- Per-message limit: **16 KiB** (JSON bytes)
- Rate: **400 msg/s**, burst **200**. Exceeding it returns `rate_limited`
- Unknown **fields** may be ignored (MAY)
- Unknown `type` values MUST be rejected
- `v` is 1 only; other values are rejected
- Individual payload maxima (e.g. 64 KiB for `storage.set`, 256 KiB for documents) do not replace the message limit. The effective limit is the smaller of the two (§8)

## 2. Envelope

```json
{ "v": 1, "type": "key.down", "code": 30 }
```

| Field | Type | Required | Meaning |
| --- | --- | --- | --- |
| `v` | integer | Optional (default 1) | Message version. Anything but 1 is rejected |
| `type` | string | Yes | Message type |

One message is one JSON object. Do not pack arrays or multiple objects into one message.

## 3. Synchronous ack and authorization

`post()` synchronously returns one of:

```json
{ "ok": true }
```

```json
{
  "ok": false,
  "error": {
    "code": "PERMISSION_NOT_DECLARED",
    "permission": "input.keyboard",
    "message": "permission is not declared by the package: input.keyboard"
  }
}
```

- `ok:true` means only that the **runtime accepted** the message. It does not guarantee host delivery or RDP effect (legacy TCP has no ack).
- A permission error does not terminate input, the session or RDP.
- Asynchronous notifications also arrive as `error` events.

### Public ack codes

| Code | Meaning |
| --- | --- |
| `OK` | Accepted (actually `ok:true`) |
| `PERMISSION_NOT_DECLARED` | Not declared in the manifest |
| `PERMISSION_DENIED` | Declared but not approved |
| `PERMISSION_REVOKED` | Revoked after approval |
| `NOT_SUPPORTED` | Runtime / transport does not implement it |
| `NOT_CONNECTED` | Transport is not connected |
| `NOT_ACTIVE` | Session is stopped, in the background, or not handshaken |
| `INVALID_ARGUMENT` | Invalid argument; `detail` carries specifics |

`INVALID_ARGUMENT` details include `invalid_scancode`, `invalid_delta`, `invalid_button`, `invalid_wheel`, `input_limit`, `key_already_held`, `button_already_held`, `empty_text`, `text_too_long`, `text_unsupported`, `missing_request_id`, `invalid_request_id`, `invalid_storage_key`, `storage_value_too_large`, `storage_full`, `document_too_large`, `document_request_pending`, `invalid_mime_types`, `invalid_mime_type`, `invalid_document_name`, `invalid_haptic_effect`, `invalid_subject`, `text_too_large`.

Protocol-level errors: `message_too_large`, `rate_limited`, `invalid_json`, `protocol_version_unsupported`, `missing_type`, `handshake_required`, `handshake_duplicate`, `unknown_message_type`, `internal_error`.

## 4. Handshake

```json
{ "v": 1, "type": "client.hello", "protocolVersion": 1,
  "capabilities": ["text.unicode", "pointer.relative", "wheel.axis",
                   "display.touch", "storage.kv", "session.disconnect"] }
```

- Send it **exactly once**, before the first input message.
- A second hello returns `handshake_duplicate`.
- On success, `session.ready` arrives asynchronously.
- `capabilities` are the client's self-declared **features**, not permission grants. They are optional.
- Even after hello, sending input requires a foreground, non-stopped session.

Termination:

```json
{ "v": 1, "type": "client.bye" }
```

- Releases all held input and withdraws execution authorization. A new hello is required afterwards.
- The transport does not stop immediately (runtime policy).

## 5. Client → runtime messages

Details in [Input events](Input-Events-EN).

| Category | Types |
| --- | --- |
| Handshake | `client.hello`, `client.bye` |
| Keyboard | `key.down`, `key.up`, `key.tap`, `text` |
| Pointer | `pointer.move`, `pointer.button`, `pointer.click`, `wheel` |
| Display / control | `display.touch`, `input.releaseAll`, `session.disconnect`, `ping` |
| Storage | `storage.get`, `storage.set` |
| Host APIs | `document.open`, `document.save`, `haptic.pulse`, `clipboard.write`, `share.text` |

## 6. Runtime → client events

| Type | Main fields | When |
| --- | --- | --- |
| `session.ready` | §6.1 | Right after hello is accepted |
| `display.config` | `uiLanguage`, `keyboardLayout`, `theme`, `cursorSpeed`, `scrollSpeed`, `naturalScroll`, `scrollInertia` | When `display.info` is approved and host config arrives |
| `transport.state` | `state` (`disconnected`/`connecting`/`connected`), `kind`, `detail` | Connection state changes |
| `viewport.changed` | `widthCss`, `heightCss`, `devicePixelRatio`, `densityDpi`, `orientation`, `displayId`, `insetsCss{top,right,bottom,left}` | Rotation or split change |
| `permissions.changed` | `permissions`, `revoked` | Approval or revocation while running |
| `input.released` | `reason`, `count`, `sent` | Bulk release |
| `storage.value` | `requestId`, `key`, `value` (nullable) | `storage.get` response |
| `storage.ack` | `requestId`, `ok`, `key` | `storage.set` response |
| `document.result` | `requestId`, `action`, `ok`, `cancelled`, `name?`, `mimeType?`, `text?`, `size?`, `error?` | Document operation completed |
| `pong` | `t` | `ping` response |
| `error` | `code`, `message`, `requestId?`, `permission?`, `detail?` | Rejection or failure |

### 6.1 session.ready

```json
{
  "v": 1,
  "type": "session.ready",
  "sessionId": "<UUID>",
  "protocolVersion": 1,
  "specVersion": "0.1",
  "package": {
    "id": "com.example.hello",
    "name": "Hello W2IN",
    "version": "0.1.0",
    "publisherId": "com.example",
    "publisherName": "Example",
    "manifestSha256": "<64 hex>",
    "packageSha256": "<64 hex>",
    "signatureVerified": false,
    "signerKeyId": null
  },
  "transport": { "kind": "legacy-tcp-v1", "state": "connected" },
  "capabilities": ["input.keyboard", "input.pointer", "input.scroll", "input.text"],
  "permissions": ["input.keyboard", "input.pointer", "input.scroll", "input.text"],
  "requestedPermissions": ["input.keyboard", "input.pointer", "input.scroll", "input.text", "storage.private"],
  "requiredPermissions": ["input.keyboard", "input.pointer", "input.scroll", "input.text"],
  "optionalPermissions": ["storage.private"],
  "permissionDetails": [
    { "id": "input.keyboard", "required": true, "reason": "Send A and Shift+A.",
      "runtimeDescription": "Generate keyboard key press and release events.",
      "declared": true, "supported": true, "granted": true, "revoked": false }
  ],
  "viewport": { "widthCss": 400, "heightCss": 900, "devicePixelRatio": 2.625,
                "densityDpi": 420, "orientation": "portrait", "displayId": 0,
                "insetsCss": { "top": 0, "right": 0, "bottom": 0, "left": 0 } },
  "limits": { "maxMessageBytes": 16384, "maxHeldKeys": 16,
              "maxTextCodePoints": 64, "maxDelta": 2048,
              "maxWheel": 1200, "maxStorageValue": 65536 },
  "client": { "requestedCapabilities": ["text.unicode"] }
}
```

- `permissions` are the **effective** permissions (declaration ∩ approval ∩ implementation).
- `capabilities` are everything the runtime implements, not permission grants. A package can use them for graceful degradation.
- `permissionDetails` distinguish required/optional, developer reason, runtime description, granted and revoked state.
- `display` is included only when `display.info` is approved and host config has been received.
- `signatureVerified` is signature self-consistency only, not publisher trust.

## 7. Message flow

![Diagram](https://raw.githubusercontent.com/wiki/KAKURITU-P/W2In/diagrams/protocol-en-1.svg)

<details>
<summary>Mermaid source</summary>

```text
sequenceDiagram
    participant P as Input (page)
    participant R as Runtime
    participant T as Transport
    participant H as Host
    P->>R: client.hello (protocolVersion 1)
    R-->>P: session.ready (permissions, capabilities, limits)
    R->>T: start()
    T->>H: connect / hello
    H-->>T: config
    R-->>P: display.config (if display.info granted)
    P->>R: key.down / pointer.move / ...
    R->>R: session, args, declaration, approval, capability, connection
    alt authorized
        R->>T: InputEvent
        T->>H: host frame
        R-->>P: {"ok": true}
    else rejected
        R-->>P: {"ok": false, "error": {...}}
    end
    P->>R: client.bye / session.disconnect
    R->>R: release all held input
    R->>T: flush + stop
```

</details>

## 8. Size-limit contract

From `spec/02-protocol.md` §4.9. W2IN distinguishes the **whole message** from an **individual payload**.

| Layer | Limit | Unit | Applies to |
| --- | --- | --- | --- |
| Whole control message | 16 KiB | UTF-8 JSON bytes | Both directions, excluding events with bulk payloads |
| Storage value | 64 KiB | Decoded UTF-8 | One key; 256 KiB total per package |
| Document text | 256 KiB | Decoded UTF-8 | Open result and save request |
| Clipboard text | 8 KiB | Decoded UTF-8 | `clipboard.write` |
| Share text | 16 KiB | Decoded UTF-8 | `share.text` |
| Text | 64 code points | Unicode | `text` |

- **A payload maximum does not replace the message limit.** The effective payload is at most "message limit − envelope − JSON escaping overhead".
- Limits always count **encoded UTF-8 bytes**, not characters. Japanese is 3 bytes per character.
- Metadata (`requestId`, `key`, `suggestedName`, `mimeType`, `subject`, ...) also consumes the message budget.
- `session.ready.limits` values are **maxima**, not a promise that one message can carry all of them. Read them with `maxMessageBytes`.
- Web → Runtime uses the smaller of both limits. Runtime → Web control messages MUST be at most 16 KiB; events with bulk payloads MUST stay within the corresponding payload maximum.
- Data may be readable but not writable back (a 64 KiB storage value, a 256 KiB document). The runtime MUST NOT silently truncate. A package MUST handle this (key splitting, export, host save UI, ...).
- Over-limit results are `message_too_large` (whole message) or `INVALID_ARGUMENT` + `detail` (payload). They do not end the session, input or RDP.
- Chunked transfer is not required for 1.0. `docs/22-message-transfer-design.md` is a post-1.0 proposal.

## 9. Not legacy TCP

This is the W2IN session layer. TCP frames to a host are not part of the W2IN specification. The reference adapter mapping is described in [Input events](Input-Events-EN).

## 10. Ack and asynchronous event contract

From `spec/02-protocol.md` §4.13.

- Every Web → Runtime message gets exactly one synchronous ack, accepted or rejected (MUST).
- The ack is a W2IN API-boundary contract, not a property of the underlying transport. With an asynchronous channel, the runtime or a runtime-provided adapter MUST provide ack/`requestId` correlation at the boundary. A raw asynchronous channel without an ack adapter is not a v1 W2IN message channel.
- An ack means only that the runtime accepted or rejected the message. It does not mean host delivery, RDP effect or completion of asynchronous work.
- Request/result correlation: `client.hello` → `session.ready`, `ping` → `pong`, `storage.get` → `storage.value`, `storage.set` → `storage.ack`, `document.open/save` → `document.result`, `input.releaseAll` → `input.released`.
- Ack and asynchronous event order is not guaranteed. Correlate by `requestId` and do not depend on order (MUST).
- The final result for one `requestId` is delivered once (MUST). Unknown `requestId` results are ignored (MUST).
- Delivery checks the session generation and the page's active state (MUST). Old-generation events MUST NOT reach a new page.
- After `session.disconnect`, no asynchronous events for that generation may be sent (MUST).

## 11. Capabilities

From `spec/02-protocol.md` §4.11.

- In v1, a capability is an **opaque string**. Feature-detect by exact match (MUST). Ignore unknown capabilities (MUST).
- A capability is not a permission grant. `input.keyboard` as a capability does not grant the `input.keyboard` permission.
- v1 mixes permission names, protocol features (`text.unicode`) and transport names (`transport.legacy-tcp-v1`). The namespace is not organized yet.
- `client.hello.capabilities` is a self-declaration by the client, not a permission or runtime guarantee.
- Future namespace/registration rules are a proposal (`docs/19` §19.9).

## 12. Required fields and defaults

From `spec/02-protocol.md` §4.12.

| Message | Field | Schema | v1 reference | 1.0 treatment |
| --- | --- | --- | --- | --- |
| `pointer.button` | `down` | Required | Defaults to `false` | Packages SHOULD be explicit. Runtimes MAY keep the v1 default |
| `display.touch` | `enabled` | Required | Defaults to `true` | Same |

- A runtime MUST NOT invent other defaults.
- Schema-required but runtime-lenient is a recorded, intentional v1 difference.

## 13. Error code and detail

From `spec/02-protocol.md` §4.10.

- `error.code` is the main kind; `error.detail` is supplementary detail.
- Historically some detail values also appear in `code`. Receivers MUST accept the values listed in `schemas/protocol.schema.json`.
- New values MAY be added. Existing values MUST NOT be removed or redefined without a protocol major change.
- Packages SHOULD ignore unknown `code`/`detail` safely and log them.

## Read next

- [Input events](Input-Events-EN)
- [Permissions and host services](Permissions-and-HostServices-EN)
- [SDK reference](SDK-Reference-EN)
- [Runtime development](Runtime-Development-EN)
