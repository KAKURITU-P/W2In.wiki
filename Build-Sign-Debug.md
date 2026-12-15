# ビルド・署名・デバッグ

[English](Build-Sign-Debug-EN) | **日本語**

> **位置付け**: 開発者ガイド。W2IN 1.0（2026-12-15 制定）。規範は `spec/03-package-format.md` §5.7。参考: `docs/17-input-developer-guide.md` §17.10–17.12、`docs/13-release-signing.md`。参照コミット `e1abd50`。
> **凡例**: MUST / SHOULD / MAY は規格要件。「参照実装」は W2IN Box の挙動。

## 1. 前提

| 目的 | 必要 |
| --- | --- |
| Input の HTML/CSS/JS を書く | エディタ |
| 手動で ZIP 化する | ZIP ツール |
| integrity / 署名を付ける | JDK 17、Gradle wrapper（リポジトリ同梱） |
| manifest / メッセージを検証 | Python + `jsonschema`（任意） |
| W2IN Box をビルド | JDK 17、Android SDK 34、Gradle 8.7 |
| 実機で試す | W2IN Box、または別の W2IN ランタイム |

`.w2in` の制作だけなら Android SDK は不要です（[ツールチェーンなしの開発](No-Android-Toolchain)）。

## 2. 鍵を作る

```powershell
.\gradlew.bat :tools:run --args="keygen tools/keys com.example.hello"
```

出力:

```
keyId:     com.example.hello
private:   ...\tools\keys\com.example.hello.private
public:    ...\tools\keys\com.example.hello.public
publicKey: <base64>
```

- 秘密鍵は 32 バイト seed の Base64。
- `tools/keys/*.private` は git 管理外。**絶対にコミットしない。**
- 公開鍵と指紋は、ユーザーが別経路で確認できる場合にだけ配布する。
- 鍵を失うと、同じ trust identity としての更新はできません。

## 3. パッケージをビルドする

```powershell
.\gradlew.bat :tools:run --args="build hello-input dist/hello-input.w2in --key tools/keys/com.example.hello.private --key-id com.example.hello"
```

`build` は:

1. `manifest.json` を読み、content を再帰走査する。
2. 全ファイルの SHA-256 を計算し `integrity` を上書きする。
3. 鍵指定時は manifest のバイト列に Ed25519 署名し、`META-INF/publisher.json` と `publisher.sig` を追加する。
4. キーを辞書順に並べた安定 JSON を出力する。
5. ZIP エントリをパス順にし、タイムスタンプを 1980-01-01 に固定する。
6. 書き出す前に `PackageReader` で自己検証する。

同じ入力・同じ鍵からは同じバイト列が得られます。

鍵を付けない場合:

```powershell
.\gradlew.bat :tools:run --args="build hello-input dist/hello-input.w2in"
```

integrity は付きますが署名はありません。

## 4. 検査する

```powershell
.\gradlew.bat :tools:run --args="inspect dist/hello-input.w2in"
```

表示されるもの: id、name、version、spec、protocol、entry、permissions、publisher、manifest SHA-256、署名の有無・検証結果・keyId、各ファイルのサイズ。

## 5. Gradle を使わない場合

```powershell
cd hello-input
Compress-Archive -Path .\manifest.json, .\content -DestinationPath ..\hello-input.zip -Force
Move-Item ..\hello-input.zip ..\hello-input.w2in -Force
```

- `integrity` を省略すれば、未署名・整合性なしとして明示承認でインストールできます。
- 手動で `integrity` を入れる場合は、全ファイルの SHA-256 を過不足なく列挙してください。
- ZIP のルートに `manifest.json` を置いてください。

## 6. スキーマ検証

```powershell
python tools/validate_schemas.py
```

リポジトリのサンプル manifest・代表メッセージ・preset export を検証します（要 `jsonschema`）。

自分の manifest だけを検証する:

```powershell
python -c "import json, jsonschema; s=json.load(open('schemas/manifest.schema.json', encoding='utf-8')); m=json.load(open('hello-input/manifest.json', encoding='utf-8')); jsonschema.validate(m, s); print('manifest OK')"
```

リポジトリの適合性・境界チェック:

```powershell
python tools\run_conformance.py        # conformance/ の JSON ベクタ
python tools\schema_boundary_check.py  # Schema の正・負・境界ケース
python tools\check_sdk_surface.py      # SDK の公開イベントと .d.ts の一致
python tools\check_docs_links.py       # 文書内の相対リンク
.\gradlew.bat :runtime-core:test --console=plain
```

合格は安全性の認証ではありません（`spec/05-conformance.md`）。

## 7. 署名と配布

- 署名は任意（1.0 でも必須ではない。WOSP §5）。署名する場合は integrity が必須。
- 署名は発行者の正体を保証しない。指紋を別経路で伝える。
- 配布方法は自由。ストアは必須ではない。
- ファイル名は自由だが、`<id>-<version>.w2in` など分かりやすい名前にする。
- バージョンを上げるたびに `manifest.version` を更新する。Box は更新順序に SemVer を使う。
- リリースノートには、対応 spec / protocol、既知の制限、検証状態を書く。
- W2IN Box のリリースでは、`versionName`、`versionCode`、必要ならパッケージ指紋も記録する（`docs/13`）。
- 既存の GitHub Releases を変更しない。APK の内容を変える必要がある場合は新しい版として公開する。

## 8. デバッグ

### W2IN Box の開発者モード

- Box の設定で**開発者モード**を有効にすると、ランタイムログ、プロトコル/能力情報、パッケージ・署名者指紋、トランスポート状態、viewport、セキュリティイベントが表示されます。
- 既定では無効です。

### logcat

```powershell
adb logcat -s W2IN:I
```

### debug ビルド専用フック

debug source set にのみ存在します。Release には経路がありません。

```powershell
adb shell am start -n dev.w2in.reference/.MainActivity --ez grant_all true --ez selftest true
adb shell am start -n dev.w2in.reference/.MainActivity --ez grant_all true --ez disconnect_test true
adb shell am start -n dev.w2in.reference/.MainActivity --es eval_js "window.runW2inSelfTest()"
```

- `grant_all` は自動検証を再現可能にするための debug 専用フックです。Release で権限を自動付与する経路はありません。
- WebView のリモートデバッグも debug ビルドのみです。

### ブラウザでのモック

Android なしで UI を確認する方法は[ツールチェーンなしの開発](No-Android-Toolchain#6-ブラウザで-ui-を試すモック)を参照してください。モックは権限・セッション・台帳を強制しません。

## 9. テストチェックリスト

`docs/17-input-developer-guide.md` §17.12 より:

- [ ] required / optional の各権限を承認・拒否・剥奪する。
- [ ] 端末を回転し、`viewport.changed` を確認する。
- [ ] Display を切断・再接続し、`transport` イベントを確認する。
- [ ] 複数のキーを保持したまま Input を離れ、解放されることを確認する。
- [ ] 入力保持中にアプリを kill し、可能なら Display に stuck key が無いことを確認する。
- [ ] 古い preset を取り込み、再度書き出す。
- [ ] 文書の open / cancel / save / 権限剥奪を試す。
- [ ] ネットワークが遮断されていることを確認する（fetch / WebSocket）。
- [ ] 他パッケージの保存領域を読めないことを確認する。
- [ ] 小画面・横向きで試す。

## 10. よくあるビルドエラー

| エラー | 原因 |
| --- | --- |
| `entry is not present in the package` | `entry` のパスと実ファイルが一致していない |
| `package has no files besides manifest.json` | content が空 |
| `file is too large` | 1 エントリ 8 MiB 超 |
| `too many files` | エントリ数が上限に近い |
| 署名が検証できない | manifest をビルド後に編集した、鍵が違う |
| `keyId must match ...` | `keyId` に使えない文字 |
| 取り込み時にパス拒否 | `..`、絶対パス、`\`、`:`、NUL、重複 |

## 11. 検証の記録方法

技術検証の結果は Markdown に記録し、**ソース確認 / 実測 / 未検証**を明記します。この Wiki も各ページで同じ区別を使っています。

## 次に読む

- [Input 開発](Input-Development)
- [SDK リファレンス](SDK-Reference)
- [W2IN Box](W2IN-Box)
- [トラブルシューティング](Troubleshooting)
