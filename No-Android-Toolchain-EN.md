# Develop without Android tooling

**English** | [日本語](No-Android-Toolchain)

> **Scope**: Practical guide. **Authoring** and **packaging** an Input do not require an Android build environment. Running it does require a W2IN runtime. Reference commit `e1abd50`.

## 1. Bottom line

| Task | Minimum requirement | Android SDK | Gradle |
| --- | --- | --- | --- |
| Write HTML/CSS/JS | An editor | No | No |
| Create `.w2in` (ZIP) | A ZIP tool | No | No |
| Validate a manifest | Python + `jsonschema` (optional) | No | No |
| Try the UI in a browser | A browser (mock bridge) | No | No |
| Actually send input | A W2IN runtime (e.g. W2IN Box) | No (just install the APK) | No |
| Add integrity / signature | JDK 17 + the repository `tools` (Gradle) | Depends on repository setup | **Yes** |
| Build W2IN Box yourself | JDK 17, Android SDK 34, Gradle 8.7 | **Yes** | **Yes** |

In short, an **Input author** can start without the Android SDK or Gradle. The Android toolchain is only needed to build W2IN Box itself.

## 2. Working folder

```
my-input/
├── manifest.json
└── content/
    ├── index.html
    ├── app.js
    └── style.css
```

`content/` is a convention, not a required directory name ([Package format](Package-Format-EN)).

## 3. Write the manifest

A minimal example:

```json
{
  "specVersion": "0.1",
  "id": "com.example.myinput",
  "name": "My Input",
  "version": "0.1.0",
  "entry": "content/index.html",
  "description": "What this Input does.",
  "permissions": {
    "required": [{ "id": "input.keyboard", "reason": "Main keys." }]
  },
  "protocol": { "min": 1, "max": 1 }
}
```

- If you **omit** `integrity`, installation requires explicit approval (`MAY`: an unsigned, integrity-less package can be installed with user approval).
- If you include `integrity`, it must list **every** file except `manifest.json` and `META-INF/`, exactly once, with correct SHA-256 values. That is easy to get wrong by hand, so use the tooling or a script.

## 4. Create the ZIP

### PowerShell

```powershell
cd my-input
Compress-Archive -Path .\manifest.json, .\content -DestinationPath ..\my-input.zip -Force
Move-Item ..\my-input.zip ..\my-input.w2in -Force
```

### Python (standard library only)

```python
from pathlib import Path
from zipfile import ZIP_DEFLATED, ZipFile

root = Path("my-input")
out = Path("my-input.w2in")
with ZipFile(out, "w", ZIP_DEFLATED) as zf:
    for path in sorted(root.rglob("*")):
        if path.is_file():
            zf.write(path, path.relative_to(root).as_posix())
print(out.resolve())
```

`manifest.json` must be at the **root** of the ZIP. Do not include the parent folder.

## 5. Validate the manifest and messages

You can use the repository schemas (no Android needed).

```powershell
python -c "import json, jsonschema; s=json.load(open('schemas/manifest.schema.json', encoding='utf-8')); m=json.load(open('my-input/manifest.json', encoding='utf-8')); jsonschema.validate(m, s); print('manifest OK')"
```

`schemas/` lives in the W2IN repository. If `jsonschema` is not installed, install it with your Python environment's package manager (for example `python -m pip install jsonschema`).

Validating a protocol message:

```powershell
python -c "import json, jsonschema; s=json.load(open('schemas/protocol.schema.json', encoding='utf-8')); m={'v':1,'type':'key.down','code':30}; jsonschema.validate(m, s); print('message OK')"
```

## 6. Try the UI in a browser (mock)

Without `W2INNative.post()`, the W2IN SDK logs a message and stops. To check the UI locally, load a **test-only** mock before the page. Do not ship it in the package.

`mock.js`:

```js
// Test-only mock. Do not ship this in a .w2in package.
(() => {
  const sent = [];
  window.__sent = sent;

  window.W2INNative = {
    log: (message) => console.log('[W2IN]', message),
    post: (json) => {
      const message = JSON.parse(json);
      sent.push(message);

      // Minimal asynchronous runtime events for local UI testing.
      if (message.type === 'client.hello') {
        setTimeout(() => {
          window.W2IN._native(JSON.stringify({
            v: 1,
            type: 'session.ready',
            sessionId: '00000000-0000-4000-8000-000000000000',
            protocolVersion: 1,
            specVersion: '0.1',
            package: {
              id: 'com.example.myinput', name: 'My Input', version: '0.1.0',
              publisherId: null, publisherName: null,
              manifestSha256: '0'.repeat(64), packageSha256: '0'.repeat(64),
              signatureVerified: false, signerKeyId: null
            },
            transport: { kind: 'mock', state: 'connected' },
            capabilities: ['input.keyboard', 'input.pointer', 'input.scroll', 'input.text'],
            permissions: ['input.keyboard', 'input.pointer', 'input.scroll', 'input.text'],
            requestedPermissions: ['input.keyboard', 'input.pointer', 'input.scroll', 'input.text'],
            requiredPermissions: ['input.keyboard'],
            optionalPermissions: [],
            permissionDetails: [],
            viewport: {
              widthCss: window.innerWidth, heightCss: window.innerHeight,
              devicePixelRatio: window.devicePixelRatio || 1, densityDpi: 160,
              orientation: 'portrait', displayId: 0,
              insetsCss: { top: 0, right: 0, bottom: 0, left: 0 }
            },
            limits: { maxMessageBytes: 16384, maxHeldKeys: 16, maxTextCodePoints: 64, maxDelta: 2048, maxWheel: 1200, maxStorageValue: 65536 }
          }));
        }, 0);
      }

      if (message.type === 'storage.set') {
        localStorage.setItem('mock:' + message.key, message.value);
        setTimeout(() => window.W2IN._native(JSON.stringify({
          v: 1, type: 'storage.ack', requestId: message.requestId, ok: true, key: message.key
        })), 0);
      }

      if (message.type === 'storage.get') {
        const value = localStorage.getItem('mock:' + message.key);
        setTimeout(() => window.W2IN._native(JSON.stringify({
          v: 1, type: 'storage.value', requestId: message.requestId, key: message.key, value
        })), 0);
      }

      return JSON.stringify({ ok: true });
    }
  };
})();
```

Load it before the SDK in `index.html`:

```html
<script src="mock.js"></script>
<script src="/__w2in/sdk.js"></script>
```

`/__w2in/sdk.js` is the runtime-served path. Locally, place `sdk/w2in-sdk.js` at that path or use:

```html
<script src="../sdk/w2in-sdk.js"></script>
```

`mock.js` implements `W2INNative.post` for testing and delivers events through the SDK's internal receiving port, `W2IN._native`. `_native` is not a public API. The mock does **not** enforce permissions, sessions, the ledger or limits. Always verify against a real W2IN runtime.

## 7. Adding integrity or a signature

The repository `tools` are Gradle tasks.

```powershell
.\gradlew.bat :tools:run --args="keygen tools/keys com.example.myinput"
.\gradlew.bat :tools:run --args="build my-input dist/my-input.w2in --key tools/keys/com.example.myinput.private --key-id com.example.myinput"
.\gradlew.bat :tools:run --args="inspect dist/my-input.w2in"
```

- The private key is written to `tools/keys/<keyId>.private` and the public key to `<keyId>.public`. **Never commit the private key.**
- `build` recomputes and overwrites `integrity`, and when a key is given, signs the manifest bytes with Ed25519.
- This route uses JDK 17 and Gradle. Whether the Android SDK is needed depends on the repository setup; this task does not build the Android modules.

## 8. Run it

1. Get a W2IN runtime. The reference implementation is W2IN Box (APK).
2. Import the `.w2in`.
3. Review and approve permissions.
4. Connect the host and send input.

See [W2IN Box](W2IN-Box-EN) for installation.

## 9. What you cannot do (an honest boundary)

- You cannot **build the W2IN Box APK** without the Android SDK.
- Debug-only hooks such as `grant_all` / `eval_js` are available only in a debug build you compile yourself. Release builds have no such path.
- A browser mock does not reproduce WebView behaviour, CSP or origin isolation.
- Creating a signed package by hand requires signing the exact manifest bytes. Prefer the official tool.

## Read next

- [Your first Input](First-Input-EN)
- [Input development](Input-Development-EN)
- [Build, sign and debug](Build-Sign-Debug-EN)
