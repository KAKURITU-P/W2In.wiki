# Troubleshooting

**English** | [日本語](Troubleshooting)

> **Scope**: Symptom-driven checks. W2IN 1.0 (adopted 2026-12-15) / package 0.1 / protocol v1, reference commit `e1abd50`. Normative sources are `spec/`, `schemas/` and `conformance/`.
> For anything not covered here, check repository issues and `docs/`. Do not guess at the specification.

## 1. Package will not import

| Symptom | Likely cause | Check |
| --- | --- | --- |
| Not recognized as a package | `manifest.json` is not at the ZIP root | Is the first entry `manifest.json`? Did you include the parent folder? |
| Entry missing | `manifest.entry` does not match a file | Path, case, `.html` extension |
| Path rejected | `..`, absolute path, `\`, `:`, NUL, duplicate entries | List the ZIP entries |
| Size rejected | Over 8 MiB / 32 MiB / 8 MiB per entry / 512 entries | Compressed and extracted sizes and entry count |
| Integrity mismatch | Stale hashes or edited files | Rebuild with the tool |
| Empty integrity rejected | Template `"files": {}` left as-is | Build with the tool, or omit `integrity` (current templates no longer contain it, but older copies may) |
| Signature rejected | Manifest edited after signing, wrong key | Check with `inspect` and rebuild |
| Unknown permission rejected | A permission not defined in 0.1 | [Permission list](Permissions-and-HostServices-EN#2-core-permissions) |
| Version rejected | Not SemVer or has leading zeros | Use the `0.1.0` form |
| Reserved path rejected | `.w2in/`, `__w2in/` or `META-INF/` inside content | Remove reserved directories |

## 2. Permission errors

Use the ack `code`.

| Code | Meaning | Action |
| --- | --- | --- |
| `PERMISSION_NOT_DECLARED` | Not in the manifest | Add it, rebuild, re-approve |
| `PERMISSION_DENIED` | Declared, not approved | Approve in consent or Permissions |
| `PERMISSION_REVOKED` | Approved, then revoked | Re-approve. The UI should keep working without it |
| `NOT_SUPPORTED` | Runtime/transport lacks it | Check capabilities and disable the feature |
| `NOT_CONNECTED` | Host not connected | Start/connect Display or the host |
| `NOT_ACTIVE` | Background, stopped, or no handshake | Bring it forward; check hello |
| `INVALID_ARGUMENT` | Bad argument | Read `detail` (`invalid_scancode`, `input_limit`, `text_unsupported`, ...) |

A permission error never terminates the session or RDP. Also check that your Input does not throw and stop its UI.

## 3. SDK does not work

| Symptom | Cause | Fix |
| --- | --- | --- |
| `W2IN is not defined` | SDK not loaded | Load `/__w2in/sdk.js` |
| SDK 404 | Wrong path or runtime does not serve it | Use the relative `/__w2in/sdk.js`; never bundle the reserved path |
| `bridge_unavailable` | Opened in a normal browser | Run in a runtime, or use a test mock |
| `native bridge is unavailable` log | Same | Same |
| `ready` never arrives | Before hello, session not approved, background | Check `client.hello` and foreground state |
| `display` is null | `display.config` not received yet, or `display.info` not approved | Wait with `W2IN.on('config', ...)`; it arrives once after connect |
| Storage timeout | No permission or no response | Approve `storage.private` |

## 4. Input does not reach the remote side

1. Is the session foreground and handshaken (no `NOT_ACTIVE`)?
2. Is the transport `connected` (`transport.state`)?
3. Is the permission in the effective set (`session.ready.permissions`)?
4. Is the ack `ok:true`? Even then, host delivery is not guaranteed.
5. Check the host's input log (e.g. WingRDP Display logcat).
6. Is the RDP session itself connected? Display's on-screen log only appears when RDP is not connected.
7. For legacy TCP, are you hitting the one-client limit?

> Final RDP input injection was confirmed by the representative on 2026-12-15 (details not recorded). Display accepting an event is still not the same as a particular RDP session receiving it, and there is no ack. If input does not arrive, check steps 1–7 above.

## 5. Keys or buttons stay pressed

- Call the Input's `releaseAll()`.
- Use `session.disconnect` to release and disconnect.
- Disconnect/reconnect the host.
- The host has no automatic release, so fix it on the RDP session side if needed.
- A force-kill can lose the final frames.

Your Input should always release on `pointerup` / `pointercancel` / `blur` / `visibilitychange`.

## 6. Saved data does not persist or cannot be read

| Symptom | Check |
| --- | --- |
| Saved but gone | Was `storage.private` approved? Was the `storage.set` ack `ok`? |
| Presets gone after update | Did the signer or ID change? Trust changes do not inherit the namespace |
| Same ID but unreadable | Different signer or a different unsigned install |
| localStorage disappeared | WebView origin state; it can change on trust change or WebView recreation. Use `storage.private` for durable data |
| Large value fails | 64 KiB per value, 256 KiB total, 16 KiB message limit |
| Data remains after deletion | `storage.private` survives if you chose "keep settings". Complete deletion is not guaranteed |

## 7. Document API

| Symptom | Check |
| --- | --- |
| `document.open` fails | `storage.document` permission and a real user action |
| `document_request_pending` | Only one request at a time; wait for it |
| Rejected on cancel | The current SDK rejects with an `Error`. Check the `document` event too and do not stop the UI on the exception |
| Size failure | UTF-8 text up to 256 KiB |
| Permission revoked | While the picker is open is unverified; re-authorization happens around the result |

## 8. Pointer behaves oddly

- `pointer.move` is in W2IN pointer units; the transport does not scale it.
- The host (WingRDP Display) applies its own sensitivity.
- Check whether your Input compensates for a "doubling" that does not exist. That compensation came from a documentation error.
- Huge `dx`/`dy` values are rejected beyond ±2048.
- Two-finger scroll `dy` interacts with the host's natural-scroll setting.

## 9. Screen and viewport

- Rotation, split-screen and IME changes emit `viewport.changed`. Do not cache the first value.
- Use `insetsCss` or `env(safe-area-inset-*)`.
- Box management UI is not part of the Input viewport.
- WebView vendor differences can change appearance.

## 10. Updates and rollback

| Symptom | Check |
| --- | --- |
| Cannot update | SemVer version? Same signer? |
| Asked to approve a downgrade | Downgrades require explicit approval |
| Permissions increased | New permissions require re-approval |
| Saved data missing | Trust changes do not inherit it; migration is a separate approval |
| App broken after update | Is the old version retained? Roll back from the version manager |
| State changes after restart | Interrupted staging/journal recovery runs at startup |

## 11. Build

| Error | Fix |
| --- | --- |
| Gradle cannot find Java | Set JDK 17 |
| Android SDK not found | `ANDROID_HOME` or `local.properties` `sdk.dir` (Box builds) |
| `:tools:run` fails | Check JDK/Gradle setup and argument order |
| Signature verification fails | Did you edit the manifest after building? |
| Invalid ZIP | Check paths and root layout in the manual ZIP |

## 12. If it still fails

Include in a report:

- W2IN Box version (e.g. 1.0.0) and reference commit
- Device, OS / API
- The Input manifest (without secrets)
- Error code and `detail`
- Reproduction steps
- Expected and actual results
- Whether this is source-confirmed, measured, or unverified

Never include RDP credentials, private keys or tokens.

## 13. Back gesture conflicts with a flick

**Symptom**: While performing a flick in an Input, the Android system Back gesture may fire and navigate to the W2IN Box management menu. This is a report.

**Status**:

- Not reproduced or verified in this environment (unverified).
- Runtime-side navigation control is under consideration. The research backlog is `docs/32-back-navigation-research-backlog.md` (BN-1 to BN-5).
- Fix timing is undecided.

**What to check meanwhile**:

- Does the flick start inside the screen-edge Back gesture area?
- If the management menu opens, can you return to the Input with Back?
- Does the Input provide an in-page close action or alternative navigation?

**Design constraint**: A package must never be able to completely block the runtime's management UI or emergency escape route.

## Read next

- [FAQ](FAQ-EN)
- [Session protocol](Protocol-EN)
- [W2IN Box](W2IN-Box-EN)
- [Runtime security](Runtime-Security-EN)
