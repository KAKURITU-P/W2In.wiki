# Build, sign and debug

**English** | [日本語](Build-Sign-Debug)

> **Scope**: Developer guide. W2IN 1.0 (adopted 2026-12-15). Normative: `spec/03-package-format.md` §5.7. Reference: `docs/17-input-developer-guide.md` §17.10–17.12, `docs/13-release-signing.md`. Reference commit `e1abd50`.
> **Legend**: MUST / SHOULD / MAY are specification requirements. "Reference implementation" means W2IN Box behaviour.

## 1. Prerequisites

| Goal | Requirement |
| --- | --- |
| Write HTML/CSS/JS | An editor |
| ZIP manually | A ZIP tool |
| Add integrity / signature | JDK 17, Gradle wrapper (in the repo) |
| Validate manifests / messages | Python + `jsonschema` (optional) |
| Build W2IN Box | JDK 17, Android SDK 34, Gradle 8.7 |
| Try it on a device | W2IN Box or another W2IN runtime |

No Android SDK is needed just to author a `.w2in` ([Develop without Android tooling](No-Android-Toolchain-EN)).

## 2. Create a key

```powershell
.\gradlew.bat :tools:run --args="keygen tools/keys com.example.hello"
```

Output:

```
keyId:     com.example.hello
private:   ...\tools\keys\com.example.hello.private
public:    ...\tools\keys\com.example.hello.public
publicKey: <base64>
```

- The private key is Base64 of a 32-byte seed.
- `tools/keys/*.private` is git-ignored. **Never commit it.**
- Share the public key or fingerprint only through a channel users can verify.
- Losing the key means you cannot update under the same trust identity.

## 3. Build the package

```powershell
.\gradlew.bat :tools:run --args="build hello-input dist/hello-input.w2in --key tools/keys/com.example.hello.private --key-id com.example.hello"
```

`build`:

1. Reads `manifest.json` and walks content files.
2. Computes SHA-256 for every file and overwrites `integrity`.
3. If a key is given, signs the manifest bytes with Ed25519 and adds `META-INF/publisher.json` and `publisher.sig`.
4. Writes stable JSON with keys sorted.
5. Sorts ZIP entries by path and fixes timestamps at 1980-01-01.
6. Self-validates with `PackageReader` before writing.

The same input and key produce identical bytes.

Without a key:

```powershell
.\gradlew.bat :tools:run --args="build hello-input dist/hello-input.w2in"
```

This adds integrity but no signature.

## 4. Inspect it

```powershell
.\gradlew.bat :tools:run --args="inspect dist/hello-input.w2in"
```

It prints id, name, version, spec, protocol, entry, permissions, publisher, manifest SHA-256, signature presence/verification/keyId, and each file's size.

## 5. Without Gradle

```powershell
cd hello-input
Compress-Archive -Path .\manifest.json, .\content -DestinationPath ..\hello-input.zip -Force
Move-Item ..\hello-input.zip ..\hello-input.w2in -Force
```

- Omit `integrity` and the package can be installed unsigned and integrity-less with explicit approval.
- If you add `integrity` by hand, list every file's SHA-256 exactly once.
- Keep `manifest.json` at the ZIP root.

## 6. Schema validation

```powershell
python tools/validate_schemas.py
```

Validates the repository's sample manifests, representative messages and preset export (requires `jsonschema`).

Validate only your manifest:

```powershell
python -c "import json, jsonschema; s=json.load(open('schemas/manifest.schema.json', encoding='utf-8')); m=json.load(open('hello-input/manifest.json', encoding='utf-8')); jsonschema.validate(m, s); print('manifest OK')"
```

Repository conformance and boundary checks:

```powershell
python tools\run_conformance.py        # JSON vectors under conformance/
python tools\schema_boundary_check.py  # Schema positive/negative/boundary cases
python tools\check_sdk_surface.py      # SDK events vs .d.ts
python tools\check_docs_links.py       # relative links in documents
.\gradlew.bat :runtime-core:test --console=plain
```

Passing is not a safety certification (`spec/05-conformance.md`).

## 7. Signing and distribution

- Signing is optional (not mandatory at 1.0 either; WOSP §5). If you sign, integrity is mandatory.
- A signature does not prove who you are. Communicate the fingerprint out of band.
- Distribution is up to you; a store is not required.
- File names are free, but `<id>-<version>.w2in` is clear.
- Bump `manifest.version` for every update. Box uses SemVer for update ordering.
- Release notes should state supported spec/protocol, known limits and verification status.
- W2IN Box releases should record `versionName`, `versionCode` and package fingerprints when relevant (`docs/13`).
- Do not modify existing GitHub Releases. If APK content must change, publish a new version.

## 8. Debugging

### W2IN Box developer mode

- Enable **developer mode** in Box settings to see runtime logs, protocol/capability information, package and signer fingerprints, transport state, viewport and security events.
- It is off by default.

### logcat

```powershell
adb logcat -s W2IN:I
```

### Debug-build-only hooks

These exist only in the debug source set. Release builds have no such path.

```powershell
adb shell am start -n dev.w2in.reference/.MainActivity --ez grant_all true --ez selftest true
adb shell am start -n dev.w2in.reference/.MainActivity --ez grant_all true --ez disconnect_test true
adb shell am start -n dev.w2in.reference/.MainActivity --es eval_js "window.runW2inSelfTest()"
```

- `grant_all` is a debug-only hook that makes automated verification reproducible. Release builds have no auto-grant path.
- WebView remote debugging is also debug-only.

### Browser mock

See [Develop without Android tooling](No-Android-Toolchain-EN#6-try-the-ui-in-a-browser-mock). The mock does not enforce permissions, sessions or the ledger.

## 9. Test checklist

From `docs/17-input-developer-guide.md` §17.12:

- [ ] Approve, deny and revoke each required/optional permission.
- [ ] Rotate the device and check `viewport.changed`.
- [ ] Disconnect and reconnect Display; check `transport` events.
- [ ] Hold several keys, leave the Input, and verify they are released.
- [ ] Kill the app while holding input; verify Display has no stuck keys where possible.
- [ ] Import an old preset and export it again.
- [ ] Test document open, cancel, save and permission revocation.
- [ ] Check that the network is blocked (fetch / WebSocket).
- [ ] Check that the package cannot read another package's storage.
- [ ] Test on a small and a landscape viewport.

## 10. Common build errors

| Error | Cause |
| --- | --- |
| `entry is not present in the package` | `entry` does not match a real file |
| `package has no files besides manifest.json` | Empty content |
| `file is too large` | One entry over 8 MiB |
| `too many files` | Close to the entry-count limit |
| Signature does not verify | Manifest edited after build, or wrong key |
| `keyId must match ...` | Invalid characters in `keyId` |
| Import rejects a path | `..`, absolute path, `\`, `:`, NUL, or duplicate |

## 11. Recording verification

Record technical verification in Markdown and state **source-confirmed / measured / unverified** explicitly. This Wiki uses the same distinction on every page.

## Read next

- [Input development](Input-Development-EN)
- [SDK reference](SDK-Reference-EN)
- [W2IN Box](W2IN-Box-EN)
- [Troubleshooting](Troubleshooting-EN)
