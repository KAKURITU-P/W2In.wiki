# Runtime security

**English** | [日本語](Runtime-Security)

> **Scope**: Security explanation. Normative: `spec/01-overview.md` §3.3 and `spec/07-web-environment.md`. Reference: `docs/07-threat-model.md`, `docs/14-security-review.md`. Reference commit `e1abd50`.
> **Legend**: MUST / SHOULD / MAY are specification requirements. "Reference implementation" means W2IN Box behaviour. "Unverified" means not confirmed.
> **Note**: The Beta specification and implementation have not been audited. This page is not a safety guarantee.

## 1. Assets

| Asset | Importance | Location |
| --- | --- | --- |
| Control of the RDP session (input) | High | Host |
| RDP credentials | Highest | Host only; never given to W2IN |
| Other apps and data on the device | High | OS |
| User intent (avoiding mistakes) | High | UI |
| Package saved data | Medium | Runtime-private area |
| Package identity and integrity | Medium | Manifest / signature |
| Device availability | Medium | Runtime |

W2IN does **not** hold screen content, RDP credentials, the filesystem, the network or Android input-injection privileges.

## 2. Adversaries

1. **Malicious package author** — can ship arbitrary HTML/JS.
2. **Package modifier** — swaps the ZIP on the distribution path.
3. **Malicious app on the same device** — can connect to the loopback input port.
4. **User error** — over-grants permissions.
5. **Network attacker** — outside W2IN (the threat belongs to RDP itself).

## 3. Required defenses

- Treat packages as **untrusted by default**.
- Validate ZIP paths, duplicates, sizes and entry count.
- Strictly validate the manifest and reject unknown permissions.
- Verify integrity and signatures whenever present (fail closed).
- Effective permission = declaration ∩ approval ∩ implementation.
- Require a foreground, handshaken, non-stopped session for input.
- Guarantee release through the held-input ledger.
- Isolate storage and origins per package/trust identity.
- Block network access.
- Never pass RDP credentials.
- Make the consent UI runtime-owned.
- Prevent old-page messages from entering a new session (generation binding).
- Require real user action for host APIs.

## 4. Threats and mitigations

Summary of `docs/07-threat-model.md`.

| # | Threat | Main mitigation | Residual risk |
| --- | --- | --- | --- |
| T1 | Data exfiltration from a package | Full network denial, CSP, no `file://`/`content://` navigation, origin isolation, file chooser/camera/mic/location/native dialog rejection | Unknown WebView bypasses, future features. On-device side channels are out of scope |
| T2 | Path traversal / ZIP bomb | Reject absolute paths, `..`, `\`, `:`, NUL, duplicates; size/count limits; validate before extract; staging → rename | Memory pressure within limits |
| T3 | Integrity forgery / tampering | Enumerate all files, SHA-256 compare, reject extra/missing, sign manifest bytes, signature requires integrity | If an attacker re-signs with their own key, only "not modified" is known |
| T4 | Publisher impersonation | Show "self-asserted", TOFU key fingerprint, re-approval on key change | First-contact key may be wrong. `publisher.id` uniqueness/key ownership cannot be verified without central trust. Revocation/rotation unimplemented |
| T5 | Excess permissions / user error | Permission split, required/optional, reasons, bound approval, live revocation, release on revoke | If the user grants everything, the package may use input and storage freely. Automation is included |
| T6 | Stuck keys | One ledger; release on blur/destroy/stop/disconnect/revoke/explicit disconnect; reverse order; flush | Immediate process kill or power loss. The host has no auto-release |
| T7 | Input hijack by local app | The host treats legacy clients as untrusted and allows no Android input injection; RDP input only | Malicious input to the RDP session cannot be prevented. An authenticated transport is unimplemented |
| T8 | Message flood / DoS | 16 KiB, 400 msg/s burst 200, 16 keys, 2 buttons, ±2048 delta, ±1200 wheel, 64 text, 256 KiB storage | High-rate input within limits can still saturate the host |
| T9 | WebView / bridge vulnerability | Only `post`/`log` exposed, JSON returns, origin isolation, native dialogs rejected, `addJavascriptInterface` only on the owned WebView | WebView engine 0-days, injection through `evaluate`. UI must escape package strings |
| T10 | Supply chain (SDK / build) | SDK served by the runtime, deterministic ZIP, mostly Apache-2.0 dependencies | APK signing key and dev-key management are operational issues. Private keys are git-ignored |
| T11 | RDP credential leak | Credentials do not exist in the package API; only config is forwarded | Host implementation and logs. W2IN is not involved |
| T12 | Consent UI spoofing / privilege escalation on update | Consent UI outside the WebView and runtime-generated, native dialogs rejected, approval bound to fingerprints/key/permissions, re-approval on key change | User approves without reading. First-use TOFU limit |
| T13 | Abuse of extra host APIs | Only user-selected documents up to 256 KiB; no automatic selection; clipboard write-only 8 KiB foreground; share text+subject only; haptics foreground only | User picks a malicious document. Share target behaviour. Physical haptic differences |
| T14 | Stale JavaScript during package switch | `RuntimeBinding` generation, old generation `closed`, post/log rejected after destroy, history/form data cleared | Unknown WebView engine defects. No automated race test |
| T15 | Storage access via package ID spoofing | Separate storage/origin by "package ID + signer fingerprint" (install ID when unsigned). Legacy id-only data copied only after approval | Unsigned packages with the same ID share a namespace if the same install is chosen. Old-origin localStorage is not migrated |

## 5. WebView sandbox (reference implementation)

`WebRuntime` highlights:

- Origin is `https://p-<hash>.w2in.local`, derived from the package ID and trust identity (signer fingerprint, or install ID when unsigned). A different trust identity gets a different origin.
- `shouldInterceptRequest` serves any safe package-relative path (excluding reserved paths such as `.w2in/`, `META-INF/`, `__w2in/`) and validates the canonical path. `WebViewAssetLoader` is not used.
- `cacheMode = LOAD_NO_CACHE`, DOM storage on, database off, cookies rejected.
- Navigation is limited to the same package origin. `file://`, `content://`, `javascript:` and external URLs are rejected.
- CSP: `default-src 'self'`, `connect-src 'none'`, `frame-src 'none'`, `object-src 'none'`, plus restrictions on `worker-src`, `child-src`, `manifest-src`, `prefetch-src`.
- The JS bridge is only `W2INNative.post(json)` and `log(text)`.
- File chooser, camera/mic, location and native JS dialogs are rejected. HTML `<dialog>` is allowed.
- A runtime-owned shim is injected at the top of served HTML to disable `navigator.clipboard` / `geolocation` / `mediaDevices` / `getUserMedia` and copy/cut/paste `execCommand` (defense in depth).
- Viewport changes are reported as `viewport.changed`.

> `docs/08-architecture.md` §8.4 now also derives the origin from storageSubject (Package ID + trust identity) and serves the package root. `spec/README.md` §3 classifies the exact origin hostname and hash formula as **implementation-specific** (not a specification requirement).

> **Important**: Hiding JS APIs with a shim is **defense in depth, not a security boundary**. The boundaries are WebView settings, CSP, navigation interception and the permissioned bridge. A malicious page may still find WebView-specific APIs not listed here.

## 6. Host APIs and user action

Permission and foreground checks alone do not prove a call came from a user action, and JavaScript self-reporting is untrustworthy. The reference implementation records **real** touch/key events in the Activity's `dispatchTouchEvent` / `dispatchKeyEvent`; `clipboard.write`, `storage.document` and `system.share` consume one gesture. Synthetic DOM events do not count.

Residual risk: a package can call several times in a short window. Rate limits bound damage but do not prove intent. A package can write to the clipboard while the user is interacting for another reason.

## 7. Storage and origin isolation

- Signed: package ID + SHA-256 of the signer public key.
- Unsigned: package ID + persistent install ID.
- Same signer + same ID on a normal update keeps the namespace.
- Different signer, or signed↔unsigned, gets a different namespace and origin.
- Migration across a trust change is a separate approval. Only W2IN private storage is copied, and the source is kept.
- WebView localStorage / IndexedDB cannot be migrated by the runtime.

## 8. Package validation essentials

- ZIP path validation (absolute, `..`, `\`, `:`, NUL, duplicates).
- Size and entry-count limits.
- Strict manifest validation.
- Entry exists.
- When integrity is present, compare every file (no extras, no missing).
- When a signature is present, verify Ed25519 and require integrity.
- Do not write anything before validation finishes.
- staging → rename.
- Re-hash after extraction on update; do not trust stored metadata alone.

## 9. Security assumptions

- The OS and HTML engine have current fixes.
- The device is user-managed; other apps are not necessarily trustworthy.
- The loopback input port is reachable by any app on the device.
- The user reads permission dialogs (but can make mistakes).
- The Beta specification and implementation have not been audited.

## 10. Things not to do

- Claim a signed package is safe or official.
- Weaken Android-side protection because legacy TCP is untrusted.
- Give RDP credentials to an Input.
- Treat the WebView shim as a security boundary.
- Record unverified features as verified.

## 11. Verified and unverified

Verified (per reference records):

- JVM tests: permission intersection, host API refusal, document-result binding, release order, malformed messages, archive limits, origin policy.
- G8341: external, loopback, reserved manifest, runtime metadata and WebSocket blocked.
- G8341: VN and FX origins differ and localStorage does not cross.
- G8341: native storage namespaces and origins differ by signer fingerprint and unsigned install ID.

Confirmed by the representative:

- Final input injection into a real RDP session (2026-12-15). Input types, device and host details were not recorded (update in `docs/26`, `docs/30` §30.5).

Unverified:

- Device reproduction of the session-switch race.
- Revoking `storage.document` while the SAF picker is open.
- Every WebView version and vendor build.
- The web-environment probe on a device.
- Accessibility audit and quantitative performance.

## Read next

- [Runtime development](Runtime-Development-EN)
- [Conformance and compatibility](Runtime-Conformance-EN)
- [Permissions and host services](Permissions-and-HostServices-EN)
- [W2IN Box](W2IN-Box-EN)
