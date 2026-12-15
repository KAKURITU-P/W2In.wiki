# Your first Input

**English** | [日本語](First-Input)

> **Scope**: Tutorial. Based on W2IN 1.0 (adopted 2026-12-15) / package 0.1 / protocol v1, commit `e1abd50`.
> The code on this page was checked against the SDK (`sdk/w2in-sdk.js`) and the manifest schema. See [Build, sign and debug](Build-Sign-Debug-EN) for how it was checked.
> This tutorial uses package `specVersion` 0.1 and `protocolVersion` 1. A W2IN 1.x runtime accepts 0.1 packages at the format/compatibility level. The reference implementation is W2IN Box v1.0.0.

## 0. What you will build

A small Input with keyboard `A`, `Shift+A`, a trackpad (one finger moves and taps, two fingers scroll), a click button, and simple save/load.

```
hello-input/
├── manifest.json
└── content/
    ├── index.html
    ├── style.css
    └── app.js
```

**What you need**

- A text editor.
- A W2IN runtime. The reference implementation is **W2IN Box** for Android ([W2IN Box](W2IN-Box-EN)).
- A ZIP tool (on Windows, PowerShell's `Compress-Archive`).
- **No Android SDK is needed.** Gradle is also not needed for the manual packaging route in this tutorial ([Develop without Android tooling](No-Android-Toolchain-EN)).
- JDK 17 and Gradle are needed only if you want signing or `inspect`.

## 1. Create manifest.json

`hello-input/manifest.json`:

```json
{
  "specVersion": "0.1",
  "id": "com.example.hello",
  "name": "Hello W2IN",
  "version": "0.1.0",
  "entry": "content/index.html",
  "description": "A small first Input: keys, trackpad, click and storage.",
  "publisher": { "id": "com.example", "name": "Example" },
  "developer": { "name": "Example", "contact": "dev@example.invalid" },
  "permissions": {
    "required": [
      { "id": "input.keyboard", "reason": "Send A and Shift+A." },
      { "id": "input.pointer", "reason": "Trackpad movement and clicks." },
      { "id": "input.scroll", "reason": "Two-finger scrolling." }
    ],
    "optional": [
      { "id": "storage.private", "reason": "Remember a short note." }
    ]
  },
  "protocol": { "min": 1, "max": 1 }
}
```

Notes:

- `id` must match `^[a-z][a-z0-9]*([._-][a-z0-9]+)*$` and be 3–64 characters.
- `version` is SemVer (`0.1.0`).
- `entry` is a safe relative path inside the package and must be `.html`.
- `integrity` may be omitted. If it is omitted, installation requires **explicit user approval**.
- Keep permissions minimal. Here the three permissions actually used are required, and storage is optional.

## 2. Create index.html

`hello-input/content/index.html`:

```html
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
  <title>Hello W2IN</title>
  <link rel="stylesheet" href="style.css">
  <!-- The runtime serves the SDK. Do not bundle it in the package. -->
  <script src="/__w2in/sdk.js"></script>
</head>
<body>
  <header>
    <strong>Hello W2IN</strong>
    <span id="transport" class="pill">transport: --</span>
  </header>

  <main>
    <section class="card">
      <h2>Keyboard</h2>
      <div class="row">
        <button id="send-a" type="button">A</button>
        <button id="send-shift-a" type="button">Shift + A</button>
      </div>
    </section>

    <section class="card">
      <h2>Trackpad</h2>
      <div id="pad" class="pad">1 finger: move / tap<br>2 fingers: scroll</div>
      <div class="row">
        <button id="click" type="button">Left click</button>
      </div>
    </section>

    <section class="card">
      <h2>Private storage</h2>
      <div class="row">
        <button id="save" type="button">Save time</button>
        <button id="load" type="button">Load</button>
      </div>
    </section>
  </main>

  <output id="log" class="log" aria-live="polite"></output>
  <script src="app.js"></script>
</body>
</html>
```

`/__w2in/sdk.js` is a reserved path served by the runtime. To write an Input without the SDK, remove that `<script>` and pass JSON directly to `W2INNative.post()` ([Implementing without the SDK](Input-Development-EN#5-implementing-without-the-sdk)).

## 3. Create style.css

`hello-input/content/style.css`:

```css
:root {
  color-scheme: dark light;
  --bg: #101418;
  --card: #1b2229;
  --text: #e8edf2;
  --accent: #7cc4ff;
}

* { box-sizing: border-box; }

html, body {
  margin: 0;
  height: 100%;
  background: var(--bg);
  color: var(--text);
  font-family: system-ui, sans-serif;
}

body {
  display: flex;
  flex-direction: column;
  gap: 8px;
  padding: calc(8px + env(safe-area-inset-top))
           calc(8px + env(safe-area-inset-right))
           calc(8px + env(safe-area-inset-bottom))
           calc(8px + env(safe-area-inset-left));
}

header { display: flex; align-items: center; gap: 8px; }
main { flex: 1; display: grid; gap: 8px; align-content: start; }

.card {
  background: var(--card);
  border-radius: 10px;
  padding: 10px;
}
.card h2 { margin: 0 0 8px; font-size: 14px; font-weight: 600; }

.row { display: flex; flex-wrap: wrap; gap: 8px; }

button {
  min-height: 44px;
  min-width: 64px;
  padding: 0 14px;
  border: 1px solid #33414d;
  border-radius: 8px;
  background: #232d36;
  color: var(--text);
  font: inherit;
}
button:active { border-color: var(--accent); }

.pad {
  height: 140px;
  display: grid;
  place-items: center;
  text-align: center;
  border: 1px dashed #3b4a57;
  border-radius: 8px;
  touch-action: none;
  user-select: none;
}

.pill { margin-left: auto; font-size: 12px; opacity: .8; }

.log {
  max-height: 96px;
  overflow: auto;
  font: 12px/1.4 ui-monospace, monospace;
  white-space: pre-wrap;
  opacity: .85;
}
```

`touch-action: none` and `user-select: none` matter for receiving stable pointer events on the trackpad.

## 4. Create app.js

`hello-input/content/app.js`:

```js
(() => {
  'use strict';

  const logEl = document.getElementById('log');
  const transportEl = document.getElementById('transport');

  function log(message) {
    logEl.textContent = message + '\n' + logEl.textContent;
  }

  function report(label, ack) {
    if (ack && ack.ok) {
      log(label + ': ok');
    } else {
      const error = ack && ack.error;
      log(label + ': ' + (error ? error.code + (error.detail ? ' / ' + error.detail : '') : 'failed'));
    }
  }

  // --- Session -----------------------------------------------------------
  W2IN.whenReady().then((session) => {
    log('ready: ' + session.package.name + ' ' + session.package.version);
    transportEl.textContent = 'transport: ' + session.transport.state;
  }).catch((error) => log('ready failed: ' + error.message));

  W2IN.on('transport', (event) => {
    transportEl.textContent = 'transport: ' + event.state;
  });
  W2IN.on('permissions', (event) => {
    log('permissions: ' + event.permissions.join(', '));
  });
  W2IN.on('released', (event) => {
    log('released: ' + event.count + ' (sent ' + event.sent + ')');
  });
  W2IN.on('error', (error) => {
    log('error: ' + error.code + (error.detail ? ' / ' + error.detail : ''));
  });

  // --- Keyboard ----------------------------------------------------------
  document.getElementById('send-a').addEventListener('click', () => {
    report('A', W2IN.key.tap('A'));
  });

  document.getElementById('send-shift-a').addEventListener('click', () => {
    // chord presses the modifiers, taps the key, then releases modifiers in reverse.
    report('Shift+A', W2IN.key.chord(['SHIFT'], 'A'));
  });

  // --- Trackpad ----------------------------------------------------------
  const pad = document.getElementById('pad');
  const pointers = new Map();
  let travel = 0;
  let multi = false;

  pad.addEventListener('pointerdown', (event) => {
    pad.setPointerCapture(event.pointerId);
    pointers.set(event.pointerId, { x: event.clientX, y: event.clientY });
    if (pointers.size === 1) {
      travel = 0;
      multi = false;
    } else {
      multi = true;
    }
  });

  pad.addEventListener('pointermove', (event) => {
    const previous = pointers.get(event.pointerId);
    if (!previous) return;

    const dx = event.clientX - previous.x;
    const dy = event.clientY - previous.y;
    previous.x = event.clientX;
    previous.y = event.clientY;

    if (pointers.size === 1) {
      travel += Math.abs(dx) + Math.abs(dy);
      // W2IN pointer units. Do not compensate for host sensitivity here.
      W2IN.pointer.move(dx, dy);
    } else if (pointers.size === 2) {
      W2IN.pointer.scroll(0, dy);
    }
  });

  function endPointer(event) {
    if (!pointers.has(event.pointerId)) return;
    pointers.delete(event.pointerId);
    if (pointers.size === 0 && !multi && travel < 8) {
      report('tap', W2IN.pointer.click('left'));
    }
  }

  pad.addEventListener('pointerup', endPointer);
  pad.addEventListener('pointercancel', endPointer);

  document.getElementById('click').addEventListener('click', () => {
    report('click', W2IN.pointer.click('left'));
  });

  // --- Storage -----------------------------------------------------------
  document.getElementById('save').addEventListener('click', async () => {
    try {
      await W2IN.storage.set('last-seen', new Date().toISOString());
      log('saved');
    } catch (error) {
      log('save failed: ' + error.message);
    }
  });

  document.getElementById('load').addEventListener('click', async () => {
    try {
      log('loaded: ' + (await W2IN.storage.get('last-seen')));
    } catch (error) {
      log('load failed: ' + error.message);
    }
  });
})();
```

The SDK APIs used here are `whenReady`, `on`, `key.tap`, `key.chord`, `pointer.move`, `pointer.scroll`, `pointer.click`, `storage.get` and `storage.set`. All are documented in the [SDK reference](SDK-Reference-EN).

> **Held input**: The SDK calls `releaseAll()` on window `blur`. The runtime also releases held input on session end, permission revocation and page transitions. If your Input keeps a button held, always send the matching up on `pointerup`, `pointercancel` and `visibilitychange` ([Managing held input](Input-Examples-EN#3-managing-held-input)).

## 5. Package it (without Gradle or Android SDK)

In PowerShell, ZIP the **contents** of `hello-input`. Do not include the parent folder.

```powershell
cd hello-input
Compress-Archive -Path .\manifest.json, .\content -DestinationPath ..\hello-input.zip -Force
Move-Item ..\hello-input.zip ..\hello-input.w2in -Force
```

Check the entries:

```powershell
Add-Type -AssemblyName System.IO.Compression.FileSystem
[System.IO.Compression.ZipFile]::OpenRead((Resolve-Path ..\hello-input.w2in)).Entries |
  Select-Object FullName, Length
```

Expected:

```
manifest.json
content/index.html
content/style.css
content/app.js
```

If you see `hello-input/manifest.json`, the parent folder is inside the ZIP. The runtime will reject it because `manifest.json` is not at the root.

## 6. Import into W2IN Box

1. Launch **W2IN Box**.
2. Open the management screen (Android Back in the reference implementation; with no Input active, management opens).
3. Choose **Import .w2in** and select `hello-input.w2in`.
4. Review the consent screen:
   - package name / ID / version
   - developer claims (marked as unverified)
   - required / optional permissions and reasons
   - the package SHA-256 and whether it is signed
   - the remote-input and automation risk warning
5. Approve the three required permissions, and `storage.private` if you want save/load.
6. Start the Input. Connect the host (for example WingRDP Display) before sending input.

**Expected result**

- The header shows `transport: connected` while the host is connected.
- Pressing `A` delivers key A to the host.
- One-finger movement moves the pointer; a short tap sends a left click.
- Two fingers scroll.
- Save / Load round-trips through `storage.private`.

## 7. If it fails

| Symptom | Check |
| --- | --- |
| Rejected on import | `manifest.json` at the ZIP root; `entry` file exists; no `..` or absolute paths |
| `PERMISSION_NOT_DECLARED` | Did the manifest declare the permission? |
| `PERMISSION_DENIED` | Was it approved on the consent screen? |
| `NOT_CONNECTED` | Is the host (Display) connected? |
| `NOT_ACTIVE` | Is the session in the foreground and past the handshake? |
| SDK does not load | Are you using `/__w2in/sdk.js`? Are you opening the page as `file://`? |
| Keys stay pressed | Disconnect the host; check `releaseAll()` or reconnect behaviour |

See [Troubleshooting](Troubleshooting-EN) for more.

## 8. Next steps

- [Input development](Input-Development-EN) — minimize permissions, handle errors
- [SDK reference](SDK-Reference-EN) — every API
- [Examples](Input-Examples-EN) — held input, responsive layout, trackpad
- [Build, sign and debug](Build-Sign-Debug-EN) — add integrity and a signature
