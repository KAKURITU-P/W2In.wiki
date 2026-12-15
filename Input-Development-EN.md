# Input development

**English** | [日本語](Input-Development)

> **Scope**: Developer guide. W2IN 1.0 (adopted 2026-12-15) / package 0.1 / protocol v1. Normative: `spec/01-overview.md`, `spec/02-protocol.md`, `spec/07-web-environment.md`. Reference: `docs/17-input-developer-guide.md`. Reference commit `e1abd50`.
> **Legend**: MUST / SHOULD / MAY are specification requirements. "Reference implementation" means W2IN Box behaviour.

## 1. What an Input is

An Input is a `.w2in` package containing:

- `manifest.json`
- The HTML referenced by `manifest.entry`
- Optional CSS, JavaScript, images, fonts
- An optional `META-INF/publisher.json` + `publisher.sig` signature

Inputs run in a restricted HTML execution environment. They cannot access raw RDP, Android input injection, the whole filesystem, arbitrary network sockets, another package's storage, or RDP credentials.

## 2. Project layout

```
my-input/
├── manifest.json
└── content/
    ├── index.html
    ├── app.js
    └── style.css
```

`content/` is a convention, not a requirement. The entry is an `.html` file at a safe relative path inside the package.

## 3. HTML basics

```html
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
  <title>My Input</title>
  <link rel="stylesheet" href="style.css">
  <script src="/__w2in/sdk.js"></script>
</head>
<body>
  <main id="app">
    <button id="key-a" type="button">A</button>
    <div id="pad" class="pad">Trackpad</div>
  </main>
  <script src="app.js"></script>
</body>
</html>
```

- `/__w2in/sdk.js` is a reserved path served by the runtime. Do not bundle the SDK in the package.
- To work without the SDK, remove that line and use `W2INNative.post()` directly (below).
- `viewport-fit=cover` plus CSS `env(safe-area-inset-*)` handles notches and system bars.
- Native `alert` / `confirm` / `prompt` can impersonate trusted UI, so a runtime SHOULD reject them. Use HTML `<dialog>` and CSS popups (a runtime MUST support `<dialog>`).

## 4. Using the SDK

The SDK exposes `window.W2IN`.

```js
W2IN.whenReady().then((session) => {
  console.log(session.package.name, session.permissions);
});

W2IN.on('error', (error) => {
  console.warn(error.code, error.detail);
});

document.querySelector('#key-a').addEventListener('click', () => {
  W2IN.key.tap('A');
});
```

- The SDK is a convenience wrapper and **does not enforce permissions**. Enforcement is the runtime's job.
- SDK APIs exist even without permission. Check the ack on every call.
- The full API list is in the [SDK reference](SDK-Reference-EN).

## 5. Implementing without the SDK

The specification is the message protocol; the SDK is optional. You can write your own client if you:

- Send `client.hello` before any input.
- Use one JSON object per message, UTF-8, at most 16 KiB.
- Check acks and do not ignore errors.
- Release every key/button you press.
- Leave permission, session and range enforcement to the runtime (client checks are advisory).

Minimal example:

```js
(() => {
  'use strict';

  function post(message) {
    message.v = 1;
    if (!window.W2INNative || typeof window.W2INNative.post !== 'function') {
      return { ok: false, error: { code: 'bridge_unavailable' } };
    }
    return JSON.parse(window.W2INNative.post(JSON.stringify(message)));
  }

  // After a successful hello, the runtime delivers session.ready asynchronously.
  const hello = post({ type: 'client.hello', protocolVersion: 1, capabilities: ['text.unicode'] });
  if (!hello.ok) console.warn('hello failed', hello.error);

  const down = post({ type: 'key.down', code: 30 });   // A
  if (down.ok) {
    post({ type: 'key.up', code: 30 });
  }
})();
```

`W2INNative` is the bridge provided by the execution environment. It does not exist in a normal browser.

> **Receiving events**: Runtime → client events are delivered to the page by the `W2INNative` implementation. In the reference implementation the SDK handles them in `W2IN._native(raw)`. A custom client must implement its own receiving port (bridge or `postMessage`). See [Protocol](Protocol-EN) for the exact shapes.

## 6. Minimize permissions

- Declare only what you use.
- Make `required` the essential features and `optional` the extras.
- Give a specific `reason` for each permission (SHOULD).
- Degrade gracefully when a permission is denied.
- `input.*` includes the possibility of automation. Do not hide macros or auto-input.
- Do not store secrets in `storage.private`.

## 7. Handling errors

An ack looks like:

```json
{ "ok": true }
```

```json
{ "ok": false, "error": { "code": "PERMISSION_DENIED", "permission": "input.keyboard", "message": "..." } }
```

- `ok:true` means the runtime accepted it, not that the host received it.
- `PERMISSION_DENIED` / `PERMISSION_REVOKED` do not end the session. Keep the UI running.
- `NOT_CONNECTED` means the host is not connected.
- `NOT_ACTIVE` means background, stopped, or no handshake.
- For `INVALID_ARGUMENT`, read `detail` (e.g. `invalid_scancode`, `input_limit`, `text_unsupported`).
- Subscribe to the asynchronous `error` event too.
- Do not retry a rejected operation in a tight loop (rate limits).

## 8. Modifiers and held input

- Press and release modifiers explicitly. The runtime does not synthesize flags.
- `W2IN.key.chord(['SHIFT'], 'A')` presses modifiers, taps A, then releases modifiers.
- For held buttons, always release on `pointerup`, `pointercancel`, `blur` and `visibilitychange`.
- The `input.released` event tells you when the runtime released input.
- The SDK calls `releaseAll()` on window `blur`.

See [Examples](Input-Examples-EN).

## 9. Responsive design

- Lay out in CSS px. Do not assume physical pixels.
- Use `insetsCss` / `env(safe-area-inset-*)`.
- Subscribe to `viewport.changed` for rotation, split-screen and IME changes.
- Do not hardcode LG WING dimensions or the Box header height.
- Ratios such as 27:31 are host-screen examples, not required Input sizes.
- Work on small and landscape viewports.
- Keep touch targets large (about 44 CSS px is a useful minimum).

## 10. Security rules for Input authors

- Do not expect raw Android APIs, Intents, sockets or filesystem access.
- Do not try to escape the WebView or the package origin.
- Do not use another package's ID to inherit its storage.
- Treat `publisher` and `developer` as claims, not authentication.
- The host treats all package content as untrusted.
- Keep presets small and validate imported JSON before applying it.
- Do not spam host APIs with timers.
- Do not store RDP credentials, tokens or cookies.

## 11. Repository-independent development

An Input project does not need the W2IN Android source. You can use:

- `sdk/w2in-sdk.js` and `sdk/w2in-sdk.d.ts`
- `schemas/manifest.schema.json` and `schemas/protocol.schema.json`
- `tools` build / inspect (Gradle)
- `packages/minimal/` as a template
- `spec/01-overview.md` and `spec/02-protocol.md`

Official VN/FX development is maintained in [W2In-Pads](https://github.com/KAKURITU-P/W2In-Pads). Official Inputs get no runtime privilege and use the same public specification as third-party Inputs.

## 12. Claiming conformance

Claim only what you implement:

- "W2IN 1.0 package, protocol 1, keyboard and pointer"
- "Supports W2IN packages but not `input.display-touch`"
- If you use only 0.1 features, declaring `specVersion` 0.1 and protocol 1 aims for both 0.1 and 1.x runtimes (1.x accepts 0.1 packages at the format/compatibility level).

For the normative rules, see [Specification overview](Specification-Overview-EN) and [Protocol](Protocol-EN).

## Read next

- [SDK reference](SDK-Reference-EN)
- [Examples](Input-Examples-EN)
- [Build, sign and debug](Build-Sign-Debug-EN)
- [Develop without Android tooling](No-Android-Toolchain-EN)
