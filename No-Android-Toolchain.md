# Android SDK / Gradle を使わずに開発する

[English](No-Android-Toolchain-EN) | **日本語**

> **位置付け**: 実践ガイド。Input の**制作**と**パッケージ化**は Android のビルド環境を必要としません。実行には W2IN ランタイムが必要です。参照コミット `e1abd50`。

## 1. 結論

| 作業 | 最低限必要なもの | Android SDK | Gradle |
| --- | --- | --- | --- |
| HTML/CSS/JS を書く | エディタ | 不要 | 不要 |
| `.w2in`（ZIP）を作る | ZIP ツール | 不要 | 不要 |
| manifest を検証する | Python + `jsonschema`（任意） | 不要 | 不要 |
| ブラウザで UI を試す | ブラウザ（モック bridge） | 不要 | 不要 |
| 実際に入力する | W2IN ランタイム（例: W2IN Box） | Box の導入には不要（APK を入れるだけ） | 不要 |
| integrity / 署名を付ける | JDK 17 + リポジトリの `tools`（Gradle） | リポジトリ構成により要/不要 | **必要** |
| W2IN Box を自分でビルドする | JDK 17、Android SDK 34、Gradle 8.7 | **必要** | **必要** |

つまり、**Input 作者**は Android SDK も Gradle も使わずに始められます。W2IN Box 自体をビルドする場合だけ Android ツールチェーンが必要です。

## 2. 作業フォルダ

```
my-input/
├── manifest.json
└── content/
    ├── index.html
    ├── app.js
    └── style.css
```

`content/` は慣例であり、必須のディレクトリ名ではありません（[パッケージ形式](Package-Format)）。

## 3. manifest を書く

最小構成の例:

```json
{
  "specVersion": "0.1",
  "id": "com.example.myinput",
  "name": "My Input",
  "version": "0.1.0",
  "entry": "content/index.html",
  "description": "What this Input does.",
  "permissions": {
    "required": [{ "id": "input.keyboard", "reason": "Main keys." }]
  },
  "protocol": { "min": 1, "max": 1 }
}
```

- `integrity` を**省略**すると、インストール時に明示的な承認が必要になります（`MAY`。ユーザーが承認すれば未署名・整合性なしでもインストール可能）。
- `integrity` を付ける場合は、`manifest.json` と `META-INF/` を除く全ファイルを**過不足なく**列挙し、正しい SHA-256 を入れる必要があります。手作業では間違えやすいため、後述のツールかスクリプトを使います。

## 4. ZIP を作る

### PowerShell

```powershell
cd my-input
Compress-Archive -Path .\manifest.json, .\content -DestinationPath ..\my-input.zip -Force
Move-Item ..\my-input.zip ..\my-input.w2in -Force
```

### Python（標準ライブラリのみ）

```python
from pathlib import Path
from zipfile import ZIP_DEFLATED, ZipFile

root = Path("my-input")
out = Path("my-input.w2in")
with ZipFile(out, "w", ZIP_DEFLATED) as zf:
    for path in sorted(root.rglob("*")):
        if path.is_file():
            zf.write(path, path.relative_to(root).as_posix())
print(out.resolve())
```

`manifest.json` が ZIP の**ルート**に来ることが重要です。親フォルダを含めないでください。

## 5. manifest とメッセージを検証する

リポジトリのスキーマを使えます（Android は不要）。

```powershell
python -c "import json, jsonschema; s=json.load(open('schemas/manifest.schema.json', encoding='utf-8')); m=json.load(open('my-input/manifest.json', encoding='utf-8')); jsonschema.validate(m, s); print('manifest OK')"
```

`schemas/` は W2IN リポジトリにあります。手元に `jsonschema` が無い場合は `python -m pip install jsonschema` などで導入できます（環境によります）。

プロトコル・メッセージの検証:

```powershell
python -c "import json, jsonschema; s=json.load(open('schemas/protocol.schema.json', encoding='utf-8')); m={'v':1,'type':'key.down','code':30}; jsonschema.validate(m, s); print('message OK')"
```

## 6. ブラウザで UI を試す（モック）

W2IN SDK は `W2INNative.post()` が無いとログを出して終わります。ローカルで UI を確認したい場合は、**テスト用の**モックを page の前に読み込みます。これは配布パッケージに入れないでください。

`mock.js`:

```js
// Test-only mock. Do not ship this in a .w2in package.
(() => {
  const sent = [];
  window.__sent = sent;

  window.W2INNative = {
    log: (message) => console.log('[W2IN]', message),
    post: (json) => {
      const message = JSON.parse(json);
      sent.push(message);

      // Minimal asynchronous runtime events for local UI testing.
      if (message.type === 'client.hello') {
        setTimeout(() => {
          window.W2IN._native(JSON.stringify({
            v: 1,
            type: 'session.ready',
            sessionId: '00000000-0000-4000-8000-000000000000',
            protocolVersion: 1,
            specVersion: '0.1',
            package: {
              id: 'com.example.myinput', name: 'My Input', version: '0.1.0',
              publisherId: null, publisherName: null,
              manifestSha256: '0'.repeat(64), packageSha256: '0'.repeat(64),
              signatureVerified: false, signerKeyId: null
            },
            transport: { kind: 'mock', state: 'connected' },
            capabilities: ['input.keyboard', 'input.pointer', 'input.scroll', 'input.text'],
            permissions: ['input.keyboard', 'input.pointer', 'input.scroll', 'input.text'],
            requestedPermissions: ['input.keyboard', 'input.pointer', 'input.scroll', 'input.text'],
            requiredPermissions: ['input.keyboard'],
            optionalPermissions: [],
            permissionDetails: [],
            viewport: {
              widthCss: window.innerWidth, heightCss: window.innerHeight,
              devicePixelRatio: window.devicePixelRatio || 1, densityDpi: 160,
              orientation: 'portrait', displayId: 0,
              insetsCss: { top: 0, right: 0, bottom: 0, left: 0 }
            },
            limits: { maxMessageBytes: 16384, maxHeldKeys: 16, maxTextCodePoints: 64, maxDelta: 2048, maxWheel: 1200, maxStorageValue: 65536 }
          }));
        }, 0);
      }

      if (message.type === 'storage.set') {
        localStorage.setItem('mock:' + message.key, message.value);
        setTimeout(() => window.W2IN._native(JSON.stringify({
          v: 1, type: 'storage.ack', requestId: message.requestId, ok: true, key: message.key
        })), 0);
      }

      if (message.type === 'storage.get') {
        const value = localStorage.getItem('mock:' + message.key);
        setTimeout(() => window.W2IN._native(JSON.stringify({
          v: 1, type: 'storage.value', requestId: message.requestId, key: message.key, value
        })), 0);
      }

      return JSON.stringify({ ok: true });
    }
  };
})();
```

`index.html` の SDK より前に読み込みます。

```html
<script src="mock.js"></script>
<script src="/__w2in/sdk.js"></script>
```

`/__w2in/sdk.js` はランタイム配信パスなので、ローカルでは `sdk/w2in-sdk.js` を同じ場所に置くか、次のように差し替えます。

```html
<script src="../sdk/w2in-sdk.js"></script>
```

`mock.js` はテスト用に `W2INNative.post` を実装し、SDK の内部受信口 `W2IN._native` でイベントを返します。`_native` は公開 API ではありません。モックは権限・セッション・台帳・制限を**強制しません**。実際の検証は必ず W2IN ランタイムで行ってください。

## 7. integrity / 署名を付ける場合

リポジトリの `tools` は Gradle タスクです。

```powershell
.\gradlew.bat :tools:run --args="keygen tools/keys com.example.myinput"
.\gradlew.bat :tools:run --args="build my-input dist/my-input.w2in --key tools/keys/com.example.myinput.private --key-id com.example.myinput"
.\gradlew.bat :tools:run --args="inspect dist/my-input.w2in"
```

- 秘密鍵は `tools/keys/<keyId>.private`、公開鍵は `<keyId>.public` に作られます。**秘密鍵はコミットしないでください。**
- `build` は `integrity` を再計算して上書きし、鍵指定時は manifest のバイト列に Ed25519 署名します。
- この Gradle 経路は JDK 17 と Gradle を使います。Android SDK の要否はリポジトリの構成に依存します。Input のパッケージ化だけなら、Android モジュールをビルドしないタスクです。

## 8. 実行する

1. 任意の W2IN ランタイムを用意する。参照実装は W2IN Box（APK）。
2. `.w2in` を取り込む。
3. 承認画面で権限を確認する。
4. ホストに接続して入力する。

W2IN Box の導入は[W2IN Box](W2IN-Box)を参照してください。

## 9. できないこと（正直な境界）

- Android SDK なしでは **W2IN Box の APK をビルド**できません。
- debug ビルド専用の `grant_all` / `eval_js` などは、自分で debug APK を作る場合だけ使えます。Release には経路がありません。
- ブラウザのモックは WebView の挙動・CSP・origin 分離を再現しません。
- 署名付きパッケージを手作業で作る場合は、manifest のバイト列に正確に署名する必要があります。公式ツールを使う方法を推奨します。

## 次に読む

- [最初の Input](First-Input)
- [Input 開発](Input-Development)
- [ビルド・署名・デバッグ](Build-Sign-Debug)
