# Input 開発

[English](Input-Development-EN) | **日本語**

> **位置付け**: 開発者ガイド。W2IN 1.0（2026-12-15 制定）/ package 0.1 / protocol v1。規範は `spec/01-overview.md`、`spec/02-protocol.md`、`spec/07-web-environment.md`。参考: `docs/17-input-developer-guide.md`。参照コミット `e1abd50`。
> **凡例**: MUST / SHOULD / MAY は規格要件。「参照実装」は W2IN Box の挙動。

## 1. Input とは

Input は次のものを含む `.w2in` パッケージです。

- `manifest.json`
- `manifest.entry` が指す HTML
- 任意の CSS、JavaScript、画像、フォントなど
- 任意の `META-INF/publisher.json` + `publisher.sig` 署名

Input は制限された HTML 実行環境で動きます。生の RDP、Android の入力注入、ファイルシステム全体、任意のネットワークソケット、他パッケージの保存領域、RDP 資格情報にはアクセスできません。

## 2. プロジェクト構成

```
my-input/
├── manifest.json
└── content/
    ├── index.html
    ├── app.js
    └── style.css
```

`content/` は慣例で、必須ではありません。entry は `.html` で、パッケージ内の安全な相対パスに置きます。

## 3. HTML の基本

```html
<!doctype html>
<html lang="ja">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
  <title>My Input</title>
  <link rel="stylesheet" href="style.css">
  <script src="/__w2in/sdk.js"></script>
</head>
<body>
  <main id="app">
    <button id="key-a" type="button">A</button>
    <div id="pad" class="pad">Trackpad</div>
  </main>
  <script src="app.js"></script>
</body>
</html>
```

- `/__w2in/sdk.js` はランタイムが配信する予約パスです。SDK をパッケージに同梱しないでください。
- SDK を使わない場合はこの行を削除し、`W2INNative.post()` を直接使います（下記）。
- `viewport-fit=cover` と CSS の `env(safe-area-inset-*)` でノッチ・システムバーを扱えます。
- ネイティブの `alert` / `confirm` / `prompt` は信頼 UI の偽装に使えるため、ランタイムは拒否するべきです（SHOULD）。HTML の `<dialog>` と CSS のポップアップを使ってください（ランタイムは `<dialog>` をサポートする MUST）。

## 4. SDK を使う

SDK は `window.W2IN` を公開します。

```js
W2IN.whenReady().then((session) => {
  console.log(session.package.name, session.permissions);
});

W2IN.on('error', (error) => {
  console.warn(error.code, error.detail);
});

document.querySelector('#key-a').addEventListener('click', () => {
  W2IN.key.tap('A');
});
```

- SDK は便利なラッパーであり、**権限を強制しません**。強制はランタイムの責任です。
- SDK の API は権限が無くても存在します。呼び出しごとに ack を確認してください。
- API の全一覧は [SDK リファレンス](SDK-Reference)。

## 5. SDK を使わない実装

規格はメッセージ・プロトコルであり、SDK は任意です。次の条件を守れば独自クライアントを使えます。

- `client.hello` を最初の入力より前に送る。
- 1 メッセージ = 1 JSON オブジェクト、UTF-8、16 KiB 以内。
- ack を確認し、エラーを無視しない。
- down したキー・ボタンは必ず up する。
- 権限・セッション・範囲の検証はランタイムに任せる（クライアント側の検証は補助）。

最小例:

```js
(() => {
  'use strict';

  function post(message) {
    message.v = 1;
    if (!window.W2INNative || typeof window.W2INNative.post !== 'function') {
      return { ok: false, error: { code: 'bridge_unavailable' } };
    }
    return JSON.parse(window.W2INNative.post(JSON.stringify(message)));
  }

  // hello が成功すると、非同期で session.ready が W2INNative 経由で届く。
  const hello = post({ type: 'client.hello', protocolVersion: 1, capabilities: ['text.unicode'] });
  if (!hello.ok) console.warn('hello failed', hello.error);

  const down = post({ type: 'key.down', code: 30 });   // A
  if (down.ok) {
    post({ type: 'key.up', code: 30 });
  }
})();
```

`W2INNative` は実行環境が提供するブリッジです。通常のブラウザには存在しません。

> **受信イベント**: ランタイム → クライアントのイベントは `W2INNative` の実装がページへ渡します。参照実装では SDK の `W2IN._native(raw)` が処理します。独自クライアントでは、実行環境の受信口（ブリッジや `postMessage`）を自分で実装する必要があります。正確な形は[プロトコル](Protocol)を参照してください。

## 6. 権限を最小化する

- 実際に使う権限だけを宣言する。
- `required` は Input の主要機能に、`optional` は補助機能にする。
- 各権限に具体的な `reason` を書く（SHOULD）。
- 権限が拒否されても動くように graceful degradation する。
- `input.*` は自動化の可能性を含む。マクロ・自動入力を隠さない。
- `storage.private` に秘密を保存しない。

## 7. エラーを扱う

ack は次の形です。

```json
{ "ok": true }
```

```json
{ "ok": false, "error": { "code": "PERMISSION_DENIED", "permission": "input.keyboard", "message": "..." } }
```

- `ok:true` はランタイムの受理であり、ホスト到達の保証ではありません。
- `PERMISSION_DENIED` / `PERMISSION_REVOKED` はセッションを終了させません。UI を継続してください。
- `NOT_CONNECTED` はホスト未接続。
- `NOT_ACTIVE` は前面でない、停止、未ハンドシェイク。
- `INVALID_ARGUMENT` は `detail` を見る（例: `invalid_scancode`, `input_limit`, `text_unsupported`）。
- 非同期の `error` イベントも購読する。
- 拒否された操作をリトライし続けない（レート制限に当たる）。

## 8. 修飾キーと保持入力

- 修飾キーは明示的に down/up する。ランタイムはフラグを合成しない。
- `W2IN.key.chord(['SHIFT'], 'A')` は修飾キー down → A tap → 修飾キー up を行う。
- ボタンを保持する UI では、`pointerup`、`pointercancel`、`blur`、`visibilitychange` で必ず up する。
- `input.released` イベントでランタイムが解放したことを知れる。
- `window` の `blur` で SDK が `releaseAll()` を呼ぶ。

詳細は[実装例](Input-Examples)。

## 9. レスポンシブ設計

- CSS px を基準にする。端末の物理 px を仮定しない。
- `insetsCss` / `env(safe-area-inset-*)` を使う。
- `viewport.changed` を購読し、回転・分割・IME に追従する。
- 固定の LG WING サイズや Box のヘッダー高さをハードコードしない。
- 27:31 のような比率はホスト画面の標準例であり、Input の必須サイズではない。
- 小画面・横向きでも操作できるようにする。
- タッチ target は十分な大きさにする（目安 44 CSS px）。

## 10. Input 作者のセキュリティ規則

- 生の Android API、Intent、ソケット、ファイルシステムを期待しない。
- WebView やパッケージ origin からの脱出を試みない。
- 他パッケージの ID を使ってその保存領域を継承しようとしない。
- `publisher` と `developer` は主張であり、認証ではないと理解する。
- ホストはパッケージ内容を untrusted とみなす。
- preset は小さく保ち、取り込んだ JSON を適用前に検証する。
- タイマーでホスト API を連打しない。
- RDP 資格情報・トークン・Cookie を保存しない。

## 11. リポジトリ非依存の開発

Input プロジェクトは W2IN の Android アプリのソースを必要としません。利用できるもの:

- `sdk/w2in-sdk.js` と `sdk/w2in-sdk.d.ts`
- `schemas/manifest.schema.json` と `schemas/protocol.schema.json`
- `tools` の build / inspect（Gradle）
- `packages/minimal/` テンプレート
- `spec/01-overview.md` と `spec/02-protocol.md`

公式 VN/FX の開発は [W2In-Pads](https://github.com/KAKURITU-P/W2In-Pads) が行います。公式 Input はランタイムの特権を持たず、第三者 Input と同じ公開仕様を使います。

## 12. 適合性の表明

実際に実装した機能についてだけ表明してください。

- 「W2IN 1.0 package、プロトコル v1、キーボードとポインタを実装」
- 「W2IN パッケージをサポートするが `input.display-touch` は非対応」
- 0.1 の機能だけを使う場合は `specVersion` 0.1・protocol 1 を宣言すると、0.1 と 1.x の両方のランタイムで動くことを狙えます（1.x は 0.1 パッケージを形式・互換性の水準で受理する）。

規範は[仕様の概要](Specification-Overview)と[プロトコル](Protocol)を参照してください。

## 次に読む

- [SDK リファレンス](SDK-Reference)
- [実装例](Input-Examples)
- [ビルド・署名・デバッグ](Build-Sign-Debug)
- [ツールチェーンなしの開発](No-Android-Toolchain)
