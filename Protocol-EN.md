# Session protocol v1

**English** | [日本語](Protocol)

> **Scope**: Specification explanation. Normative sources: `docs/04-protocol.md` and `schemas/protocol.schema.json`; numeric values are authoritative in `runtime-core/.../Protocol.kt`. Reference commit `e985a50`.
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

## 8. Known message-size inconsistency

Current limits recorded in `docs/19-specification-maturation.md` §19.15:

- Client → runtime message: **16 KiB**
- `storage.set` value: **64 KiB**
- Document text: **256 KiB**
- Runtime → web events have no equivalent 16 KiB check

So the ordinary JSON bridge cannot carry a full 64 KiB storage value or a 256 KiB document body from the client, while the runtime can send a 256 KiB document result to the page. **The limits are inconsistent.**

Design for the effective limits. Chunked transfer (`data.begin` / `data.chunk` / `data.end` / `data.cancel`) is a proposal and is not implemented.

## 9. Not legacy TCP

This is the W2IN session layer. TCP frames to a host are not part of the W2IN specification. The reference adapter mapping is described in [Input events](Input-Events-EN).

## Read next

- [Input events](Input-Events-EN)
- [Permissions and host services](Permissions-and-HostServices-EN)
- [SDK reference](SDK-Reference-EN)
- [Runtime development](Runtime-Development-EN)
