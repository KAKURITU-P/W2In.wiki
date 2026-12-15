# 最初の Input を作る

[English](First-Input-EN) | **日本語**

> **位置付け**: チュートリアル。W2IN 1.0（2026-12-15 制定）/ package 0.1 / protocol v1、参照コミット `e1abd50` に基づく。
> このページのコードは SDK（`sdk/w2in-sdk.js`）と manifest スキーマに照らして検証しています。検証方法は[ビルド・署名・デバッグ](Build-Sign-Debug)を参照してください。
> このチュートリアルは package `specVersion` 0.1・`protocolVersion` 1 を使います。W2IN 1.x ランタイムは 0.1 パッケージを形式・互換性の水準で受理します。参照実装は W2IN Box v1.0.0 です。

## 0. 作るもの

キーボードの `A`、`Shift+A`、Trackpad（1 本指で移動・タップ、2 本指でスクロール）、クリック、簡単な保存/読込を持つ小さな Input を作ります。

```
hello-input/
├── manifest.json
└── content/
    ├── index.html
    ├── style.css
    └── app.js
```

**必要なもの**

- テキストエディタ。
- `.w2in` を実行できる W2IN ランタイム。参照実装は Android 用の **W2IN Box** です（[W2IN Box](W2IN-Box)）。
- ZIP を作れるツール（Windows なら PowerShell の `Compress-Archive`）。
- **Android SDK は不要**です。Gradle も、このチュートリアルの「手動パッケージ」経路では不要です（[ツールチェーンなしの開発](No-Android-Toolchain)）。
- 署名や `inspect` を使う場合だけ JDK 17 と Gradle が必要です。

## 1. manifest.json を作る

`hello-input/manifest.json`:

```json
{
  "specVersion": "0.1",
  "id": "com.example.hello",
  "name": "Hello W2IN",
  "version": "0.1.0",
  "entry": "content/index.html",
  "description": "A small first Input: keys, trackpad, click and storage.",
  "publisher": { "id": "com.example", "name": "Example" },
  "developer": { "name": "Example", "contact": "dev@example.invalid" },
  "permissions": {
    "required": [
      { "id": "input.keyboard", "reason": "Send A and Shift+A." },
      { "id": "input.pointer", "reason": "Trackpad movement and clicks." },
      { "id": "input.scroll", "reason": "Two-finger scrolling." }
    ],
    "optional": [
      { "id": "storage.private", "reason": "Remember a short note." }
    ]
  },
  "protocol": { "min": 1, "max": 1 }
}
```

ポイント:

- `id` は `^[a-z][a-z0-9]*([._-][a-z0-9]+)*$`、3〜64 文字。
- `version` は SemVer（`0.1.0`）。
- `entry` はパッケージ内の安全な相対パスで、`.html`。
- `integrity` は省略できます。省略した場合はインストール時に**明示的なユーザー承認**が必要です。
- `permissions` は最小限にします。ここでは実際に使う 3 つを required、保存を optional にしています。

## 2. index.html を作る

`hello-input/content/index.html`:

```html
<!doctype html>
<html lang="ja">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
  <title>Hello W2IN</title>
  <link rel="stylesheet" href="style.css">
  <!-- SDK はランタイムが配信する。パッケージに同梱しない。 -->
  <script src="/__w2in/sdk.js"></script>
</head>
<body>
  <header>
    <strong>Hello W2IN</strong>
    <span id="transport" class="pill">transport: --</span>
  </header>

  <main>
    <section class="card">
      <h2>Keyboard</h2>
      <div class="row">
        <button id="send-a" type="button">A</button>
        <button id="send-shift-a" type="button">Shift + A</button>
      </div>
    </section>

    <section class="card">
      <h2>Trackpad</h2>
      <div id="pad" class="pad">1 finger: move / tap<br>2 fingers: scroll</div>
      <div class="row">
        <button id="click" type="button">Left click</button>
      </div>
    </section>

    <section class="card">
      <h2>Private storage</h2>
      <div class="row">
        <button id="save" type="button">Save time</button>
        <button id="load" type="button">Load</button>
      </div>
    </section>
  </main>

  <output id="log" class="log" aria-live="polite"></output>
  <script src="app.js"></script>
</body>
</html>
```

`/__w2in/sdk.js` はランタイムが配信する予約パスです。SDK を使わない場合はこの `<script>` を削り、`W2INNative.post()` に JSON を直接渡します（[SDK を使わない実装](Input-Development#5-sdk-を使わない実装)）。

## 3. style.css を作る

`hello-input/content/style.css`:

```css
:root {
  color-scheme: dark light;
  --bg: #101418;
  --card: #1b2229;
  --text: #e8edf2;
  --accent: #7cc4ff;
}

* { box-sizing: border-box; }

html, body {
  margin: 0;
  height: 100%;
  background: var(--bg);
  color: var(--text);
  font-family: system-ui, sans-serif;
}

body {
  display: flex;
  flex-direction: column;
  gap: 8px;
  padding: calc(8px + env(safe-area-inset-top))
           calc(8px + env(safe-area-inset-right))
           calc(8px + env(safe-area-inset-bottom))
           calc(8px + env(safe-area-inset-left));
}

header { display: flex; align-items: center; gap: 8px; }
main { flex: 1; display: grid; gap: 8px; align-content: start; }

.card {
  background: var(--card);
  border-radius: 10px;
  padding: 10px;
}
.card h2 { margin: 0 0 8px; font-size: 14px; font-weight: 600; }

.row { display: flex; flex-wrap: wrap; gap: 8px; }

button {
  min-height: 44px;
  min-width: 64px;
  padding: 0 14px;
  border: 1px solid #33414d;
  border-radius: 8px;
  background: #232d36;
  color: var(--text);
  font: inherit;
}
button:active { border-color: var(--accent); }

.pad {
  height: 140px;
  display: grid;
  place-items: center;
  text-align: center;
  border: 1px dashed #3b4a57;
  border-radius: 8px;
  touch-action: none;
  user-select: none;
}

.pill { margin-left: auto; font-size: 12px; opacity: .8; }

.log {
  max-height: 96px;
  overflow: auto;
  font: 12px/1.4 ui-monospace, monospace;
  white-space: pre-wrap;
  opacity: .85;
}
```

`touch-action: none` と `user-select: none` は Trackpad で pointer イベントを安定して受け取るために重要です。

## 4. app.js を作る

`hello-input/content/app.js`:

```js
(() => {
  'use strict';

  const logEl = document.getElementById('log');
  const transportEl = document.getElementById('transport');

  function log(message) {
    logEl.textContent = message + '\n' + logEl.textContent;
  }

  function report(label, ack) {
    if (ack && ack.ok) {
      log(label + ': ok');
    } else {
      const error = ack && ack.error;
      log(label + ': ' + (error ? error.code + (error.detail ? ' / ' + error.detail : '') : 'failed'));
    }
  }

  // --- セッション ---------------------------------------------------------
  W2IN.whenReady().then((session) => {
    log('ready: ' + session.package.name + ' ' + session.package.version);
    transportEl.textContent = 'transport: ' + session.transport.state;
  }).catch((error) => log('ready failed: ' + error.message));

  W2IN.on('transport', (event) => {
    transportEl.textContent = 'transport: ' + event.state;
  });
  W2IN.on('permissions', (event) => {
    log('permissions: ' + event.permissions.join(', '));
  });
  W2IN.on('released', (event) => {
    log('released: ' + event.count + ' (sent ' + event.sent + ')');
  });
  W2IN.on('error', (error) => {
    log('error: ' + error.code + (error.detail ? ' / ' + error.detail : ''));
  });

  // --- キーボード ---------------------------------------------------------
  document.getElementById('send-a').addEventListener('click', () => {
    report('A', W2IN.key.tap('A'));
  });

  document.getElementById('send-shift-a').addEventListener('click', () => {
    // chord は修飾キー down → キー tap → 修飾キー up（逆順）を行う。
    report('Shift+A', W2IN.key.chord(['SHIFT'], 'A'));
  });

  // --- Trackpad -----------------------------------------------------------
  const pad = document.getElementById('pad');
  const pointers = new Map();
  let travel = 0;
  let multi = false;

  pad.addEventListener('pointerdown', (event) => {
    pad.setPointerCapture(event.pointerId);
    pointers.set(event.pointerId, { x: event.clientX, y: event.clientY });
    if (pointers.size === 1) {
      travel = 0;
      multi = false;
    } else {
      multi = true;
    }
  });

  pad.addEventListener('pointermove', (event) => {
    const previous = pointers.get(event.pointerId);
    if (!previous) return;

    const dx = event.clientX - previous.x;
    const dy = event.clientY - previous.y;
    previous.x = event.clientX;
    previous.y = event.clientY;

    if (pointers.size === 1) {
      travel += Math.abs(dx) + Math.abs(dy);
      // W2IN ポインタ単位。ホストの感度は Input 側で補正しない。
      W2IN.pointer.move(dx, dy);
    } else if (pointers.size === 2) {
      W2IN.pointer.scroll(0, dy);
    }
  });

  function endPointer(event) {
    if (!pointers.has(event.pointerId)) return;
    pointers.delete(event.pointerId);
    if (pointers.size === 0 && !multi && travel < 8) {
      report('tap', W2IN.pointer.click('left'));
    }
  }

  pad.addEventListener('pointerup', endPointer);
  pad.addEventListener('pointercancel', endPointer);

  document.getElementById('click').addEventListener('click', () => {
    report('click', W2IN.pointer.click('left'));
  });

  // --- 保存領域 -----------------------------------------------------------
  document.getElementById('save').addEventListener('click', async () => {
    try {
      await W2IN.storage.set('last-seen', new Date().toISOString());
      log('saved');
    } catch (error) {
      log('save failed: ' + error.message);
    }
  });

  document.getElementById('load').addEventListener('click', async () => {
    try {
      log('loaded: ' + (await W2IN.storage.get('last-seen')));
    } catch (error) {
      log('load failed: ' + error.message);
    }
  });
})();
```

このコードで使っている SDK API は `whenReady`, `on`, `key.tap`, `key.chord`, `pointer.move`, `pointer.scroll`, `pointer.click`, `storage.get`, `storage.set` です。すべて[SDK リファレンス](SDK-Reference)に記載があります。

> **保持入力の注意**: SDK は `window` の `blur` で `releaseAll()` を呼びます。ランタイムもセッション終了・権限剥奪・画面遷移で保持入力を解放します。Input 側でボタンを押しっぱなしにする UI を作る場合は、`pointerup` / `pointercancel` / `visibilitychange` でも必ず up を送ってください（[保持入力の管理](Input-Examples#3-保持入力の管理)）。

## 5. パッケージにする（Gradle / Android SDK なし）

PowerShell で `hello-input` の**中身**を ZIP にします。親フォルダごと入れないでください。

```powershell
cd hello-input
Compress-Archive -Path .\manifest.json, .\content -DestinationPath ..\hello-input.zip -Force
Move-Item ..\hello-input.zip ..\hello-input.w2in -Force
```

確認:

```powershell
Add-Type -AssemblyName System.IO.Compression.FileSystem
[System.IO.Compression.ZipFile]::OpenRead((Resolve-Path ..\hello-input.w2in)).Entries |
  Select-Object FullName, Length
```

期待するエントリ:

```
manifest.json
content/index.html
content/style.css
content/app.js
```

`hello-input/manifest.json` のように親フォルダが入っていたら、`manifest.json` が ZIP のルートにないため、ランタイムはパッケージとして受け付けません。

## 6. W2IN Box に取り込む

1. **W2IN Box** を起動する。
2. 管理画面を開く（参照実装では Android の Back。空の Input 状態では管理画面が開く）。
3. **Import .w2in** から `hello-input.w2in` を選ぶ。
4. 承認画面を確認する。
   - パッケージ名 / ID / バージョン
   - 開発者の主張（検証されていないこと）
   - required / optional の権限と理由
   - パッケージ全体の SHA-256、署名の有無
   - リモート入力・自動化のリスク警告
5. required の 3 権限を承認し、`storage.private` は必要なら承認する。
6. Input を開始する。ホスト（WingRDP Display など）を接続してから操作する。

**期待される結果**

- ヘッダーに `transport: connected`（ホスト接続時）。
- `A` を押すとホストにキー A が届く。
- Trackpad を 1 本指で動かすとポインタが動き、短いタップで左クリック。
- 2 本指でスクロール。
- Save / Load が `storage.private` を往復する。

## 7. 失敗したとき

| 症状 | 確認すること |
| --- | --- |
| 取り込み時に拒否される | ZIP のルートに `manifest.json` があるか。`entry` のファイルがあるか。`..` や絶対パスがないか |
| `PERMISSION_NOT_DECLARED` | manifest に権限を宣言したか |
| `PERMISSION_DENIED` | 承認画面で権限を許可したか |
| `NOT_CONNECTED` | ホスト（Display）に接続しているか |
| `NOT_ACTIVE` | セッションが前面で hello 済みか |
| SDK が動かない | `/__w2in/sdk.js` を使っているか。`file://` で直接開いていないか |
| キーが残る | ホストを切断し、Input の `releaseAll()` または再接続で解放されるか確認 |

より詳しくは[トラブルシューティング](Troubleshooting)を参照してください。

## 8. 次の段階

- [Input 開発](Input-Development) — 権限を最小化する、エラーを扱う
- [SDK リファレンス](SDK-Reference) — すべての API
- [実装例](Input-Examples) — 保持入力、レスポンシブ、Trackpad
- [ビルド・署名・デバッグ](Build-Sign-Debug) — integrity と署名を付ける
