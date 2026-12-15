# Runtime development

**English** | [日本語](Runtime-Development)

> **Scope**: Implementation guide. Normative: `spec/01-overview.md` §3.10, `spec/04-identity-permissions.md` §6.7, `spec/07-web-environment.md`. Reference: `docs/08-architecture.md`. Reference commit `e1abd50`.
> **Legend**: MUST / SHOULD / MAY are specification requirements. "Reference implementation" means W2IN Box behaviour.

## 1. Runtime responsibilities

A runtime is the host that **validates, executes and controls** `.w2in` packages.

1. Validate packages (ZIP, paths, sizes, manifest, integrity, signature).
2. Own the consent UI.
3. Compute effective permissions (declaration ∩ approval ∩ implementation).
4. Provide an isolated HTML execution environment.
5. Validate input messages and maintain the held-input ledger.
6. Pass only authorized input to the transport.
7. Manage the session lifecycle and foreground state.
8. Mediate storage and asynchronous host APIs.
9. Return structured errors without destroying the session.
10. Declare implemented capabilities honestly in `session.ready`.

A runtime is **not an RDP client**. It need not and must not handle screen content or RDP credentials.

## 2. Host / Input boundary

![Diagram](https://raw.githubusercontent.com/wiki/KAKURITU-P/W2In/diagrams/runtime-development-en-1.svg)

<details>
<summary>Mermaid source</summary>

```text
flowchart LR
    subgraph Runtime["W2IN Runtime"]
        PR["PackageReader / PackageStore"]
        S["W2inSession"]
        L["InputLedger"]
        HS["HostServices"]
        WB["HTML execution sandbox"]
    end
    P[".w2in Input"] --> PR --> S
    WB <-->|"session protocol"| S
    S --> L --> T["InputTransport"]
    T --> H["Host / remote desktop"]
    S <--> HS
```

</details>

- **Input**: HTML/CSS/JS plus a manifest.
- **Runtime**: validation, approval, permissions, ledger, limits, isolation.
- **Host**: the RDP display side. The runtime never gives host credentials to an Input.
- **Transport**: the route to the host. Not part of the W2IN specification.

Boundary rules:

- Expose only permitted input and storage to the Input (MUST).
- Never pass RDP credentials or session secrets (MUST NOT).
- Do not make Android classes or Intents part of the specification interface.
- Do not add package-specific branches to the runtime (MUST NOT).

## 3. Permission model

```
Effective permission = declaration ∩ approval ∩ implementation
Input delivery       = effective permission ∧ valid execution session (handshaken, foreground, not stopped)
```

For each call, validate:

1. Execution session and message source
2. Method name and arguments
3. Manifest declaration
4. User approval
5. Runtime capability and connection state

Only then forward to the input adapter. Unauthorized operations are **never forwarded** (MUST NOT); return a structured error instead.

Error distinctions:

| Situation | Code |
| --- | --- |
| Not declared | `PERMISSION_NOT_DECLARED` |
| Not approved | `PERMISSION_DENIED` |
| Revoked | `PERMISSION_REVOKED` |
| Not implemented | `NOT_SUPPORTED` |
| Not connected | `NOT_CONNECTED` |
| Not active | `NOT_ACTIVE` |
| Invalid argument | `INVALID_ARGUMENT` + `detail` |

A permission error never terminates input, the session or RDP (MUST).

See [Permissions and host services](Permissions-and-HostServices-EN).

## 4. Input delivery

### Pipeline

```
HTML page
  → bridge (post)
  → Runtime
  → session / source / args / declaration / approval / capability / connection
  → InputLedger
  → InputTransport.send
  → host protocol
```

- Keep the bridge minimal. The reference implementation exposes only `post(json)` and `log(text)`.
- The return value is a synchronous JSON ack.
- Deliver asynchronous events through a separate receiving port.
- One message at a time, UTF-8, at most 16 KiB.
- Enforce rate limits (400 msg/s, burst 200).

### InputTransport

The reference interface is deliberately narrow:

```kotlin
interface InputTransport {
    val kind: String
    val state: TransportState
    fun start(listener: Listener)
    fun stop()
    fun retryNow() {}
    fun send(event: InputEvent): Boolean
    fun flush(timeoutMs: Long): Boolean = true
}
```

No further abstraction is specified. W2IN has no standard transport yet; Beta implements only legacy TCP. Future transports can change `kind`.

## 5. Held-input ledger

`InputLedger` tracks keys (scan code + extended) and buttons.

- Down is idempotent. Exceeding limits (16 keys, 2 buttons) returns `INVALID_ARGUMENT` (`input_limit`).
- Up for something not held is ignored.
- Bulk release is keys in reverse, then buttons in reverse.
- On send failure, roll the ledger back and return `NOT_CONNECTED`.
- If the transport is already disconnected, discard the ledger and record `sent:0` in `input.released` (no replay).

`Session.releaseAll` sends release events and puts `count` and `sent` into `input.released`.

## 6. Session management

- `client.hello` exactly once. A second one returns `handshake_duplicate`.
- Reply with `session.ready`.
- Accept input only in a foreground, non-stopped session.
- `client.bye` releases held input and withdraws execution authorization.
- Release held input on revocation, management UI, blur, WebView destruction, app stop and disconnect.
- Shutdown order is release → flush → stop.
- Never replay held input after reconnecting.
- Return exactly one synchronous ack per message (MUST). An ack means accepted or rejected only, not host delivery or completion of asynchronous work.
- Ack and asynchronous event order is not guaranteed. Packages correlate by `requestId` (`spec/02` §4.13).
- Before delivering an asynchronous event, check the session generation and the page's active state (MUST). Never deliver old-generation events to a new page (MUST NOT).

### Generation binding (reference implementation)

To prevent late JavaScript from an old page reaching a new session, `RuntimeBinding(generation)` binds the bridge, listeners and host dialogs.

- Bridge calls from an old generation are rejected.
- Events to old listeners are dropped.
- Document requests are bound to the originating session, generation and permission, and re-authorized before and after the result.
- A new load discards pending requests.

An independent runtime needs an equivalent mechanism so old-page messages cannot enter a new session.

## 7. HTML execution environment

The specification does not require WebView. The execution environment must nevertheless:

- Isolate each package by origin or equivalent.
- Block external network access.
- Expose no native APIs, file chooser, camera, microphone or location unless explicitly permitted.
- Share no storage state between packages.
- Prevent native JS dialogs from impersonating trusted UI. HTML `<dialog>` MUST be supported.
- Prevent package content from covering or interfering with runtime UI (MUST NOT).
- Report viewport changes.
- Meet the minimum contract in `spec/07-web-environment.md`: HTML/DOM, CSS (Flexbox/Grid), ECMAScript 2017, timers, Pointer Events and keyboard, focus / IME / `<dialog>`, UTF-8, relative resources from the package origin, and the W2IN message channel.
- Expose no external network, cross-package storage, native APIs, arbitrary filesystem access, clipboard read, camera/microphone/location, or RDP credentials (MUST NOT).

Reference (WebView) details are in [Runtime security](Runtime-Security-EN) and [W2IN Box](W2IN-Box-EN).

## 8. HostServices

Abstract OS-specific UI and document selection.

| Operation | Abstract API | When unsupported |
| --- | --- | --- |
| Document open/save | `document.open/save` | `NOT_SUPPORTED` |
| Haptics | `haptic.pulse` | `NOT_SUPPORTED` |
| Clipboard write | `clipboard.write` | `NOT_SUPPORTED` |
| Share UI | `share.text` | `NOT_SUPPORTED` |

- Foreground session only.
- Require a native user action.
- Do not expose the filesystem directly.
- Do not allow automation.
- Apply rate limits.

## 9. Minimum conforming runtime

A minimal runtime satisfying the MUST requirements:

- [ ] ZIP validation (paths, duplicates, sizes, entry count)
- [ ] Manifest validation (required fields, reject unknown permissions)
- [ ] Entry exists
- [ ] Verify integrity/signature when present
- [ ] Runtime-owned consent UI
- [ ] Effective-permission computation
- [ ] `client.hello` and `session.ready`
- [ ] Foreground/active gate
- [ ] Held-input ledger and guaranteed release
- [ ] Range and argument validation
- [ ] Rate and size limits (16 KiB message, per-payload maxima and their minimum)
- [ ] Synchronous ack / asynchronous event contract
- [ ] Structured ack / error
- [ ] Per-package execution isolation
- [ ] Storage isolation by storage principal (Package ID + Trust identity)
- [ ] Minimum web execution environment contract
- [ ] Reject unknown messages and permissions

If a feature is not implemented, do not claim it; return `NOT_SUPPORTED`.

## 10. Reusing Runtime Core

`runtime-core` does not depend on Android APIs (only `org.json`). It is JVM-testable and portable to another host. Reusable:

- Manifest / package / session / ledger / signature
- SDK and type definitions
- Schema and specification

Replace per host:

- Package extraction target (file API)
- HTML renderer
- Transport (adapter for the host's input API)

No APK virtualization or Android compatibility layer is required. The condition is that Runtime Core references no Android classes, which tests enforce.

## 11. Non-goals

- A general plugin mechanism (permissions are a fixed enum).
- Inter-package communication.
- A UI framework inside the runtime.
- VN/FX-specific branches. Compatibility is absorbed by packages.

## Read next

- [Runtime security](Runtime-Security-EN)
- [Conformance and compatibility](Runtime-Conformance-EN)
- [Session protocol](Protocol-EN)
- [Lifecycle and storage](Lifecycle-and-Storage-EN)
