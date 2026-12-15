# SDK reference

**English** | [日本語](SDK-Reference)

> **Scope**: API reference for the official SDK (`sdk/w2in-sdk.js` 0.1). The SDK is **optional**; the specification is the [protocol](Protocol-EN). Reference commit `e985a50`.
> **Note**: The SDK does not enforce permissions. The runtime enforces every limit.

## 1. Loading

```html
<script src="/__w2in/sdk.js"></script>
```

- `/__w2in/sdk.js` is a reserved path served by the runtime. Do not bundle the SDK in your package.
- Some SDK source comments and `.d.ts` text say the SDK is served at `https://w2in.local/__w2in/sdk.js`, but the actual package origin is `https://p-<hash>.w2in.local`, and the developer guide uses the relative `/__w2in/sdk.js`. **Use the relative path.**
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
| `W2IN.heldModifiers` | `number[]` | Modifier keys the SDK is tracking as held |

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
| `capabilities` | `string[]` | Capability list (**not declared in `.d.ts`**; see below) |
| `released` | `InputReleasedEvent` | Bulk release |
| `storage` | `StorageValueEvent \| StorageAckEvent` | Storage responses |
| `document` | `DocumentResultEvent` | Document operation result |
| `error` | `W2inErrorEvent` | Rejection or failure |
| `pong` | `PongEvent` | `ping` response |
| `*` | `(type, payload)` | Every event |

> **Note**: The `capabilities` event is emitted by the SDK implementation (`_native` / `on`), but is not declared in `W2inEvents` in `w2in-sdk.d.ts` 0.1. Check the source before relying on it as a public event. It is documented here as SDK implementation behaviour.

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
- Cancellation and errors reject. Check `cancelled`.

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

| Item | Value |
| --- | --- |
| One message | 16 KiB |
| Rate | 400 msg/s, burst 200 |
| Held keys | 16 |
| Held buttons | 2 |
| Text | 64 code points |
| Pointer move | ±2048 |
| Wheel | ±1200 |
| Storage value | 64 KiB each, 256 KiB total |
| Document | 256 KiB |

`session.ready.limits` carries runtime values (implementations may add fields).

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
| `pointer.move(dx, dy)` | Integers (?2048) | `Ack` | `input.pointer` |
| `pointer.button(button, down)` | `"left"`/`"right"`, boolean | `Ack` | `input.pointer` |
| `pointer.click(button)` | `"left"`/`"right"` | `Ack` | `input.pointer` |
| `pointer.scroll(dx, dy)` / `pointer.wheel` | Integers (?1200) | `Ack` | `input.scroll` |
| `displayTouch(enabled)` | Boolean | `Ack` | `input.display-touch` |
| `releaseAll()` | ? | `Ack` | None |
| `disconnect()` | ? | `Ack` | `session.disconnect` |
| `storage.get(key)` | `^[A-Za-z0-9._-]{1,64}$` | `Promise<string \| null>` | `storage.private` |
| `storage.set(key, value)` | Same, string | `Promise<true>` | `storage.private` |
| `document.open(options?)` | `{mimeTypes?, timeoutMs?}` | `Promise<DocumentResultEvent>` | `storage.document` |
| `document.save(text, options?)` | String, `{suggestedName?, mimeType?, timeoutMs?}` | `Promise<DocumentResultEvent>` | `storage.document` |
| `haptic.play(effect)` | `tick`/`tap`/`long-press`/`confirm`/`reject` | `Ack` | `feedback.haptic` |
| `clipboard.write(text)` | String (max 8 KiB) | `Ack` | `clipboard.write` |
| `share.text(text, subject?)` | String, subject | `Ack` | `system.share` |
| `whenReady()` | ? | `Promise<SessionReady>` | None |
| `hasPermission(id)` | Permission ID | `boolean` | None |
| `isExtended(code)` | Scan code | `boolean` | None |
| `on(type, cb)` / `off(type, cb?)` | Event name, function | `W2IN` | None |

## Read next

- [Input development](Input-Development-EN)
- [Examples](Input-Examples-EN)
- [Session protocol](Protocol-EN)
