# SDK リファレンス

[English](SDK-Reference-EN) | **日本語**

> **位置付け**: 公式 SDK（`sdk/w2in-sdk.js` 0.1）の API リファレンス。SDK は**任意**で、規格は[プロトコル](Protocol)です。参照コミット `e985a50`。
> **注意**: SDK は権限を強制しません。すべての制限はランタイムが強制します。

## 1. 読み込み

```html
<script src="/__w2in/sdk.js"></script>
```

- `/__w2in/sdk.js` はランタイムが配信する予約パスです。SDK をパッケージに同梱しないでください。
- SDK のソースコメントと `.d.ts` の一部は `https://w2in.local/__w2in/sdk.js` と書いていますが、実際のパッケージ origin は `https://p-<hash>.w2in.local` で、開発者ガイドは相対パス `/__w2in/sdk.js` を使います。**相対パスを使ってください。**
- 読み込むと `window.W2IN` が公開されます。
- 型定義は `sdk/w2in-sdk.d.ts` にあります。
- SDK のバージョンは `W2IN.version`（`"0.1"`）で、`specVersion` とは別です。

## 2. プロパティ

| プロパティ | 型 | 意味 |
| --- | --- | --- |
| `W2IN.__sdk` | `true` | SDK であることの印 |
| `W2IN.version` | `string` | SDK バージョン（`"0.1"`） |
| `W2IN.codes` | `Record<string, number>` | 名前付きスキャンコード（`A`, `ENTER`, `SHIFT`, `F1` など） |
| `W2IN.ready` | `boolean` | `session.ready` を受信済みか |
| `W2IN.session` | `SessionReady \| null` | セッション情報 |
| `W2IN.display` | `DisplayConfig \| null` | ホスト表示設定（`display.info` 承認時） |
| `W2IN.transport` | `"disconnected" \| "connecting" \| "connected"` | トランスポート状態 |
| `W2IN.viewport` | `Viewport \| null` | 現在の viewport |
| `W2IN.permissions` | `string[]` | 実効権限のコピー |
| `W2IN.capabilities` | `string[]` | ランタイム能力のコピー |
| `W2IN.heldModifiers` | `number[]` | SDK が追跡している保持中の修飾キー |

プロパティは読み取り専用の getter です（配列はコピーを返します）。

## 3. イベント

```js
W2IN.on(type, callback);   // W2IN を返す
W2IN.off(type, callback?);  // W2IN を返す
```

### 対応イベント

| type | コールバック引数 | 説明 |
| --- | --- | --- |
| `ready` | `SessionReady` | `session.ready` 受信時。購読が遅い場合は即時再生 |
| `session` | `SessionReady` | `ready` と同じ |
| `config` | `DisplayConfig & {v,type}` | `display.config` 受信時 |
| `transport` | `TransportStateEvent` | 接続状態の変化 |
| `viewport` | `Viewport & {v,type}` | `viewport.changed` |
| `permissions` | `PermissionsChangedEvent` | 承認・剥奪 |
| `capabilities` | `string[]` | ランタイム能力リスト（SDK レベルの派生イベント） |
| `released` | `InputReleasedEvent` | 一括解放 |
| `storage` | `StorageValueEvent \| StorageAckEvent` | 保存応答 |
| `document` | `DocumentResultEvent` | 文書操作の結果 |
| `error` | `W2inErrorEvent` | 拒否・失敗 |
| `pong` | `PongEvent` | `ping` 応答 |
| `*` | `(type, payload)` | すべてのイベント |

> **補足**: `capabilities` は `session.ready.capabilities` から SDK が派生して発火するイベントで、`W2inEvents` に `capabilities: string[]` として宣言されています（`sdk/w2in-sdk.d.ts`）。プロトコル上に `capabilities` という独立したワイヤメッセージ種別はありません。

### イベントの流れ

`session.ready` は `ready` / `session` / `permissions` / `capabilities` を発火します。`permissions.changed` は `permissions` を発火します。`storage.value` / `storage.ack` は `storage`、`document.result` は `document`、`error` は `error` も発火します。

## 4. キーボード

```js
W2IN.key.down(code, extended?);   // Ack
W2IN.key.up(code, extended?);     // Ack
W2IN.key.tap(code, extended?);    // Ack: down + up
W2IN.key.chord(modifiers, code);  // Ack: mods down → tap → mods up (reverse)
W2IN.text(value);                // Ack
```

- `code`: 数値（0..127）または `W2IN.codes` の名前（`"A"`, `"SHIFT"`, `"ENTER"` など）。数値文字列も可。
- `extended` を省略すると、SDK の E0 テーブル（Delete、矢印、PageUp/PageDown、Home/End、Win）を適用。
- `chord` の `modifiers` は配列。既に保持中の修飾キーは再度押しません。
- `text` は文字列を 1 メッセージで送ります。ランタイムが検証・変換します（印刷可能 BMP、最大 64 コードポイント）。
- 成功した `down` は `heldModifiers` に記録され、`up` で減ります。

## 5. ポインタ

```js
W2IN.pointer.move(dx, dy);        // Ack: 整数に丸める
W2IN.pointer.button(button, down); // Ack: "left" | "right"
W2IN.pointer.click(button);       // Ack
W2IN.pointer.scroll(dx, dy);      // Ack: 整数に丸める
W2IN.pointer.wheel(dx, dy);       // scroll の別名
```

- `dx` / `dy`: 各 ±2048（`move`）、±1200（`scroll`）。
- `button` は `"left"` / `"right"`。それ以外は `"left"` に正規化。
- SDK は transport やホストの感度を適用しません（[入力イベント](Input-Events)）。

## 6. 表示・制御

```js
W2IN.displayTouch(enabled);  // Ack: input.display-touch 権限
W2IN.releaseAll();           // Ack: 保持入力をすべて解放
W2IN.disconnect();           // Ack: 解放 → disconnect → flush → 停止
```

`releaseAll()` は SDK の `heldModifiers` もクリアします。

## 7. 保存

```js
await W2IN.storage.set(key, value);  // Promise<true>
const value = await W2IN.storage.get(key); // Promise<string | null>
```

- `key`: `^[A-Za-z0-9._-]{1,64}$`
- `value`: 文字列。最大 64 KiB（ただし 16 KiB のメッセージ上限に注意）
- SDK のタイムアウトは 5 秒。
- 失敗時は `Error` で reject。

## 8. 文書

```js
const result = await W2IN.document.open({ mimeTypes: ['application/json'] });
// result: DocumentResultEvent

await W2IN.document.save(text, {
  suggestedName: 'preset.json',
  mimeType: 'application/json'
});
```

- `open(options?)`: `mimeTypes?: string[]`, `timeoutMs?: number`
- `save(text, options?)`: `suggestedName?`, `mimeType?`, `timeoutMs?`
- 既定のタイムアウトは 120 秒。
- 権限: `storage.document`。ユーザー操作が必要。
- 結果は `DocumentResultEvent`（`action`, `ok`, `cancelled`, `name?`, `mimeType?`, `text?`, `size?`, `error?`）。
- キャンセルやエラーは reject されます。`cancelled` を確認してください。

## 9. 触覚・クリップボード・共有

```js
W2IN.haptic.play(effect);          // "tick" | "tap" | "long-press" | "confirm" | "reject"
W2IN.clipboard.write(text);        // 書き込みのみ
W2IN.share.text(text, subject?);   // 共有 UI
```

- それぞれ `feedback.haptic`、`clipboard.write`、`system.share` 権限が必要です。
- 前面セッションでのみ動作します。
- クリップボードの読み取り API はありません。
- 共有はテキストと件名だけです。

## 10. ヘルパー

```js
W2IN.whenReady();              // Promise<SessionReady>
W2IN.hasPermission(id);        // boolean
W2IN.isExtended(code);         // boolean: E0 テーブルに含まれるか
```

`whenReady()` は既に ready なら即座に解決し、そうでなければ `ready` を待ちます。

## 11. Ack とエラー

すべての入力系メソッドは同期的な `Ack` を返します。

```ts
type Ack =
  | { ok: true; error?: undefined }
  | { ok: false; error: W2inErrorInfo };
```

```js
const ack = W2IN.key.down('A');
if (!ack.ok) {
  console.warn(ack.error.code, ack.error.permission, ack.error.detail);
  W2IN.key.up('A'); // 必要なら自分で後始末する
}
```

- SDK 内でブリッジが無い場合は `bridge_unavailable`、JSON 解析失敗は `bridge_error` / `empty_ack` を返します。
- `ok:true` はランタイムの受理であり、ホスト到達の保証ではありません。

## 12. 制限（ランタイムが強制）

| 項目 | 値 |
| --- | --- |
| 1 メッセージ | 16 KiB |
| レート | 400 msg/s、バースト 200 |
| 保持キー | 16 |
| 保持ボタン | 2 |
| テキスト | 64 コードポイント |
| ポインタ移動 | ±2048 |
| ホイール | ±1200 |
| 保存 value | 64 KiB、合計 256 KiB |
| 文書 | 256 KiB |

`session.ready.limits` に実行時の値が入ります（実装により追加フィールドあり）。

## 13. サンプル

```js
W2IN.on('ready', (session) => {
  console.log('spec', session.specVersion, 'protocol', session.protocolVersion);
  console.log('granted', session.permissions);
});

document.querySelector('#enter').addEventListener('click', () => {
  W2IN.key.tap('ENTER');
});

document.querySelector('#ctrl-c').addEventListener('click', () => {
  W2IN.key.chord(['CTRL'], 'C');
});
```

## 14. API ?????????????

??????? API ??????????????????????????????????????????`document` / `clipboard` / `share` ??????????????????????

| API | ?? | ??? | ???? |
| --- | --- | --- | --- |
| `key.down(code, extended?)` | ??????????/????????? | `Ack` | `input.keyboard` |
| `key.up(code, extended?)` | ?? | `Ack` | `input.keyboard` |
| `key.tap(code, extended?)` | ?? | `Ack` | `input.keyboard` |
| `key.chord(modifiers, code)` | ?????????? | `Ack` | `input.keyboard` |
| `text(value)` | ?????? 64 ???????? | `Ack` | `input.text` |
| `pointer.move(dx, dy)` | ????2048? | `Ack` | `input.pointer` |
| `pointer.button(button, down)` | `"left"`/`"right"`???? | `Ack` | `input.pointer` |
| `pointer.click(button)` | `"left"`/`"right"` | `Ack` | `input.pointer` |
| `pointer.scroll(dx, dy)` / `pointer.wheel` | ????1200? | `Ack` | `input.scroll` |
| `displayTouch(enabled)` | ??? | `Ack` | `input.display-touch` |
| `releaseAll()` | ? | `Ack` | ?? |
| `disconnect()` | ? | `Ack` | `session.disconnect` |
| `storage.get(key)` | `^[A-Za-z0-9._-]{1,64}$` | `Promise<string \| null>` | `storage.private` |
| `storage.set(key, value)` | ?????? | `Promise<true>` | `storage.private` |
| `document.open(options?)` | `{mimeTypes?, timeoutMs?}` | `Promise<DocumentResultEvent>` | `storage.document` |
| `document.save(text, options?)` | ????`{suggestedName?, mimeType?, timeoutMs?}` | `Promise<DocumentResultEvent>` | `storage.document` |
| `haptic.play(effect)` | `tick`/`tap`/`long-press`/`confirm`/`reject` | `Ack` | `feedback.haptic` |
| `clipboard.write(text)` | ?????? 8 KiB? | `Ack` | `clipboard.write` |
| `share.text(text, subject?)` | ?????? | `Ack` | `system.share` |
| `whenReady()` | ? | `Promise<SessionReady>` | ?? |
| `hasPermission(id)` | ?? ID | `boolean` | ?? |
| `isExtended(code)` | ??????? | `boolean` | ?? |
| `on(type, cb)` / `off(type, cb?)` | ???????? | `W2IN` | ?? |

## 次に読む

- [Input 開発](Input-Development)
- [実装例](Input-Examples)
- [セッション・プロトコル](Protocol)
