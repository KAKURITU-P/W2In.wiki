# Integrity (SHA-256) and signing (Ed25519)

**English** | [日本語](Integrity-and-Signing)

> **Scope**: Specification explanation. Normative: `spec/03-package-format.md` §5.5–5.6 and `spec/04-identity-permissions.md` §6.9. Reference: `docs/07-threat-model.md` T3/T4/T12. Reference commit `e1abd50`.
> **Legend**: MUST / SHOULD / MAY are specification requirements. "Reference implementation" means W2IN Box behaviour. "Proposal" means an unapproved future design.

## 1. Two different mechanisms

| | SHA-256 integrity | Ed25519 signature |
| --- | --- | --- |
| Protects | That ZIP contents match the manifest | That the manifest bytes were not modified, and key identity |
| Does not protect | Replacement of the manifest itself | Who the publisher is, or whether content is safe |
| Required? | Optional (mandatory when signing) | Optional (0.1) |
| Metadata | `manifest.integrity` | `META-INF/publisher.json` + `publisher.sig` |

> **Important**: Integrity alone cannot detect an attacker who replaces the manifest too. A signature over the manifest alone does not protect content files. **Use both.**

## 2. SHA-256 integrity

When `integrity` is present:

- `algorithm` is `sha256` only.
- `files` lists **every file** except `manifest.json` and `META-INF/`, exactly once. Missing and extra entries are rejected.
- Each value is a **lowercase 64-hex** SHA-256 digest.
- `entry` must be included.
- Directory entries are not listed (files only).
- Paths must match the package paths.

Illustrative structure (values are explanatory; compute real ones from the files):

```json
"integrity": {
  "algorithm": "sha256",
  "files": {
    "content/index.html": "<64 lowercase hex characters>",
    "content/app.js": "<64 lowercase hex characters>"
  }
}
```

The **package fingerprint** is the SHA-256 of the entire `.w2in` file:

```powershell
Get-FileHash .\hello-input.w2in -Algorithm SHA256
```

```bash
sha256sum hello-input.w2in
```

The package fingerprint shows content identity, not authorship or trustworthiness.

## 3. Ed25519 signature

### Files

`META-INF/publisher.json`:

```json
{ "algorithm": "ed25519", "keyId": "com.example.hello", "publicKey": "<base64 32 bytes>" }
```

`META-INF/publisher.sig`: a 64-byte raw Ed25519 signature over the **exact bytes** of `manifest.json`.

### Rules

- Both files are present, or neither. One without the other is rejected.
- `algorithm` is `ed25519` only.
- `keyId` is 1..128 characters. It is **self-asserted** and is not proof of identity.
- Verification failure is always a rejection (fail closed).
- A signed package must have `integrity`.
- The public key travels inside the package.

### What a signature proves and does not prove

Proves:

- This manifest was made by the holder of the private key matching this public key.
- The manifest has not changed since signing.

Does not prove:

- Who the publisher is, or that `publisher.id` belongs to the key.
- That the package content is safe.
- That it shares an author with another package.
- That the key has not been revoked.

## 4. Trust model (reference implementation)

No central certificate authority is assumed. The Beta reference implementation:

- Binds the package SHA-256 and signer key fingerprint to the **approval**.
- Pins the signer fingerprint at first approval using **TOFU**.
- Requires explicit **re-approval** when the key fingerprint changes on update.
- Also requires re-approval when a signature is removed, permissions are added, or package content changes.

Store signatures, organizational policy and revocation could be added later as **trust providers**, but are not defined in 0.1.

### Undefined or unimplemented

- A specification-level definition of the trust anchor.
- Key rotation (a new key signed by the old key).
- Key revocation lists.
- An audit log.
- Global uniqueness of `publisher.id`.

## 5. Unsigned packages

- Unsigned packages without integrity can be installed only with **explicit user approval** (MAY).
- In the reference implementation an unsigned install gets a **persistent install ID**, which separates its storage and WebView origin.
- The same Package ID with a different signer, or unsigned, is a different namespace.
- On update, the user chooses whether to update the existing unsigned install or create a separate install.

## 6. Verification flow

![Diagram](https://raw.githubusercontent.com/wiki/KAKURITU-P/W2In/diagrams/integrity-and-signing-en-1.svg)

<details>
<summary>Mermaid source</summary>

```text
flowchart TD
    A["Receive .w2in"] --> B["ZIP syntax, paths, sizes, entry count"]
    B -->|invalid| R["Reject"]
    B --> C["Manifest syntax, entry exists"]
    C -->|invalid| R
    C --> D{"integrity present?"}
    D -->|no| E{"signature present?"}
    E -->|yes| R2["Reject: signature requires integrity"]
    E -->|no| F["Installable with explicit approval"]
    D -->|yes| G["Compare SHA-256 for every file"]
    G -->|mismatch, missing or extra| R
    G --> H{"signature present?"}
    H -->|no| F
    H -->|yes| I["Verify Ed25519 over manifest bytes"]
    I -->|failure| R
    I --> J["Consent screen: fingerprints, key continuity, permissions"]
    J --> K["User approval"]
    K --> L["Install / start session"]
```

</details>

## 7. Keys and packages (reference tools)

```powershell
# Generate a key (private key is git-ignored)
.\gradlew.bat :tools:run --args="keygen tools/keys com.example.hello"

# Build + recompute integrity + sign
.\gradlew.bat :tools:run --args="build hello-input dist/hello-input.w2in --key tools/keys/com.example.hello.private --key-id com.example.hello"

# Inspect
.\gradlew.bat :tools:run --args="inspect dist/hello-input.w2in"
```

- `keygen` writes `<keyId>.private` (Base64 of a 32-byte seed) and `<keyId>.public` (Base64 of the 32-byte public key).
- **Never commit the private key.**
- A public key or fingerprint is meaningful only if users can verify it through a separate channel.

## 8. Status

| Item | State |
| --- | --- |
| SHA-256 integrity verification | Implemented (Runtime Core) |
| Ed25519 signature verification | Implemented (Runtime Core) |
| TOFU pinning and re-approval | Implemented in the reference runtime |
| Key rotation and revocation | Not implemented (proposal) |
| Trust provider / store signature | Not defined (proposal) |
| Mandatory signing | Optional. Not mandatory at 1.0 either (WOSP §5: W2IN does not require packages to be signed) |
| Storage principal | Normative: Package ID + trust identity (`spec/04` §6.12) |
| 0.1 package acceptance | 1.x accepts at the format/compatibility level. Signature, permission and approval checks are not bypassed (`spec/04` §6.14) |

## Read next

- [Package format](Package-Format-EN)
- [Updates and versions](Updates-and-Versions-EN)
- [Runtime security](Runtime-Security-EN)
- [Troubleshooting](Troubleshooting-EN)
