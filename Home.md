# W2IN Wiki へようこそ

[English](Home-EN) | **日本語**

**W2IN**（読み方: **W-Twin**）は、リモートデスクトップ向けの **Input パッド**のための、実装非依存のパッケージ形式と制限付き実行環境の規格です。`.w2in` パッケージは HTML/CSS/JavaScript と `manifest.json` を含み、ランタイムは生の RDP API やネイティブ API の代わりに、権限で制御された小さな入力 API を公開します。

> **この Wiki の位置付け**
> この Wiki は規格の解説・導入・実装ガイドです。規格の原本は [W2In リポジトリ](https://github.com/KAKURITU-P/W2In)の版管理された `spec/`・`schemas/`・`conformance/` と SDK 型定義であり、この Wiki は独自の仕様を制定しません。規範文書の索引は `spec/README.md` です。
> 参照した規格版: **W2IN 1.0（2026-12-15 制定）/ package specVersion 0.1 / protocol v1**。参照コミット: **`e1abd50`**（2026-12-15、`spec-v1.0`）。[参照スナップショット](https://github.com/KAKURITU-P/W2In/tree/e1abd50)。
> W2IN Box の最新製品 Release は **v1.0.0**（2026-12-15、versionCode 13）。WOSP は **Draft** のままです。規範文書は現在、`spec/01`–`04` が日本語、`spec/05`–`09` が英語です（`spec/09` は制定記録）。英語版 Wiki は説明の翻訳であり、規範ではありません。制定記録は `spec/09-adoption.md` です。

## まず読む

| 目的 | 日本語 | English |
| --- | --- | --- |
| W2IN とは何か、W2IN Box との違い | [W2INとは](What-is-W2IN) | [What is W2IN](What-is-W2IN-EN) |
| 最初の Input を作る | [最初の Input](First-Input) | [Your first Input](First-Input-EN) |
| Android SDK / Gradle を使わずに開発する | [ツールチェーンなしの開発](No-Android-Toolchain) | [Develop without Android tooling](No-Android-Toolchain-EN) |
| 規格の全体像・用語集 | [仕様の概要](Specification-Overview) | [Specification overview](Specification-Overview-EN) |
| パッケージ形式 | [.w2in パッケージ形式](Package-Format) | [Package format](Package-Format-EN) |
| プロトコル | [セッション・プロトコル](Protocol) | [Session protocol](Protocol-EN) |
| SDK の API | [SDK リファレンス](SDK-Reference) | [SDK reference](SDK-Reference-EN) |
| ランタイムを作る | [Runtime 開発](Runtime-Development) | [Runtime development](Runtime-Development-EN) |
| W2IN Box を使う | [W2IN Box](W2IN-Box) | [W2IN Box](W2IN-Box-EN) |

## 文書の全体構成

- **Getting Started** — [W2INとは](What-is-W2IN) / [最初の Input](First-Input) / [ツールチェーンなしの開発](No-Android-Toolchain)
- **Specification** — [仕様の概要](Specification-Overview) / [パッケージ形式](Package-Format) / [整合性と署名](Integrity-and-Signing) / [プロトコル](Protocol) / [入力イベント](Input-Events) / [権限と Host Services](Permissions-and-HostServices) / [ライフサイクルと保存領域](Lifecycle-and-Storage) / [更新とバージョン](Updates-and-Versions)
- **Input Development** — [Input 開発](Input-Development) / [SDK リファレンス](SDK-Reference) / [実装例](Input-Examples) / [ビルド・署名・デバッグ](Build-Sign-Debug)
- **Runtime Development** — [Runtime 開発](Runtime-Development) / [Runtime セキュリティ](Runtime-Security) / [適合性と互換性](Runtime-Conformance)
- **W2IN Box** — [Android 参照実装](W2IN-Box)
- **Additional Resources** — [FAQ](FAQ) / [トラブルシューティング](Troubleshooting) / [資料とライセンス](Resources-and-Licenses)

## 現在の状態（要約）

| 項目 | 状態 |
| --- | --- |
| 規格 | **W2IN 1.0（2026-12-15 制定）**。正式制定は未了 |
| パッケージ形式・manifest | package `specVersion` 0.1。整合性は任意、Ed25519 署名は任意 |
| セッション・プロトコル | `protocolVersion` 1（1.0 で意味を凍結） |
| 参照ランタイム | W2IN Box **v1.0.0**（Android 参照実装）。**完全適合ではない** |
| 参照トランスポート | legacy TCP アダプタ（W2IN の標準トランスポートではない） |
| 実 RDP セッションへの最終入力注入 | **代表が 2026-12-15 に動作確認**（入力種別・端末・ホストの詳細は未記録） |
| 署名の trust anchor | 中央 CA を前提にしない。参照実装は鍵指紋の TOFU のみ |
| 適合性テストスイート | 最小スイートあり（`conformance/`）。網羅的ではない |
| WOSP | **Draft**（採用前） |
| 既知の問題 | Godan のフリックと Android 戻るジェスチャーの競合など。修正時期未定 |

### バージョンの軸

| 軸 | 現在の値 | 意味 |
| --- | --- | --- |
| W2IN 規格 | **1.0（2026-12-15 制定）** | 規範文書の改訂 |
| package `specVersion` | **0.1** | `.w2in` の manifest / 形式 |
| session `protocolVersion` | **1** | ワイヤ互換 |
| SDK | 0.1 | 任意の公式 SDK |
| W2IN Box | 1.0.0 | Android 参照実装の製品版 |
| WOSP | Draft | 仕様の運用ポリシー |

W2IN Box v1.0.0 は製品のリリースであり、W2IN 1.0 規格の制定ではありません。W2IN 1.0 規格の制定も、W2IN Box の完全適合を意味しません。

## 正確に区別しておくこと

W2IN は **実装非依存**の規格です。以下は規格上の必須要件ではありません。

- Android、WebView、WingRDP、FreeRDP、legacy TCP、公式 SDK、特定の配布元、W2IN Family への所属。
- これらは参照実装・ホスト・エコシステムの構成要素であり、W2IN の規格そのものと区別されます。

この Wiki では、記述を次のように区別します。

- **規格要件**（MUST / SHOULD / MAY）
- **参照実装の挙動**（W2IN Box）
- **提案**（未承認の将来構想）
- **未検証**（実機・実装で確認されていない事項）

## ライセンス

- 実装: Apache License 2.0（[LICENSE](https://github.com/KAKURITU-P/W2In/blob/main/LICENSE)）
- 仕様ポリシー: WOSP（W2IN Open Specification Policy、[WOSP.md](https://github.com/KAKURITU-P/W2In/blob/main/WOSP.md)）

詳細は[資料とライセンス](Resources-and-Licenses)を参照してください。

---

開発: **KAKURITU-P** · 公式ポータル: [W2IN Family](https://kakuritu-p.github.io/W2IN-Family/) · リポジトリ: [KAKURITU-P/W2In](https://github.com/KAKURITU-P/W2In)
