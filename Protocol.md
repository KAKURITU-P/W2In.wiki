# セッション・プロトコル v1

[English](Protocol-EN) | **日本語**

> **位置付け**: 規格解説。規範原本は `spec/02-protocol.md` と `schemas/protocol.schema.json`。数値の正は `runtime-core/.../Protocol.kt`。参照コミット `e1abd50`。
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
- 個別ペイロードの上限（`storage.set` 64 KiB、document 256 KiB など）はメッセージ上限を置き換えない。実効上限は両者の最小値（§8）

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

![構成図](https://raw.githubusercontent.com/wiki/KAKURITU-P/W2In/diagrams/protocol-ja-1.svg)

<details>
<summary>Mermaid ソース</summary>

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

## 8. サイズ上限の契約

`spec/02-protocol.md` §4.9 より。W2IN は「メッセージ全体」と「個別ペイロード」を区別します。

| 層 | 上限 | 単位 | 適用 |
| --- | --- | --- | --- |
| 制御メッセージ全体 | 16 KiB | UTF-8 JSON バイト列 | 双方向。大容量ペイロードを持つイベントを除く |
| storage value | 64 KiB | デコード後の UTF-8 | 1 キー。パッケージ合計 256 KiB |
| document text | 256 KiB | デコード後の UTF-8 | open 結果・save 要求 |
| clipboard text | 8 KiB | デコード後の UTF-8 | `clipboard.write` |
| share text | 16 KiB | デコード後の UTF-8 | `share.text` |
| text | 64 コードポイント | Unicode | `text` |

- **ペイロード上限はメッセージ上限を置き換えません。** 実効ペイロードは「メッセージ上限 − エンベロープ − JSON エスケープによる増加」以下です。
- 上限は常に**エンコード後の UTF-8 バイト数**で数えます。文字数ではありません。日本語は 1 文字 3 バイトです。
- `requestId`、`key`、`suggestedName`、`mimeType`、`subject` などのメタデータもメッセージ予算を消費します。
- `session.ready.limits` の値は**上限**であり、1 メッセージで同時に達成できることを意味しません。`maxMessageBytes` と併記して解釈してください。
- Web → Runtime は両方の上限の最小値。Runtime → Web の制御メッセージは 16 KiB 以下（MUST）、大容量ペイロードを持つイベントは対応するペイロード上限以下（MUST）。
- 読み込み可能だが書き戻せないデータがあり得ます（64 KiB の storage 値、256 KiB の document）。Runtime は黙って切り捨ててはなりません（MUST NOT）。パッケージはキー分割・エクスポート・ホストの保存 UI などで扱わなければなりません（MUST）。
- 上限超過は `message_too_large`（メッセージ全体）または `INVALID_ARGUMENT` + `detail`（ペイロード）。セッション・入力・RDP は終了しません。
- チャンク転送は 1.0 の必須ではありません。`docs/22-message-transfer-design.md` は 1.0 後の提案です。

## 9. レガシー TCP ではないこと

このプロトコルは W2IN のセッション層です。ホストとの TCP フレームは W2IN の仕様ではありません。参照アダプタの変換は[入力イベント](Input-Events)に記載しています。

## 10. ack と非同期イベントの契約

`spec/02-protocol.md` §4.13 より。

- Web → Runtime の各メッセージは、受理・拒否にかかわらず同期 ack を 1 つ返す（MUST）。
- ack は W2IN API 境界の契約であり、下位トランスポートの性質ではない。非同期チャネルの場合、Runtime または Runtime 提供のアダプタが ack と `requestId` の対応を境界で提供する（MUST）。ack を提供できない生の非同期チャネルは v1 のメッセージチャネルではない。
- ack は「Runtime が受理または拒否した」ことだけを意味する。ホスト到達・RDP 反映・非同期処理の完了を意味しない。
- 要求と非同期結果の対応: `client.hello` → `session.ready`、`ping` → `pong`、`storage.get` → `storage.value`、`storage.set` → `storage.ack`、`document.open/save` → `document.result`、`input.releaseAll` → `input.released`。
- ack と非同期イベントの順序は保証しない。`requestId` で対応付け、順序に依存してはならない（MUST）。
- 同じ `requestId` の最終結果は 1 回だけ（MUST）。未知の `requestId` は無視する（MUST）。
- セッション世代とページの active 状態を確認して配送する（MUST）。旧世代のイベントを新しいページへ配送してはならない（MUST NOT）。
- `session.disconnect` 後、その世代の非同期イベントを送ってはならない（MUST）。

## 11. capability の扱い

`spec/02-protocol.md` §4.11 より。

- capability は v1 では**不透明な文字列**。完全一致で feature detection する（MUST）。未知の capability は無視する（MUST）。
- capability は権限付与ではない。`input.keyboard` capability があっても権限が付与されたことにはならない。
- v1 では権限名、プロトコル機能（`text.unicode`）、transport 名（`transport.legacy-tcp-v1`）が混在し得る。名前空間は未整理。
- `client.hello.capabilities` はクライアントの自己申告であり、権限でも Runtime の保証でもない。
- 将来の名前空間・登録規則は提案（`docs/19` §19.9）。

## 12. 必須フィールドと既定値

`spec/02-protocol.md` §4.12 より。

| メッセージ | フィールド | Schema | v1 参照実装 | 1.0 の扱い |
| --- | --- | --- | --- | --- |
| `pointer.button` | `down` | 必須 | 省略時 `false` | パッケージは明示する（SHOULD）。Runtime は v1 互換の既定値を維持してよい（MAY） |
| `display.touch` | `enabled` | 必須 | 省略時 `true` | 同左 |

- Runtime は上記以外の既定値を独自に作ってはならない（MUST NOT）。
- Schema は必須、Runtime が寛容という状態は意図的な v1 の差として記録されている。

## 13. エラーコードと detail

`spec/02-protocol.md` §4.10 より。

- `error.code` は主要な種別、`error.detail` は補助的な詳細。
- v1 の `code` には歴史的に detail 値も入っている。`schemas/protocol.schema.json` に列挙された値は受け入れなければならない（MUST）。
- 新しい値は追加してよい（MAY）。既存値の削除・意味変更は protocol の major 変更を必要とする。
- パッケージは未知の `code` / `detail` を安全に無視し、ログに記録すべきである（SHOULD）。

## 次に読む

- [入力イベント](Input-Events)
- [権限と Host Services](Permissions-and-HostServices)
- [SDK リファレンス](SDK-Reference)
- [Runtime 開発](Runtime-Development)
