# セッション・プロトコル v1

[English](Protocol-EN) | **日本語**

> **位置付け**: 規格解説。規範原本は `docs/04-protocol.md` と `schemas/protocol.schema.json`。数値の正は `runtime-core/.../Protocol.kt`。参照コミット `e985a50`。
> **凡例**: MUST / SHOULD / MAY は規格要件。「参照実装」は W2IN Box の挙動。

## 1. トランスポート非依存

セッション・プロトコルは、HTML 実行環境とランタイムの間の**論理的なメッセージ**を定めます。下位が JS bridge か `postMessage` かは問いません。

参照実装（Android）では `W2INNative.post(String) -> String` で、1 メッセージずつ JSON 文字列をやり取りします。

- エンコーディング: **UTF-8**
- 1 メッセージの上限: **16 KiB**（JSON バイト列）
- レート: **400 msg/s**、バースト **200**。超過は `rate_limited`
- 未知の**フィールド**は無視してよい（MAY）
- 未知の `type` は拒否（MUST）
- `v` は 1 のみ。1 以外は拒否

## 2. エンベロープ

```json
{ "v": 1, "type": "key.down", "code": 30 }
```

| フィールド | 型 | 必須 | 意味 |
| --- | --- | --- | --- |
| `v` | integer | 任意（既定 1） | メッセージ版。1 以外は拒否 |
| `type` | string | 必須 | メッセージ種別 |

1 メッセージ = 1 JSON オブジェクトです。配列や複数オブジェクトを詰め込まないでください。

## 3. 同期 ack と認可

`post()` は同期的に次のいずれかを返します。

```json
{ "ok": true }
```

```json
{
  "ok": false,
  "error": {
    "code": "PERMISSION_NOT_DECLARED",
    "permission": "input.keyboard",
    "message": "permission is not declared by the package: input.keyboard"
  }
}
```

- `ok:true` は「**ランタイムが受理した**」ことだけを意味します。ホストへの到達や RDP への反映を保証しません（legacy TCP に ack が無いため）。
- 権限エラーは入力・セッション・RDP を終了させません。
- 非同期の通知は `error` イベントでも届きます。

### 公開 ack コード

| code | 意味 |
| --- | --- |
| `OK` | 受理（実際は `ok:true`） |
| `PERMISSION_NOT_DECLARED` | manifest に宣言が無い |
| `PERMISSION_DENIED` | 宣言はあるが未承認 |
| `PERMISSION_REVOKED` | 承認後に剥奪された |
| `NOT_SUPPORTED` | ランタイム / トランスポートが未実装 |
| `NOT_CONNECTED` | トランスポート未接続で送れない |
| `NOT_ACTIVE` | セッションが停止・背面・未ハンドシェイク |
| `INVALID_ARGUMENT` | 引数が不正。`detail` に詳細コード |

`INVALID_ARGUMENT` の `detail` 例: `invalid_scancode`, `invalid_delta`, `invalid_button`, `invalid_wheel`, `input_limit`, `key_already_held`, `button_already_held`, `empty_text`, `text_too_long`, `text_unsupported`, `missing_request_id`, `invalid_request_id`, `invalid_storage_key`, `storage_value_too_large`, `storage_full`, `document_too_large`, `document_request_pending`, `invalid_mime_types`, `invalid_mime_type`, `invalid_document_name`, `invalid_haptic_effect`, `invalid_subject`, `text_too_large`。

プロトコル自体のエラー: `message_too_large`, `rate_limited`, `invalid_json`, `protocol_version_unsupported`, `missing_type`, `handshake_required`, `handshake_duplicate`, `unknown_message_type`, `internal_error`。

## 4. ハンドシェイク

```json
{ "v": 1, "type": "client.hello", "protocolVersion": 1,
  "capabilities": ["text.unicode", "pointer.relative", "wheel.axis",
                   "display.touch", "storage.kv", "session.disconnect"] }
```

- 最初の入力メッセージより前に、**必ず 1 回**送ります。
- 二重 hello は `handshake_duplicate`。
- 成功すると `session.ready` が非同期に届きます。
- `capabilities` はクライアントが理解できる**機能**の自己申告であり、権限の付与ではありません。必須ではありません。
- hello 後も、入力の送出自体は「前面かつ停止していない」セッションを要求します。

終了:

```json
{ "v": 1, "type": "client.bye" }
```

- 押下をすべて解放し、実行認可を取り消します。以後は再 hello が必要です。
- トランスポートは直ちには停止しません（ランタイムのポリシー次第）。

## 5. クライアント → ランタイムのメッセージ

詳細は[入力イベント](Input-Events)。

| 分類 | type |
| --- | --- |
| ハンドシェイク | `client.hello`, `client.bye` |
| キーボード | `key.down`, `key.up`, `key.tap`, `text` |
| ポインタ | `pointer.move`, `pointer.button`, `pointer.click`, `wheel` |
| 表示・制御 | `display.touch`, `input.releaseAll`, `session.disconnect`, `ping` |
| 保存 | `storage.get`, `storage.set` |
| ホスト API | `document.open`, `document.save`, `haptic.pulse`, `clipboard.write`, `share.text` |

## 6. ランタイム → クライアントのイベント

| type | 主なフィールド | タイミング |
| --- | --- | --- |
| `session.ready` | §6.1 | hello 受理直後 |
| `display.config` | `uiLanguage`, `keyboardLayout`, `theme`, `cursorSpeed`, `scrollSpeed`, `naturalScroll`, `scrollInertia` | `display.info` 承認済みでホスト config を受信時 |
| `transport.state` | `state` (`disconnected`/`connecting`/`connected`), `kind`, `detail` | 接続状態の変化 |
| `viewport.changed` | `widthCss`, `heightCss`, `devicePixelRatio`, `densityDpi`, `orientation`, `displayId`, `insetsCss{top,right,bottom,left}` | 画面回転・分割変更 |
| `permissions.changed` | `permissions`, `revoked` | 実行中の承認・剥奪 |
| `input.released` | `reason`, `count`, `sent` | 一括解放時 |
| `storage.value` | `requestId`, `key`, `value`（null 可） | `storage.get` 応答 |
| `storage.ack` | `requestId`, `ok`, `key` | `storage.set` 応答 |
| `document.result` | `requestId`, `action`, `ok`, `cancelled`, `name?`, `mimeType?`, `text?`, `size?`, `error?` | 文書操作の完了 |
| `pong` | `t` | `ping` 応答 |
| `error` | `code`, `message`, `requestId?`, `permission?`, `detail?` | 拒否・失敗 |

### 6.1 session.ready

```json
{
  "v": 1,
  "type": "session.ready",
  "sessionId": "<UUID>",
  "protocolVersion": 1,
  "specVersion": "0.1",
  "package": {
    "id": "com.example.hello",
    "name": "Hello W2IN",
    "version": "0.1.0",
    "publisherId": "com.example",
    "publisherName": "Example",
    "manifestSha256": "<64 hex>",
    "packageSha256": "<64 hex>",
    "signatureVerified": false,
    "signerKeyId": null
  },
  "transport": { "kind": "legacy-tcp-v1", "state": "connected" },
  "capabilities": ["input.keyboard", "input.pointer", "input.scroll", "input.text"],
  "permissions": ["input.keyboard", "input.pointer", "input.scroll", "input.text"],
  "requestedPermissions": ["input.keyboard", "input.pointer", "input.scroll", "input.text", "storage.private"],
  "requiredPermissions": ["input.keyboard", "input.pointer", "input.scroll", "input.text"],
  "optionalPermissions": ["storage.private"],
  "permissionDetails": [
    { "id": "input.keyboard", "required": true, "reason": "Send A and Shift+A.",
      "runtimeDescription": "Generate keyboard key press and release events.",
      "declared": true, "supported": true, "granted": true, "revoked": false }
  ],
  "viewport": { "widthCss": 400, "heightCss": 900, "devicePixelRatio": 2.625,
                "densityDpi": 420, "orientation": "portrait", "displayId": 0,
                "insetsCss": { "top": 0, "right": 0, "bottom": 0, "left": 0 } },
  "limits": { "maxMessageBytes": 16384, "maxHeldKeys": 16,
              "maxTextCodePoints": 64, "maxDelta": 2048,
              "maxWheel": 1200, "maxStorageValue": 65536 },
  "client": { "requestedCapabilities": ["text.unicode"] }
}
```

- `permissions` は**実効権限**（宣言 ∩ 承認 ∩ 実装）。
- `capabilities` はランタイムが実装する機能の全体であり、権限の付与ではありません。パッケージはこれを見て graceful degradation できます。
- `permissionDetails` は required/optional、開発者理由、ランタイム説明、承認・剥奪状態を区別して返します。
- `display` は `display.info` が承認され、ホスト config を受信済みの場合のみ含まれます。
- `signatureVerified` は署名の自己整合性のみを示し、publisher の信頼性ではありません。

## 7. メッセージの流れ

![???](https://raw.githubusercontent.com/wiki/KAKURITU-P/W2In/diagrams/protocol-ja-1.svg)

<details>
<summary>Mermaid ???</summary>

```text
sequenceDiagram
    participant P as Input (page)
    participant R as Runtime
    participant T as Transport
    participant H as Host
    P->>R: client.hello (protocolVersion 1)
    R-->>P: session.ready (permissions, capabilities, limits)
    R->>T: start()
    T->>H: connect / hello
    H-->>T: config
    R-->>P: display.config (if display.info granted)
    P->>R: key.down / pointer.move / ...
    R->>R: session, args, declaration, approval, capability, connection
    alt authorized
        R->>T: InputEvent
        T->>H: host frame
        R-->>P: {"ok": true}
    else rejected
        R-->>P: {"ok": false, "error": {...}}
    end
    P->>R: client.bye / session.disconnect
    R->>R: release all held input
    R->>T: flush + stop
```

</details>

## 8. サイズ制限の既知の不整合

`docs/19-specification-maturation.md` §19.15 が記録している現行の制限:

- クライアント → ランタイムの 1 メッセージ: **16 KiB**
- `storage.set` の value 上限: **64 KiB**
- document の text 上限: **256 KiB**
- ランタイム → Web のイベントには 16 KiB の同等チェックが無い

したがって、通常の JSON bridge では 64 KiB の保存値や 256 KiB の文書本文をクライアントから送れない一方、ランタイムは 256 KiB の document 結果をページへ送れます。**制限が一致していません。**

現行の実効上限を前提に設計してください。チャンク転送（`data.begin` / `data.chunk` / `data.end` / `data.cancel`）は提案であり、実装されていません。

## 9. レガシー TCP ではないこと

このプロトコルは W2IN のセッション層です。ホストとの TCP フレームは W2IN の仕様ではありません。参照アダプタの変換は[入力イベント](Input-Events)に記載しています。

## 次に読む

- [入力イベント](Input-Events)
- [権限と Host Services](Permissions-and-HostServices)
- [SDK リファレンス](SDK-Reference)
- [Runtime 開発](Runtime-Development)
