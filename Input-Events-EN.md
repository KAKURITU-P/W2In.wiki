# Input events

**English** | [日本語](Input-Events)

> **Scope**: Specification explanation. Normative: `spec/02-protocol.md` §4.4, §4.7, §4.8. Reference: `docs/17-input-developer-guide.md` §17.7. Reference commit `e1abd50`.
> **Legend**: MUST / SHOULD / MAY are specification requirements. "Reference implementation" means W2IN Box behaviour.

## 1. Keyboard

| Type | Fields | Range | Permission |
| --- | --- | --- | --- |
| `key.down` | `code` | 0..127 (Windows Set-1) | `input.keyboard` |
| `key.up` | `code` | 0..127 | `input.keyboard` |
| `key.tap` | `code` | 0..127; down and up in one message | `input.keyboard` |
| `text` | `text` | Printable BMP, max 64 code points | `input.text` |

- `extended` (boolean, default false): extended scan code.
- A duplicate down for the same key is ignored; an up for a key that is not held is ignored (idempotent).
- `key.tap` while the same key is held returns `INVALID_ARGUMENT` (`key_already_held`).
- **Modifiers are pressed and released explicitly by the package.** The runtime does not synthesize `c/s/a/w` flags. For simultaneous presses, send `SHIFT down → A down → A up → SHIFT up`.
- `text` lets the client send a string of up to 64 code points in one message. The runtime validates it and passes it to the host as one input event per code point. Surrogates/non-BMP and control characters return `INVALID_ARGUMENT` (`text_unsupported`).
- The runtime does not generate key repeat. Long-press repeat is the package's responsibility.

```json
{ "v": 1, "type": "key.down", "code": 42 }
```

```json
{ "v": 1, "type": "key.down", "code": 30, "extended": false }
```

```json
{ "v": 1, "type": "text", "text": "W2IN text" }
```

### Extended keys

When `extended` is omitted, the SDK uses the standard E0 table (Delete, arrows, PageUp/PageDown, Home/End, Win, and so on). Pass it explicitly for keys outside that table.

```js
W2IN.key.down(0x53, true);   // Delete, E0
W2IN.key.up(0x53, true);
```

## 2. Pointer

| Type | Fields | Range | Permission |
| --- | --- | --- | --- |
| `pointer.move` | `dx`, `dy` | ±2048 each | `input.pointer` |
| `pointer.button` | `button` (`left`/`right`), `down` | — | `input.pointer` |
| `pointer.click` | `button` | — | `input.pointer` |
| `wheel` | `dx`, `dy` | ±1200 each | `input.scroll` |

- `pointer.move` is in **W2IN pointer units** (device-independent, before host cursor sensitivity).
- Runtime Core validates the range only and forwards the value unchanged. The transport does not apply cursor sensitivity either. The host (WingRDP Display) applies its own sensitivity.
- Button down/up is idempotent. `pointer.click` while a button is held returns `INVALID_ARGUMENT` (`button_already_held`).
- Positive `wheel` `dy` is downward.

```json
{ "v": 1, "type": "pointer.move", "dx": 12, "dy": -8 }
```

```json
{ "v": 1, "type": "pointer.button", "button": "left", "down": true }
```

```json
{ "v": 1, "type": "wheel", "dx": 0, "dy": 120 }
```

### Pointer unit responsibilities

| Layer | Responsibility |
| --- | --- |
| Input package | Produce a relative delta from its gesture logic. Its own touchpad sensitivity is allowed |
| SDK | Round `pointer.move(dx, dy)` to integers and send them unchanged |
| Runtime Core | Validate ±2048 only; no scaling or reinterpretation |
| Transport | Encode into the host protocol; no cursor sensitivity |
| Host | Apply its own sensitivity (WingRDP Display currently ×2) |

> **Note**: The earlier claim that the legacy adapter doubles deltas was a **documentation error**. `LegacyTcpTransport` does not change `dx`/`dy`. Do not add transport-specific compensation to new Inputs.

## 3. Display and control

| Type | Fields | Meaning | Permission |
| --- | --- | --- | --- |
| `display.touch` | `enabled` (bool) | Toggle display-side touch input | `input.display-touch` (extension) |
| `input.releaseAll` | — | Release all held keys/buttons | None (always safe) |
| `session.disconnect` | — | Release → `disconnect` → flush → stop | `session.disconnect` (extension) |
| `ping` | `t` (number) | Returns `pong` | None |

`session.disconnect` queues release events, then **waits for the writes to complete** before disconnecting. Reconnecting after that requires user action (or runtime policy).

`input.releaseAll` and `client.bye` need no permission because they only move to a safer state.

## 4. Ledger and release order (normative)

The runtime keeps keys (scan code + extended) and buttons in one ledger.

- Down is idempotent. Exceeding the limits (16 keys, 2 buttons) returns `INVALID_ARGUMENT` (`input_limit`).
- Up for something not held is ignored.
- Bulk release goes "keys from the back, then buttons from the back".
- On send failure the ledger is rolled back and `NOT_CONNECTED` is returned.
- If the transport is already disconnected, the ledger is discarded and `input.released` records `sent:0` (no replay).

Release order from `spec/02-protocol.md` §4.7:

1. Keys: up in **reverse press order** (so modifiers end up last).
2. Buttons: up in **reverse press order**.
3. Keys before buttons.
4. For `session.disconnect`: release → `disconnect` frame → flush → stop the socket.
5. On detected transport disconnect, discard the ledger without replay and record `sent:0` in `input.released`.

Example: `A down, Shift down, left button down` is released as `Shift up, A up, left up`.

`input.released.count` is how many were targeted; `sent` is how many were actually sent. The runtime distinguishes them rather than pretending release succeeded.

## 5. What triggers release

- `input.releaseAll`
- `client.bye`
- `session.disconnect`
- Package blur / WebView destruction
- App stop
- Page-destroying changes such as rotation
- Transport disconnect
- Permission revocation
- Trusted dialogs (for example the management UI)

> The host side (legacy TCP) has no automatic release. The client ledger is essential. An immediate process kill or power loss can still lose the final frames.

## 6. Legacy TCP mapping in the reference adapter

`transport-legacy` converts W2IN events to these frames. W2IN semantics (idempotency, ledger, ranges, permissions) have already been enforced by the runtime. **This is not the W2IN standard transport.**

| W2IN | Legacy TCP |
| --- | --- |
| `Key(sc, down, ext)` | `{"t":"key","sc":sc,"down":down,"c":0,"s":0,"a":0,"w":0,"e":ext?1:0}` |
| `Text(cp)` | `{"t":"unicode","cp":cp}` |
| `PointerMove(dx,dy)` | `{"t":"mouse","dx":dx,"dy":dy}` |
| `PointerButtonEvent` | `{"t":"btn","btn":"left","down":true}` |
| `PointerClick` | `{"t":"tap","btn":"left"}` |
| `Wheel(dx,dy)` | `{"t":"scroll","dx":dx,"dy":dy}` |
| `DisplayTouch` | `{"t":"display_touch","enabled":true}` |
| `Disconnect` | `{"t":"disconnect"}` |
| (on connect) | `{"t":"hello","v":1,"app":"wingrdpad-w2in","displayTouch":true}` |

The authoritative shapes are WingRDP's `docs/INPUT_PROTOCOL.md` and `transport-legacy/.../LegacyTcpTransport.kt`.

Legacy TCP properties: no authentication, no acks, no retransmission, one client, IPv4 loopback only, no automatic release.

## Read next

- [Session protocol](Protocol-EN)
- [Permissions and host services](Permissions-and-HostServices-EN)
- [Examples](Input-Examples-EN)
- [SDK reference](SDK-Reference-EN)
