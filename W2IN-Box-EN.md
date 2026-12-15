# W2IN Box (Android reference implementation)

**English** | [日本語](W2IN-Box)

> **Scope**: Guide to the reference implementation. W2IN Box is **not the specification**. Normative sources are `spec/`, `schemas/` and `conformance/`. Reference commit `e1abd50` (W2IN 1.0, adopted 2026-12-15). The latest W2IN Box product Release is **v1.0.0** (tag `c9da40b`, 2026-12-15).
> **Legend**: "Reference implementation" means W2IN Box behaviour. "Unverified" means not confirmed on a device.

## 1. Overview

**W2IN Box** is the Android reference runtime for the W2IN specification.

| Item | Value |
| --- | --- |
| Application ID | `dev.w2in.reference` |
| Display name | W2IN Box |
| Version | **`1.0.0` (versionCode 13)** |
| minSdk / targetSdk / compileSdk | 28 / 34 / 34 |
| Release assets | `W2IN-Box.apk`, `SHA256SUMS.txt`, `device-check.w2in` |
| APK SHA-256 | `97dd661a15ee75102ffdaf15dc2cd32fa8422c2910bf93e82c39a2ee7b81154c` |
| Distribution | [GitHub Releases](https://github.com/KAKURITU-P/W2In/releases) ([v1.0.0](https://github.com/KAKURITU-P/W2In/releases/tag/v1.0.0)) |

W2IN Box imports, approves, runs, manages permissions and storage, and updates packages. It uses Android WebView as the execution environment, but that is not a W2IN requirement.

> **Conformance**: W2IN Box v1.0.0 is a product release but is **not fully conformant**. `spec/08-reference-implementation-status.md` records PARTIAL / UNVERIFIED areas (device update flows, WebView storage deletion, web-environment probe, accessibility, performance, ...). A product release is not proof of conformance.

### Release history

| Release | Date | versionCode | Role |
| --- | --- | --- | --- |
| v0.1.0-beta.9 | 2026-12-14 (APK revised 12-15) | 11 | Beta; referenced by the previous Wiki revision |
| v1.0.0-rc.1 | 2026-12-15 | 12 | Product RC |
| **v1.0.0** | 2026-12-15 | 13 | **Current product release** |

Details in `docs/25-release-traceability.md`.

## 2. Installation

1. Download the latest `W2IN-Box.apk`, `SHA256SUMS.txt` and, if needed, `device-check.w2in` from [Releases](https://github.com/KAKURITU-P/W2In/releases) (currently [v1.0.0](https://github.com/KAKURITU-P/W2In/releases/tag/v1.0.0)).
2. Check the APK hash against `SHA256SUMS.txt`.

   ```powershell
   Get-FileHash .\W2IN-Box.apk -Algorithm SHA256
   ```

3. Install the APK on an Android device (you may need to allow unknown sources).
4. Launch it.

> **Official Inputs**: From v0.1.0-beta.9, the Box APK does not bundle a sample `.w2in`. Get official VN/FX from [W2In-Pads](https://github.com/KAKURITU-P/W2In-Pads). With no Input installed, the management screen opens with the import route.

## 3. Importing a package

1. Launch Box.
2. Open management (Android Back; it opens automatically when no Input is active).
3. Choose **Import .w2in**.
4. Pick a `.w2in` in the file picker.
5. Review the consent screen:
   - package name / ID / version
   - developer claims (unverified)
   - description
   - required / optional permissions and reasons
   - package SHA-256, signature result, key continuity
   - risk warnings
6. Approve with **Allow**. Cancel grants nothing and runs nothing.

v1.0.0 displays package icons (added in beta.8).

## 4. Approving and changing permissions

- Required permissions are checked and locked on the consent screen.
- Optional permissions start unchecked; approve them if you want them.
- The Permissions dialog can change required/optional while running.
- Revocation takes effect from the next message and releases held input.
- If a required permission is unsupported, the Input cannot run.

## 5. Updates, rollback and saved data

W2IN Box implements ([Updates and versions](Updates-and-Versions-EN)):

- In-place updates for the same trust identity.
- A current-version reference per trust identity.
- Update classification (new, update, reinstall, downgrade, trust change).
- Explicit rollback and retained-version management.
- Re-approval for new permissions; reuse of approvals for unchanged ones.
- Signer change, signature removal and unsigned↔signed are not normal updates and do not inherit trust or origin.
- Saved-data migration across a trust change is a separate approval, limited to W2IN private storage.
- On deletion, choose "keep settings" or "remove settings".

Not yet verified on a device: VN/FX updates with real presets, restart after an update, WebView storage across a trust change, signed-data migration with a real Input, and UI screenshots for every trust state.

## 6. WingRDP integration

The reference transport is the **legacy TCP adapter**.

- Target: `127.0.0.1:3390` (IPv4 loopback)
- Host: unmodified WingRDP Display
- Authentication: **none**
- Ack / retransmission: **none**
- Clients: one
- Automatic release: none on the host

This is a compatibility layer for existing WingRDP, not the W2IN standard transport. W2IN cannot strengthen authentication on this route. An authenticated transport is future design.

> **Final RDP input injection**: the representative **confirmed it working on 2026-12-15** (update in `docs/26-phase3-verification.md`, `docs/30` §30.5). Input types, device and host were not recorded. The older Beta evidence (WingRDP Display's input handler receiving events) remains as history.

## 7. Known limitations

From `docs/10-limitations.md` and `docs/11-verification.md`:

- One package at a time; concurrent packages are unsupported.
- Final input injection into a real RDP session was confirmed by the representative on 2026-12-15 (details not recorded). Paths without a verification record remain unverified.
- Device evidence for revocation → input refusal is limited (JVM tests exist).
- WebView vendor differences are not fully absorbed.
- Viewport updates on rotation/swipe are implemented but not verified on all vendors.
- No accessibility audit.
- No quantitative performance (latency, frame rate) evaluation.
- Signing keys are development keys; distribution-key management and revocation are unimplemented.
- Logs are stored in plaintext on the device (debugging).
- `storage.document` is UTF-8 text up to 256 KiB.
- `feedback.haptic` strength/effect depends on the device; unsupported devices return `NOT_SUPPORTED`.
- `clipboard.write` is write-only; there is no read.
- `system.share` is text plus subject only.
- Device evidence for the extra host APIs is limited.
- Complete WebView deletion is not guaranteed (a deletion request only).
- `display.config` arrives once right after connection. If the WebView starts slowly, `session.ready` may not include `display`; the SDK must wait for the `config` event.
- Display does not release held keys on disconnect. Other clients can leave stuck keys.
- Display's event log is only visible when RDP is not connected.
- A flick gesture may conflict with the Android system Back gesture and navigate to the management menu unintentionally (reported; not reproduced or verified here). Research backlog: `docs/32-back-navigation-research-backlog.md`.
- Runtime-side navigation control improvements are being considered.
- Fix timing for the above is undecided.

## 8. Developer features

- **Developer mode** in settings (off by default) shows logs, protocol/capabilities, fingerprints, transport, viewport and security events.
- `adb logcat -s W2IN:I`
- Debug-build-only `grant_all` / `selftest` / `disconnect_test` / `eval_js`. Release builds have no such path.

## 9. Building

Requirements: JDK 17, Android SDK 34, Gradle 8.7 (wrapper included).

```powershell
.\gradlew.bat :app:assembleDebug
.\gradlew.bat :app:assembleRelease
```

Release signing needs signing configuration outside the repository. Outputs:

```
app/build/outputs/apk/debug/app-debug.apk
app/build/outputs/apk/release/app-release.apk
```

## 10. Verification summary

Confirmed on devices (A142 / Android 16, G8341 / LineageOS 14):

- Unmodified WingRDP Display recognizes W2IN as a TCP input.
- Key down/up, simultaneous presses, long press, mouse move/buttons/scroll, Unicode.
- Held-input release in reverse order on disconnect.
- Permission gate and consent UI, TOFU key continuity, origin isolation, network blocking.
- Release APK import, approval, execution and switching.
- Release APK contains no debug hooks.

Unverified:

- Full side-by-side interaction comparison with native VN/FX.
- Every WebView vendor.
- Accessibility and performance.
- Update/rollback flows on a device (`docs/31` is a checklist, not a result).
- The web-environment probe (`conformance/web-environment/`) on a device.
- Complete deletion of WebView storage.

Confirmed by the representative:

- Final input injection into a real RDP session (2026-12-15). Input types, device and host details were not recorded.

Third-party execution report:

- There is a device-operation report for the third-party Input "Godan". It is an **execution instance**, not a conformance result (`docs/33-third-party-execution-reports.md`).

A142 is **not an LG WING** (model `A142`, device `Pacman`, Android 16). G8341 is a Sony Xperia XZ1 equivalent running LineageOS. See `docs/11-verification.md`.

## Read next

- [What is W2IN](What-is-W2IN-EN)
- [Your first Input](First-Input-EN)
- [Updates and versions](Updates-and-Versions-EN)
- [Troubleshooting](Troubleshooting-EN)
