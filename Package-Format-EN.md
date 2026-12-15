# .w2in package format

**English** | [日本語](Package-Format)

> **Scope**: Specification explanation. Normative sources: `spec/03-package-format.md` and `schemas/manifest.schema.json`. Reference commit `e1abd50`.
> **Legend**: MUST / SHOULD / MAY are specification requirements. "Reference implementation" means W2IN Box behaviour.

## 1. What a .w2in is

A `.w2in` is a **ZIP**. There is no custom header beyond the extension.

The minimum contents are just two files:

- `manifest.json` (at the root)
- The HTML file referenced by `manifest.entry`

```
sample.w2in
├── manifest.json              (required, at the root)
├── content/
│   ├── index.html             (entry)
│   ├── app.js
│   └── style.css
└── META-INF/                  (optional)
    ├── publisher.json
    └── publisher.sig
```

- `content/` is a **convention** of the reference packages, not a required directory name. The entry and assets may live at any safe relative path.
- `META-INF/` is reserved for signature metadata, `.w2in/` for extracted runtime metadata, and `__w2in/` for the runtime-served SDK. A package must not contain `.w2in/` or `__w2in/`.
- Directory entries are allowed but carry no content.
- Duplicate entries, `..`, absolute paths, `\`, `:`, and NUL in paths are rejected.

## 2. Limits

| Item | Limit |
| --- | --- |
| `.w2in` file size | 8 MiB |
| Total extracted size | 32 MiB |
| Single entry | 8 MiB |
| ZIP entry count | 512 |
| `manifest.json` | 64 KiB |
| Permissions per package | 16 |
| Path length | 180 characters |

These limits mitigate DoS and ZIP bombs. Extraction happens after validation; the reference implementation writes via staging → rename.

## 3. Manifest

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
      { "id": "input.keyboard", "reason": "Send A and Shift+A." }
    ],
    "optional": [
      { "id": "storage.private", "reason": "Remember a short note." }
    ]
  },
  "protocol": { "min": 1, "max": 1 }
}
```

This example validates against `schemas/manifest.schema.json` (`integrity` is optional).

| Field | Required | Rule |
| --- | --- | --- |
| `specVersion` | Yes | `0.1` or `0.1.N`. **This is the package-format version, not the W2IN specification version** (it stays 0.1 at W2IN 1.0) |
| `id` | Yes | `^[a-z][a-z0-9]*([._-][a-z0-9]+)*$`, 3..64 characters |
| `name` | Yes | 1..64 characters, no control characters |
| `version` | Yes | SemVer `X.Y.Z` (`-pre` / `+build` allowed). No leading zeros |
| `entry` | Yes | Safe package-relative `.html` path. Not `META-INF/`, `.w2in/` or `__w2in/` |
| `icon` | No | Package-relative PNG/JPEG. Max 512 KiB, max 1024×1024. Not a reserved path |
| `description` | No | Max 280 characters |
| `publisher` | No | `{id, name}`. **Self-asserted** |
| `developer` | No | `{name, contact, url}`. **Self-asserted** |
| `permissions` | No | Array (legacy, all required) or `{required, optional}` |
| `protocol` | Yes | `min >= 1`, `max >= min`, includes the current protocol |
| `integrity` | No | `algorithm` is `sha256`. When present, all content is verified |

### Unknown fields

`schemas/manifest.schema.json` uses `additionalProperties: true`, and the reference runtime currently ignores unknown properties. However, **0.1 does not guarantee forward compatibility**. Do not depend on future fields.

## 4. Permission declarations

New form:

```json
"permissions": {
  "required": [
    { "id": "input.keyboard", "reason": "Save, load, and skip." }
  ],
  "optional": [
    { "id": "storage.private", "reason": "Save presets." }
  ]
}
```

- `required` and `optional` are distinct.
- Each entry is a string or `{id, reason}`.
- `reason` is at most 280 characters. **SHOULD**, not mandatory.
- The same permission cannot be both required and optional.
- Unknown permissions are rejected.
- A legacy array means "all required, no reasons".
- Core permissions in 0.1: `input.keyboard`, `input.pointer`, `input.scroll`, `input.text`, `storage.private`, `display.info`, `storage.document`, `feedback.haptic`, `clipboard.write`, `system.share`.
- Host extensions: `input.display-touch`, `session.disconnect`.

See [Permissions and host services](Permissions-and-HostServices-EN).

## 5. Integrity (SHA-256) and signature (Ed25519)

Summary (details in [Integrity and signing](Integrity-and-Signing-EN)):

- `integrity` is optional. When present, `integrity.files` lists **every file** except `manifest.json` and `META-INF/`, exactly once. Values are lowercase 64-hex SHA-256, and `entry` must be included.
- A package without integrity can be installed only with explicit user approval (MAY).
- The optional signature is `META-INF/publisher.json` + `META-INF/publisher.sig`. `publisher.sig` is a 64-byte Ed25519 signature over the **exact bytes** of `manifest.json`.
- **A signed package must have integrity.** A manifest-only signature does not protect content files.
- If a signature is present, verification failure is always a rejection (fail closed).
- The public key travels inside the package. A signature therefore proves key identity and manifest integrity, but **not who the publisher is**.

## 6. Icon

`icon` is an optional package-relative path.

- PNG recommended, JPEG allowed. SVG/GIF are rejected in 0.1.
- Square and 256×256 recommended; maximum 1024×1024.
- Maximum 512 KiB.
- External URLs are not allowed.
- When integrity is present, the icon must be listed.
- An icon is an **identity hint, not trust evidence**.

> **Status**: Runtime Core validation and W2IN Box display are implemented (beta.8). Full device verification is pending (`docs/19` §19.3).

## 7. Deterministic builds (reference tools)

The `tools` `build` command:

1. Reads `manifest.json` and walks the content files.
2. Computes SHA-256 for every content file and **overwrites** `integrity`.
3. If a key is given, signs the manifest bytes with Ed25519 and adds `META-INF/`.
4. Writes stable JSON with object keys sorted.
5. Sorts ZIP entries by path and fixes timestamps at 1980-01-01.
6. Self-validates with `PackageReader` before writing.

The same input and key produce the same `.w2in` bytes.

> A source manifest may omit `integrity` (the build overwrites it). Leaving an empty `"integrity": {"algorithm":"sha256","files":{}}` in a ZIP fails validation.

```powershell
.\gradlew.bat :tools:run --args="build packages/fx dist/fx.w2in --key tools/keys/dev.w2in.reference.private --key-id dev.w2in.reference"
.\gradlew.bat :tools:run --args="inspect dist/fx.w2in"
```

## 8. Extraction at install time (reference implementation)

`PackageStore`:

- Writes only after `PackageReader` has completed all validation.
- Stages into `filesDir/packages/<packageId>/<packageSha256>/`, then renames.
- Shares no files between packages.
- Switches an existing version only after approval of the new package fingerprint.
- Extracts package content as-is; manifest, signature, source and fingerprint live under `.w2in/`. The WebView does not serve `.w2in/`, `META-INF/` or legacy reserved files.

## 9. Reference packages

| Package | Contents |
| --- | --- |
| `packages/sample/` | Every input primitive, self-test, disconnect cleanup |
| `packages/minimal/` | Small SDK-based template |
| `packages/vn/` | VN interaction compatibility |
| `packages/fx/` | FX-compatible grid |

Official VN/FX development and distribution are handled by [W2In-Pads](https://github.com/KAKURITU-P/W2In-Pads). W2IN gives Inputs no privilege.

## Read next

- [Integrity and signing](Integrity-and-Signing-EN)
- [Session protocol](Protocol-EN)
- [Updates and versions](Updates-and-Versions-EN)
