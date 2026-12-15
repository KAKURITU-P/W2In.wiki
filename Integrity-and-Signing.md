# 整合性（SHA-256）と署名（Ed25519）

[English](Integrity-and-Signing-EN) | **日本語**

> **位置付け**: 規格解説。規範は `spec/03-package-format.md` §5.5–5.6 と `spec/04-identity-permissions.md` §6.9。参考: `docs/07-threat-model.md` T3/T4/T12。参照コミット `e1abd50`。
> **凡例**: MUST / SHOULD / MAY は規格要件。「参照実装」は W2IN Box の挙動。「提案」は未承認の将来構想。

## 1. 2 つの別の仕組み

| | SHA-256 整合性 | Ed25519 署名 |
| --- | --- | --- |
| 何を守る | ZIP 内の内容が manifest の記述と一致すること | manifest のバイト列が改変されていないこと、および鍵の同一性 |
| 何を守らない | manifest 自体の差し替え | 発行者の正体、内容の安全性 |
| 必須か | 任意（署名するなら必須） | 任意（0.1） |
| メタデータ | `manifest.integrity` | `META-INF/publisher.json` + `publisher.sig` |

> **重要**: 整合性だけでは、攻撃者が manifest ごと差し替えた改変を検出できません。署名だけを manifest に付けても、内容ファイルは守られません。**両方を組み合わせる**必要があります。

## 2. SHA-256 整合性

`integrity` がある場合:

- `algorithm` は `sha256` のみ。
- `files` は `manifest.json` と `META-INF/` を除く**全ファイル**を**過不足なく**列挙する。欠落も余剰も拒否。
- 各値は**小文字 64 桁**の SHA-256 16 進数。
- `entry` は必ず含まれる。
- ディレクトリエントリは含めない（ファイルのみ）。
- パッケージ内のパスは `integrity` のキーと一致する必要がある。

構造の例（値は説明用。実際の値はファイルから計算する）:

```json
"integrity": {
  "algorithm": "sha256",
  "files": {
    "content/index.html": "<64 lowercase hex characters>",
    "content/app.js": "<64 lowercase hex characters>"
  }
}
```

**パッケージ指紋**は `.w2in` ファイル全体の SHA-256 で、次のように計算できます。

```powershell
Get-FileHash .\hello-input.w2in -Algorithm SHA256
```

```bash
sha256sum hello-input.w2in
```

パッケージ指紋は内容の同一性を示しますが、作者や信頼性は示しません。

## 3. Ed25519 署名

### ファイル

`META-INF/publisher.json`:

```json
{ "algorithm": "ed25519", "keyId": "com.example.hello", "publicKey": "<base64 32 bytes>" }
```

`META-INF/publisher.sig`: `manifest.json` の**バイト列そのもの**に対する Ed25519 署名（64 バイト、生バイナリ）。

### 規則

- 2 ファイルは「両方あり」または「両方なし」。片方だけなら拒否。
- `algorithm` は `ed25519` のみ。
- `keyId` は 1..128 文字。**自己申告**であり、同一性の根拠にしない。
- 検証失敗は常に拒否（fail closed）。
- 署名付きパッケージは `integrity` を必須とする。
- 公開鍵はパッケージに同梱される。

### 署名が示すこと・示さないこと

示す:

- この manifest が、この公開鍵に対応する秘密鍵の持ち主によって作られた。
- manifest が署名後に改変されていない。

示さない:

- 発行者が誰か。`publisher.id` と鍵の結び付き。
- パッケージの内容が安全であること。
- 他のパッケージと同じ作者かどうか。
- 鍵が失効していないこと。

## 4. 信頼モデル（参照実装）

中央認証局を前提としません。Beta の参照実装は次を行います。

- パッケージ全体の SHA-256 と署名鍵指紋を**承認に束縛**する。
- 初回承認時に署名鍵指紋を **TOFU** でピン留めする。
- 更新時に鍵指紋が変わった場合、明示的な**再承認**を要求する。
- 署名の削除、権限の追加、パッケージ内容の変更でも再承認を要求する。

ストア署名・組織ポリシー・鍵失効は将来の **trust provider** として追加できる設計ですが、0.1 では定義されていません。

### 未定義・未実装

- trust anchor（信頼の根）の仕様上の定義。
- 鍵ローテーション（旧鍵による新鍵の署名）。
- 鍵失効リスト。
- 監査ログ。
- `publisher.id` のグローバル一意性。

## 5. 未署名パッケージ

- 未署名・整合性なしのパッケージは、**明示的なユーザー承認**がある場合のみインストールできます（MAY）。
- 参照実装では、未署名のインストールに**永続インストール ID** が割り当てられ、保存領域と WebView origin がそれで分離されます。
- 同じ Package ID でも、署名鍵が違う、または未署名なら別の名前空間になります。
- 未署名パッケージの更新は「既存インストールを更新」するか「別インストール」にするかをユーザーが選びます。

## 6. 検証フロー

![構成図](https://raw.githubusercontent.com/wiki/KAKURITU-P/W2In/diagrams/integrity-and-signing-ja-1.svg)

<details>
<summary>Mermaid ソース</summary>

```text
flowchart TD
    A[".w2in を受け取る"] --> B["ZIP 構文・パス・サイズ・エントリ数"]
    B -->|不正| R["拒否"]
    B --> C["manifest 構文・entry 存在"]
    C -->|不正| R
    C --> D{"integrity がある?"}
    D -->|いいえ| E{"署名がある?"}
    E -->|はい| R2["拒否: 署名には integrity 必須"]
    E -->|いいえ| F["明示承認があればインストール可"]
    D -->|はい| G["全ファイルの SHA-256 を照合"]
    G -->|不一致・欠落・余剰| R
    G --> H{"署名がある?"}
    H -->|いいえ| F
    H -->|はい| I["Ed25519 を manifest バイト列に対して検証"]
    I -->|失敗| R
    I --> J["承認画面: 指紋・鍵の連続性・権限"]
    J --> K["ユーザー承認"]
    K --> L["インストール / セッション開始"]
```

</details>

## 7. 鍵とパッケージの作成（参照ツール）

```powershell
# 鍵の生成（秘密鍵は git 管理外）
.\gradlew.bat :tools:run --args="keygen tools/keys com.example.hello"

# ビルド + integrity 再計算 + 署名
.\gradlew.bat :tools:run --args="build hello-input dist/hello-input.w2in --key tools/keys/com.example.hello.private --key-id com.example.hello"

# 検査
.\gradlew.bat :tools:run --args="inspect dist/hello-input.w2in"
```

- `keygen` は `<keyId>.private`（32 バイト seed の Base64）と `<keyId>.public`（32 バイト公開鍵の Base64）を作ります。
- 秘密鍵は**絶対にコミットしない**でください。
- 公開鍵や指紋は、ユーザーが別経路で確認できる場合にだけ意味を持ちます。

## 8. ステータス

| 項目 | 状態 |
| --- | --- |
| SHA-256 整合性の検証 | 実装済み（Runtime Core） |
| Ed25519 署名の検証 | 実装済み（Runtime Core） |
| TOFU ピン留め・再承認 | 参照実装で実装 |
| 鍵ローテーション・失効 | 未実装（提案） |
| trust provider / ストア署名 | 未定義（提案） |
| 署名の必須化 | 任意。1.0 でも必須ではない（WOSP §5: W2IN does not require packages to be signed） |
| Storage principal | 規範: Package ID + trust identity（`spec/04` §6.12） |
| 0.1 パッケージの受理 | 1.x は形式・互換性の水準で受理。署名・権限・承認の検証は省略しない（`spec/04` §6.14） |

## 次に読む

- [パッケージ形式](Package-Format)
- [更新とバージョン](Updates-and-Versions)
- [Runtime セキュリティ](Runtime-Security)
- [トラブルシューティング](Troubleshooting)
