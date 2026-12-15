# SDK reference

**English** | [日本語](SDK-Reference)

> **Scope**: API reference for the official SDK (`sdk/w2in-sdk.js` 0.1). The SDK is **optional**; the specification is the [protocol](Protocol-EN). Reference commit `e1abd50`.
> **Note**: The SDK does not enforce permissions. The runtime enforces every limit.

## 1. Loading

```html
<script src="/__w2in/sdk.js"></script>
```

- `/__w2in/sdk.js` is a reserved path served by the runtime. Do not bundle the SDK in your package.
- The SDK is served at the relative path `/__w2in/sdk.js` on the execution environment's origin. Do not assume an absolute URL.
- It exposes `window.W2IN`.
- Type definitions are in `sdk/w2in-sdk.d.ts`.
- The SDK version is `W2IN.version` (`"0.1"`), separate from `specVersion`.

## 2. Properties

| Property | Type | Meaning |
| --- | --- | --- |
| `W2IN.__sdk` | `true` | SDK marker |
| `W2IN.version` | `string` | SDK version (`"0.1"`) |
| `W2IN.codes` | `Record<string, number>` | Named scan codes (`A`, `ENTER`, `SHIFT`, `F1`, ...) |
| `W2IN.ready` | `boolean` | Whether `session.ready` was received |
| `W2IN.session` | `SessionReady \| null` | Session information |
| `W2IN.display` | `DisplayConfig \| null` | Host display config (with `display.info`) |
| `W2IN.transport` | `"disconnected" \| "connecting" \| "connected"` | Transport state |
| `W2IN.viewport` | `Viewport \| null` | Current viewport |
| `W2IN.permissions` | `string[]` | Copy of effective permissions |
| `W2IN.capabilities` | `string[]` | Copy of runtime capabilities |
| `W2IN.heldModifiers` | `number[]` | Keys the SDK is tracking as held. Despite the name, the current SDK tracks every held key, not only modifiers |

Properties are read-only getters (arrays are copies).

## 3. Events

```js
W2IN.on(type, callback);   // returns W2IN
W2IN.off(type, callback?);  // returns W2IN
```

### Supported events

| Type | Callback argument | Description |
| --- | --- | --- |
| `ready` | `SessionReady` | On `session.ready`; replayed if subscribed late |
| `session` | `SessionReady` | Same as `ready` |
| `config` | `DisplayConfig & {v,type}` | On `display.config` |
| `transport` | `TransportStateEvent` | Connection state changes |
| `viewport` | `Viewport & {v,type}` | On `viewport.changed` |
| `permissions` | `PermissionsChangedEvent` | Approval or revocation |
| `capabilities` | `string[]` | Runtime capability list (an SDK-level derived event) |
| `released` | `InputReleasedEvent` | Bulk release |
| `storage` | `StorageValueEvent \| StorageAckEvent` | Storage responses |
| `document` | `DocumentResultEvent` | Document operation result |
| `error` | `W2inErrorEvent` | Rejection or failure |
| `pong` | `PongEvent` | `ping` response |
| `*` | `(type, payload)` | Every event |

> **Note**: Event names are **SDK-level names**, not wire message types. The mapping is `ready`/`session` ← `session.ready`, `config` ← `display.config`, `transport` ← `transport.state`, `viewport` ← `viewport.changed`, `permissions` ← `permissions.changed`, `released` ← `input.released`, `storage` ← `storage.value`/`storage.ack`, `document` ← `document.result`, `error` ← `error`, `pong` ← `pong`, `capabilities` ← `session.ready.capabilities`.
>
> `capabilities` is declared in `W2inEvents` as `capabilities: string[]` (`sdk/w2in-sdk.d.ts:193`). There is no independent wire message. Replaying `permissions` to a late subscriber carries `revoked: []`; the current SDK does not retain the revoked set for replay.

### Event flow

`session.ready` emits `ready` / `session` / `permissions` / `capabilities`. `permissions.changed` emits `permissions`. `storage.value` / `storage.ack` emit `storage`; `document.result` emits `document`; `error` emits `error`.

## 4. Keyboard

```js
W2IN.key.down(code, extended?);   // Ack
W2IN.key.up(code, extended?);     // Ack
W2IN.key.tap(code, extended?);    // Ack: down + up
W2IN.key.chord(modifiers, code);  // Ack: mods down → tap → mods up (reverse)
W2IN.text(value);                // Ack
```

- `code`: a number (0..127) or a `W2IN.codes` name (`"A"`, `"SHIFT"`, `"ENTER"`, ...). Numeric strings work too.
- If `extended` is omitted, the SDK applies its E0 table (Delete, arrows, PageUp/PageDown, Home/End, Win).
- `chord` takes an array of modifiers. Modifiers already held are not pressed again.
- `text` sends the string in one message; the runtime validates and converts it (printable BMP, max 64 code points).
- A successful `down` is recorded in `heldModifiers` and decremented by `up`.

## 5. Pointer

```js
W2IN.pointer.move(dx, dy);         // Ack: rounds to integers
W2IN.pointer.button(button, down); // Ack: "left" | "right"
W2IN.pointer.click(button);        // Ack
W2IN.pointer.scroll(dx, dy);       // Ack: rounds to integers
W2IN.pointer.wheel(dx, dy);        // alias of scroll
```

- `dx` / `dy`: ±2048 each (`move`), ±1200 (`scroll`).
- `button` is `"left"` or `"right"`; anything else normalizes to `"left"`.
- The SDK applies no transport or host sensitivity ([Input events](Input-Events-EN)).

## 6. Display and control

```js
W2IN.displayTouch(enabled);  // Ack: input.display-touch
W2IN.releaseAll();           // Ack: release all held input
W2IN.disconnect();           // Ack: release → disconnect → flush → stop
```

`releaseAll()` also clears the SDK's `heldModifiers`.

## 7. Storage

```js
await W2IN.storage.set(key, value);        // Promise<true>
const value = await W2IN.storage.get(key); // Promise<string | null>
```

- `key`: `^[A-Za-z0-9._-]{1,64}$`
- `value`: string, max 64 KiB (but mind the 16 KiB message limit)
- SDK timeout: 5 seconds.
- Rejects with an `Error` on failure.

## 8. Documents

```js
const result = await W2IN.document.open({ mimeTypes: ['application/json'] });
// result: DocumentResultEvent

await W2IN.document.save(text, {
  suggestedName: 'preset.json',
  mimeType: 'application/json'
});
```

- `open(options?)`: `mimeTypes?: string[]`, `timeoutMs?: number`
- `save(text, options?)`: `suggestedName?`, `mimeType?`, `timeoutMs?`
- Default timeout: 120 seconds.
- Permission: `storage.document`. Requires a user action.
- The result is a `DocumentResultEvent` (`action`, `ok`, `cancelled`, `name?`, `mimeType?`, `text?`, `size?`, `error?`).
- The current SDK rejects with an `Error` on cancellation or failure (it does not return a `DocumentResultEvent`). A future SDK may resolve with the result. Subscribe to the `document` event as well.

## 9. Haptic, clipboard, share

```js
W2IN.haptic.play(effect);          // "tick" | "tap" | "long-press" | "confirm" | "reject"
W2IN.clipboard.write(text);        // write only
W2IN.share.text(text, subject?);   // share UI
```

- Each requires `feedback.haptic`, `clipboard.write`, `system.share`.
- They work only in a foreground session.
- There is no clipboard read API.
- Sharing is text plus an optional subject.

## 10. Helpers

```js
W2IN.whenReady();              // Promise<SessionReady>
W2IN.hasPermission(id);        // boolean
W2IN.isExtended(code);         // boolean: in the E0 table
```

`whenReady()` resolves immediately if already ready, otherwise waits for `ready`.

## 11. Acks and errors

Every input method returns a synchronous `Ack`.

```ts
type Ack =
  | { ok: true; error?: undefined }
  | { ok: false; error: W2inErrorInfo };
```

```js
const ack = W2IN.key.down('A');
if (!ack.ok) {
  console.warn(ack.error.code, ack.error.permission, ack.error.detail);
  W2IN.key.up('A'); // clean up yourself if needed
}
```

- When the bridge is absent the SDK returns `bridge_unavailable`; JSON failures produce `bridge_error` / `empty_ack`.
- `ok:true` means the runtime accepted it, not that the host received it.

## 12. Limits (enforced by the runtime)

| Item | Limit |
| --- | --- |
| Whole control message | 16 KiB (both directions; excluding events with bulk payloads) |
| Rate | 400 msg/s, burst 200 |
| Held keys | 16 |
| Held buttons | 2 |
| Text | 64 code points |
| Pointer move | ±2048 |
| Wheel | ±1200 |
| Storage value | 64 KiB each, 256 KiB total |
| Document | 256 KiB |
| Clipboard | 8 KiB |
| Share | 16 KiB |

- **A payload maximum does not replace the message limit.** The effective limit is the smaller of the two (`spec/02-protocol.md` §4.9).
- `session.ready.limits` values are maxima, not a promise that one message can carry all of them. Read them together with `maxMessageBytes`.
- An over-limit message does not end the session, input or RDP. It returns `message_too_large` or `INVALID_ARGUMENT` + `detail`.
- The reference outbound control-message check is in the 1.0 source (`docs/30` §30.2 WP-C). It is not in the published beta.9 APK, and device verification on v1.0.0 is not recorded.

## 13. Example

```js
W2IN.on('ready', (session) => {
  console.log('spec', session.specVersion, 'protocol', session.protocolVersion);
  console.log('granted', session.permissions);
});

document.querySelector('#enter').addEventListener('click', () => {
  W2IN.key.tap('ENTER');
});

document.querySelector('#ctrl-c').addEventListener('click', () => {
  W2IN.key.chord(['CTRL'], 'C');
});
```

## 14. API summary (arguments, returns, permissions)

Every input API additionally requires a foreground, handshaken, non-stopped session. In the reference implementation, `document` / `clipboard` / `share` also require a real user action.

| API | Arguments | Returns | Permission |
| --- | --- | --- | --- |
| `key.down(code, extended?)` | Scan code (number/name), extended bit | `Ack` | `input.keyboard` |
| `key.up(code, extended?)` | Same | `Ack` | `input.keyboard` |
| `key.tap(code, extended?)` | Same | `Ack` | `input.keyboard` |
| `key.chord(modifiers, code)` | Modifier array, key | `Ack` | `input.keyboard` |
| `text(value)` | String (max 64 code points) | `Ack` | `input.text` |
| `pointer.move(dx, dy)` | Integers (±2048) | `Ack` | `input.pointer` |
| `pointer.button(button, down)` | `"left"`/`"right"`, boolean | `Ack` | `input.pointer` |
| `pointer.click(button)` | `"left"`/`"right"` | `Ack` | `input.pointer` |
| `pointer.scroll(dx, dy)` / `pointer.wheel` | Integers (±1200) | `Ack` | `input.scroll` |
| `displayTouch(enabled)` | Boolean | `Ack` | `input.display-touch` |
| `releaseAll()` | — | `Ack` | None |
| `disconnect()` | — | `Ack` | `session.disconnect` |
| `storage.get(key)` | `^[A-Za-z0-9._-]{1,64}$` | `Promise<string \| null>` | `storage.private` |
| `storage.set(key, value)` | Same, string | `Promise<true>` | `storage.private` |
| `document.open(options?)` | `{mimeTypes?, timeoutMs?}` | `Promise<DocumentResultEvent>` | `storage.document` |
| `document.save(text, options?)` | String, `{suggestedName?, mimeType?, timeoutMs?}` | `Promise<DocumentResultEvent>` | `storage.document` |
| `haptic.play(effect)` | `tick`/`tap`/`long-press`/`confirm`/`reject` | `Ack` | `feedback.haptic` |
| `clipboard.write(text)` | String (max 8 KiB) | `Ack` | `clipboard.write` |
| `share.text(text, subject?)` | String, subject | `Ack` | `system.share` |
| `whenReady()` | — | `Promise<SessionReady>` | None |
| `hasPermission(id)` | Permission ID | `boolean` | None |
| `isExtended(code)` | Scan code | `boolean` | None |
| `on(type, cb)` / `off(type, cb?)` | Event name, function | `W2IN` | None |

## Read next

- [Input development](Input-Development-EN)
- [Examples](Input-Examples-EN)
- [Session protocol](Protocol-EN)
