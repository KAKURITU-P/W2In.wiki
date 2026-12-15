# FAQ

**English** | [日本語](FAQ)

> **Scope**: Frequently asked questions. Answers are based on W2IN 1.0 (adopted 2026-12-15) / package 0.1 / protocol v1, reference commit `e1abd50`. Normative sources are `spec/`, `schemas/` and `conformance/`.

## Basics

### Is W2IN Android-only?

No. W2IN is implementation-independent. Android and WebView are how the reference implementation (W2IN Box) is built. However, the only execution environment confirmed in this repository is the Android reference implementation.

### Is WebView required?

No. The specification assumes an HTML execution environment but does not mandate a particular renderer. WebView is one way to implement it.

### Is W2IN an RDP client?

No. W2IN defines an Input package format and session protocol. RDP rendering and connection are the host's job, outside W2IN.

### Are WingRDP or FreeRDP required?

No. They are host/reference-adapter components, not specification requirements.

### Is legacy TCP the W2IN standard?

No. It is a compatibility adapter for existing WingRDP. It has no authentication, acks, retransmission or automatic release, and it is not the standard transport.

### Is the official SDK required?

No. The SDK is optional. The protocol is the specification, and you can write your own client. Even with the SDK, the runtime enforces permissions.

### Where is the official distribution?

The W2IN repository is [KAKURITU-P/W2In](https://github.com/KAKURITU-P/W2In). Official VN/FX Inputs are developed and distributed by [W2In-Pads](https://github.com/KAKURITU-P/W2In-Pads). The information portal is [W2IN Family](https://kakuritu-p.github.io/W2IN-Family/). Membership in any of them is not a specification requirement.

## Packages

### Is `.w2in` an APK?

No. It is a ZIP containing HTML/CSS/JS and a manifest. It is not an Android APK.

### What is the smallest package?

`manifest.json` plus the HTML file referenced by `entry`.

### Is `content/` required?

No. It is a convention. Any safe relative path works.

### How large can a package be?

`.w2in` 8 MiB, 32 MiB extracted, 8 MiB per entry, 512 entries, manifest 64 KiB.

### What is the difference between W2IN 1.0 and `specVersion` 0.1?

They are different axes. **W2IN 1.0** is the revision of the normative documents (adopted 2026-12-15); **`specVersion` 0.1** is the `.w2in` package-format version. W2IN 1.0 may keep package format 0.1 and session protocol 1 (MAY). `protocolVersion` is the wire/message compatibility version.

### Is W2IN Box 1.0.0 the W2IN 1.0 specification?

No. W2IN Box v1.0.0 is a **product release** of the Android reference implementation (versionCode 13), not adoption of the specification. Box is also not fully conformant (`spec/08`).

### Is WOSP final?

No. WOSP remains a **Draft**. Its policy adds no restrictions beyond Apache-2.0, but patent and trademark questions remain unconfirmed (`docs/29`).

### Is signing required?

Optional. It is not mandatory at 1.0 either (WOSP §5). If you sign, `integrity` is mandatory. Unsigned packages without integrity can be installed with explicit approval.

### Does a signature make it safe?

No. It shows key identity and that the manifest was not modified. It does not prove who the publisher is or that the content is safe.

### Do packages with the same ID share storage?

Not always. The reference implementation isolates by "package ID + signer fingerprint" (or install ID when unsigned). Only a normal update by the same signer and ID inherits the namespace.

### Can an Input access the internet?

The specification's execution profile prohibits external network access. The reference implementation blocks WebView networking.

### Can an Input read files?

It has no filesystem access. With `storage.document`, it can read/write only documents the user selects through the picker (UTF-8, up to 256 KiB).

### Can an Input get RDP credentials?

No. The specification prohibits giving credentials to packages (MUST NOT). Only host configuration (language, theme, sensitivity, ...) is forwarded.

## Execution and permissions

### Why does `ok:true` produce nothing on the remote side?

`ok:true` means only that the runtime accepted the message. Host delivery and RDP effect are not guaranteed. Legacy TCP has no ack.

### What is the difference between `PERMISSION_DENIED` and `PERMISSION_REVOKED`?

`DENIED` means declared but not approved. `REVOKED` means it was approved and then withdrawn. Neither ends the session.

### Why do keys get stuck?

The host has no automatic release. The Input or runtime ledger must send the up. An immediate process kill or power loss can still lose it.

### Can multiple Inputs run at once?

The reference implementation supports one session. The specification leaves room for the future, but it is not implemented.

### Can permissions change while running?

In the reference implementation, yes, through the Permissions dialog (SHOULD). Revocation applies from the next message.

## Development

### Can I build an Input without the Android SDK?

Yes. Write HTML/CSS/JS and ZIP it. You still need a W2IN runtime to run it. Signing or `inspect` needs JDK/Gradle.

### Can I test in a normal browser?

You can check the UI in any modern browser by mocking `W2INNative`. That does not reproduce WebView CSP, origin isolation or the native bridge. Verify for real in a W2IN runtime.

### How should I handle pointer movement?

Send W2IN pointer units (before host sensitivity). Do not add transport-specific scaling. The host applies its own sensitivity.

### Does the SDK handle key repeat?

No. Neither the runtime nor the SDK generates key repeat. Long-press repeat is the package's responsibility.

### Are modifiers added automatically?

No. Press and release Shift/Ctrl/Alt explicitly. `W2IN.key.chord()` helps with simple chords.

### Can I use the Back key?

In W2IN Box, Android Back is owned by Box. The specification does not require Back for packages. Provide in-page navigation and your own close controls. There is a report that a flick can conflict with the system Back gesture; runtime-side control is under consideration (no fix date, `docs/32`).

## Status and verification

### Is final RDP injection verified?

The representative **confirmed it working on 2026-12-15** (update in `docs/26`, `docs/30` §30.5). Input types, device and host details were not recorded. Earlier Beta evidence stopped at the host input handler, and that record remains as history.

### Is there a conformance certification?

No. There is no certification program. A minimal conformance test suite exists in the repository (`conformance/`), but passing it is not a safety certificate. W2IN Box is not fully conformant.

### Which devices were tested?

Per the reference records, A142 (Android 16 / API 36; not an LG WING) and Sony G8341 (LineageOS 14 / Android 14 / API 34). See `docs/11-verification.md`.

### Is there an iOS version?

This repository contains no iOS runtime. The specification is implementation-independent, but the only confirmed execution environment is the Android reference implementation.

### What if this Wiki disagrees with the specification?

The normative sources (`spec/`, `schemas/`, `conformance/`) win. If you find a contradiction, do not silently fill it in; report it with the version, commit and exact location.

## Read next

- [Troubleshooting](Troubleshooting-EN)
- [Specification overview](Specification-Overview-EN)
- [Resources and licenses](Resources-and-Licenses-EN)
