# .w2in パッケージ形式

[English](Package-Format-EN) | **日本語**

> **位置付け**: 規格解説。規範原本は `spec/03-package-format.md` と `schemas/manifest.schema.json`。参照コミット `e1abd50`。
> **凡例**: MUST / SHOULD / MAY は規格要件。「参照実装」は W2IN Box の挙動。

## 1. .w2in とは

`.w2in` は **ZIP** です。拡張子以外に独自ヘッダはありません。

最小構成は次の 2 つだけです。

- `manifest.json`（ルート直下）
- `manifest.entry` が指す HTML ファイル

```
sample.w2in
├── manifest.json              (必須、ルート直下)
├── content/
│   ├── index.html             (entry)
│   ├── app.js
│   └── style.css
└── META-INF/                  (任意)
    ├── publisher.json
    └── publisher.sig
```

- `content/` は参照パッケージの**慣例**であり、必須のディレクトリ名ではありません。entry と資産は任意の安全な相対パスに置けます。
- `META-INF/` は署名メタデータ用、`.w2in/` は展開後のランタイムメタデータ用、`__w2in/` はランタイム配信 SDK 用として**予約**されています。パッケージ内に `.w2in/` や `__w2in/` を含めてはなりません。
- ディレクトリエントリは許可されますが内容を持ちません。
- 重複エントリ、`..`、絶対パス、`\`、`:`、NUL を含むパスは拒否されます。

## 2. 制限値

| 項目 | 上限 |
| --- | --- |
| `.w2in` ファイルサイズ | 8 MiB |
| 展開後合計 | 32 MiB |
| 1 エントリ | 8 MiB |
| ZIP エントリ数 | 512 |
| `manifest.json` | 64 KiB |
| パッケージあたりの権限数 | 16 |
| パス長 | 180 文字 |

これらは DoS と ZIP 爆弾への制限です。展開は検証後に行われ、参照実装は staging → rename で書き込みます。

## 3. manifest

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
      { "id": "input.keyboard", "reason": "Send A and Shift+A." }
    ],
    "optional": [
      { "id": "storage.private", "reason": "Remember a short note." }
    ]
  },
  "protocol": { "min": 1, "max": 1 }
}
```

この例は `schemas/manifest.schema.json` に対して有効です（`integrity` は任意）。

| フィールド | 必須 | 規則 |
| --- | --- | --- |
| `specVersion` | ◯ | `0.1` または `0.1.N`。**パッケージ形式の版であり、W2IN 規格の版ではない**（W2IN 1.0 でも 0.1） |
| `id` | ◯ | `^[a-z][a-z0-9]*([._-][a-z0-9]+)*$`、3..64 文字 |
| `name` | ◯ | 1..64 文字、制御文字なし |
| `version` | ◯ | SemVer `X.Y.Z`（`-pre` / `+build` 可）。先頭ゼロ不可 |
| `entry` | ◯ | パッケージ内の安全な相対パスで `.html`。`META-INF/`・`.w2in/`・`__w2in/` は不可 |
| `icon` | 任意 | パッケージ内の PNG/JPEG。最大 512 KiB、最大 1024×1024。予約パス不可 |
| `description` | 任意 | 最大 280 文字 |
| `publisher` | 任意 | `{id, name}`。**自己申告** |
| `developer` | 任意 | `{name, contact, url}`。**自己申告** |
| `permissions` | 任意 | 配列（旧形式、すべて required）または `{required, optional}` |
| `protocol` | ◯ | `min >= 1`、`max >= min`、現在の protocol を含む |
| `integrity` | 任意 | `algorithm` は `sha256`。ある場合は content 全件を検証 |

### 未知のフィールド

`schemas/manifest.schema.json` は `additionalProperties: true` で、参照ランタイムは現時点で未知のプロパティを無視します。しかし **0.1 では前方互換を保証しません**。将来のフィールドに依存しないでください。

## 4. 権限宣言

新形式:

```json
"permissions": {
  "required": [
    { "id": "input.keyboard", "reason": "Save, load, and skip." }
  ],
  "optional": [
    { "id": "storage.private", "reason": "Save presets." }
  ]
}
```

- `required` と `optional` を区別します。
- 各項目は文字列または `{id, reason}`。
- `reason` は最大 280 文字。**SHOULD** だが必須ではありません。
- 同じ権限を required と optional の両方に置けません。
- 未知の権限は拒否されます。
- 旧形式の配列は「すべて required、理由なし」と解釈されます。
- 0.1 のコア権限: `input.keyboard`, `input.pointer`, `input.scroll`, `input.text`, `storage.private`, `display.info`, `storage.document`, `feedback.haptic`, `clipboard.write`, `system.share`。
- ホスト拡張: `input.display-touch`, `session.disconnect`。

詳細は[権限と Host Services](Permissions-and-HostServices)。

## 5. 整合性（SHA-256）と署名（Ed25519）

概要（詳細は[整合性と署名](Integrity-and-Signing)）:

- `integrity` は任意。ある場合、`integrity.files` は `manifest.json` と `META-INF/` を除く**全ファイル**を過不足なく列挙します。値は小文字 64 桁の SHA-256 で、`entry` を必ず含みます。
- 整合性が無いパッケージは、明示的なユーザー承認がある場合のみインストールできます（MAY）。
- 署名は `META-INF/publisher.json` + `META-INF/publisher.sig`。`publisher.sig` は `manifest.json` の**バイト列そのもの**に対する Ed25519 署名（64 バイト）です。
- **署名付きパッケージは整合性を必須**とします。manifest だけの署名は内容ファイルを保護しません。
- 署名がある場合、検証失敗は常に拒否（fail closed）。
- 公開鍵はパッケージに同梱されるため、署名が示すのは鍵の同一性と manifest の未改変性だけです。**発行者の正体は保証しません**。

## 6. アイコン

`icon` は任意のパッケージ相対パスです。

- PNG 推奨、JPEG 可。SVG/GIF は 0.1 では拒否。
- 正方形・256×256 推奨、最大 1024×1024。
- 最大 512 KiB。
- 外部 URL は不可。
- integrity がある場合はアイコンも列挙する必要があります。
- アイコンは**身元のヒントであり、信頼の証拠ではありません**。

> **状態**: Runtime Core の検証と W2IN Box の表示は実装済み（beta.8）。実機での全条件の検証は未完了です（`docs/19` §19.3）。

## 7. ビルドの決定性（参照ツール）

`tools` の `build` は次を行います。

1. `manifest.json` を読み、content を再帰走査。
2. 全 content ファイルの SHA-256 を計算し `integrity` を**上書き**。
3. キー指定時は manifest バイト列に Ed25519 署名し `META-INF/` を追加。
4. キーを辞書順に並べた安定 JSON で manifest を出力。
5. ZIP エントリをパス順に並べ、タイムスタンプを 1980-01-01 に固定。
6. 書き出す前に `PackageReader` で自己検証。

同じ入力と鍵からは同じバイト列の `.w2in` が得られます。

> ソース manifest の `integrity` は省略してよい（ビルドで上書きされる）。空の `"integrity": {"algorithm":"sha256","files":{}}` を残したまま ZIP 化すると検証に失敗します。

```powershell
.\gradlew.bat :tools:run --args="build packages/fx dist/fx.w2in --key tools/keys/dev.w2in.reference.private --key-id dev.w2in.reference"
.\gradlew.bat :tools:run --args="inspect dist/fx.w2in"
```

## 8. インストール時の展開（参照実装）

`PackageStore`:

- `PackageReader` で全検証を終えてから書き込む。
- `filesDir/packages/<packageId>/<packageSha256>/` に staging → rename。
- パッケージ間でファイルを共有しない。
- 既存版の更新は、新しい package fingerprint に対する承認後に切り替える。
- パッケージ内容はそのまま展開し、manifest・署名・source・fingerprint は `.w2in/` に置く。WebView は `.w2in/`、`META-INF/`、旧配置の予約ファイルを配信しない。

## 9. 参照パッケージ

| パッケージ | 内容 |
| --- | --- |
| `packages/sample/` | 全入力プリミティブ、自己テスト、切断クリーンアップ |
| `packages/minimal/` | SDK を使う小規模テンプレート |
| `packages/vn/` | VN 操作互換 |
| `packages/fx/` | FX 互換グリッド |

VN/FX の公式な開発・配布は [W2In-Pads](https://github.com/KAKURITU-P/W2In-Pads) が行います。W2IN は Input に特権を与えません。

## 次に読む

- [整合性と署名](Integrity-and-Signing)
- [セッション・プロトコル](Protocol)
- [更新とバージョン](Updates-and-Versions)
