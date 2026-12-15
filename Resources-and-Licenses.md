# 資料とライセンス

[English](Resources-and-Licenses-EN) | **日本語**

> **位置付け**: 公式資料への導線。参照版: W2IN 0.1 Beta / protocol v1、参照コミット `e985a50`（2026-12-15）。最新公開 Release は v0.1.0-beta.9。

## 1. 公式リンク

| 種類 | リンク |
| --- | --- |
| リポジトリ | [KAKURITU-P/W2In](https://github.com/KAKURITU-P/W2In) |
| Releases | [W2In Releases](https://github.com/KAKURITU-P/W2In/releases) |
| 公式 Input（VN/FX） | [KAKURITU-P/W2In-Pads](https://github.com/KAKURITU-P/W2In-Pads) |
| 情報ポータル | [W2IN Family](https://kakuritu-p.github.io/W2IN-Family/) |
| 開発者 | KAKURITU-P |

W2IN Family は情報ポータルであり、W2IN 規格への所属を意味しません。

## 2. 規格原本

Wiki はこれらへの導線であり、原本ではありません。

| 資料 | 内容 |
| --- | --- |
| [README.md](https://github.com/KAKURITU-P/W2In/blob/main/README.md) | 概要、構成、ビルド、セキュリティ方針 |
| [docs/03-spec.md](https://github.com/KAKURITU-P/W2In/blob/main/docs/03-spec.md) | W2IN 0.1 仕様の概要、原則、適合性 |
| [docs/04-protocol.md](https://github.com/KAKURITU-P/W2In/blob/main/docs/04-protocol.md) | セッション・プロトコル v1 |
| [docs/05-package-format.md](https://github.com/KAKURITU-P/W2In/blob/main/docs/05-package-format.md) | `.w2in`、manifest、整合性、署名 |
| [docs/06-auth-permissions.md](https://github.com/KAKURITU-P/W2In/blob/main/docs/06-auth-permissions.md) | 身元、承認、権限 |
| [docs/07-threat-model.md](https://github.com/KAKURITU-P/W2In/blob/main/docs/07-threat-model.md) | 脅威モデル |
| [docs/08-architecture.md](https://github.com/KAKURITU-P/W2In/blob/main/docs/08-architecture.md) | 参照アーキテクチャ |
| [docs/10-limitations.md](https://github.com/KAKURITU-P/W2In/blob/main/docs/10-limitations.md) | 制限・未解決の決定 |
| [docs/11-verification.md](https://github.com/KAKURITU-P/W2In/blob/main/docs/11-verification.md) | 検証レポート |
| [docs/14-security-review.md](https://github.com/KAKURITU-P/W2In/blob/main/docs/14-security-review.md) | セキュリティレビュー対応 |
| [docs/17-input-developer-guide.md](https://github.com/KAKURITU-P/W2In/blob/main/docs/17-input-developer-guide.md) | Input 開発者ガイド |
| [docs/19-specification-maturation.md](https://github.com/KAKURITU-P/W2In/blob/main/docs/19-specification-maturation.md) | 仕様成熟の設計と状態台帳 |
| [docs/21-package-updates.md](https://github.com/KAKURITU-P/W2In/blob/main/docs/21-package-updates.md) | 更新・ロールバック・版管理 |

## 3. 機械可読な定義

| 資料 | 内容 |
| --- | --- |
| [schemas/manifest.schema.json](https://github.com/KAKURITU-P/W2In/blob/main/schemas/manifest.schema.json) | manifest |
| [schemas/protocol.schema.json](https://github.com/KAKURITU-P/W2In/blob/main/schemas/protocol.schema.json) | プロトコル・メッセージ |
| [schemas/preset-export.schema.json](https://github.com/KAKURITU-P/W2In/blob/main/schemas/preset-export.schema.json) | preset export |
| [sdk/w2in-sdk.js](https://github.com/KAKURITU-P/W2In/blob/main/sdk/w2in-sdk.js) | 公式 SDK（任意） |
| [sdk/w2in-sdk.d.ts](https://github.com/KAKURITU-P/W2In/blob/main/sdk/w2in-sdk.d.ts) | TypeScript 定義 |

矛盾がある場合の優先順位: 規範本文 > JSON Schema / プロトコル定義 > テストベクタ > SDK / 型定義 > 参照実装 > 実装メモ。

## 4. 公式 Input とクライアント

- **公式 Input（VN/FX）**: [W2In-Pads](https://github.com/KAKURITU-P/W2In-Pads) が開発・配布。W2IN のランタイム特権は持たず、第三者 Input と同じ公開仕様を使う。
- **W2IN Box**: このリポジトリの Android 参照ランタイム。Releases で `W2IN-Box.apk` と `SHA256SUMS.txt` を配布。
- **WingRDP Display**: 参照アダプタの接続先ホスト。
- **SWingRDP**: 公開 Runtime インターフェース経由の再利用が文書で示されるホスト。統合の実測はこの Wiki の対象外。

公式 Input という立場は、権限やプロトコルの特権を意味しません。

## 5. ライセンスと帰属

- **実装**: Apache License 2.0（[LICENSE](https://github.com/KAKURITU-P/W2In/blob/main/LICENSE)）。
- **仕様ポリシー**: WOSP（W2IN Open Specification Policy、[WOSP.md](https://github.com/KAKURITU-P/W2In/blob/main/WOSP.md)）。Apache-2.0 を超える制限を課さない方針。
- 第三者の通知・著作権表示はリポジトリの `NOTICE` などに維持されています。再利用する場合は元の表示を保持してください。
- 開発者表記: **KAKURITU-P**。
- この Wiki は W2IN の解説であり、規格原本のライセンスを変更しません。

> ライセンスの適用範囲は資料ごとに異なり得ます。個別のファイルのヘッダーとリポジトリの LICENSE / NOTICE を確認してください。

### Contributors

- **かくりつ（KAKURITU-P）** — [github.com/KAKURITU-P](https://github.com/KAKURITU-P)
  - W2IN 規格の考案・策定・参照実装

### Special Thanks

- **千本木碧音（AoneSenbongi）** — [github.com/AoneSenbongi](https://github.com/AoneSenbongi)
  - 第三者 W2IN Input の開発・実践的な検証

## 6. 引用する場合

```
W2IN 0.1 Beta specification, KAKURITU-P, commit e985a50.
https://github.com/KAKURITU-P/W2In
```

バージョンとコミットを含めると、後から内容を照合できます。

## 7. Wiki の更新方法（仕様更新時）

1. 原本の変更を確認する。
   ```powershell
   git -C H:\AIcoder\w2in-refs\W2In fetch
   git -C H:\AIcoder\w2in-refs\W2In log --oneline <old>..origin/main -- docs schemas sdk
   ```
2. `docs/`、`schemas/`、`sdk/` の差分を読む。
3. 影響する Wiki ページ（日英両方）を更新する。
4. 各ページ冒頭の参照コミットを新しい値に更新する。
5. コード例を現在の SDK と Schema で再検証する。
6. 内部リンクを検証する。
7. 矛盾を見つけたら、補完せずに「資料間で状態が異なる」と明記して報告する。
8. 代表者の確認後に公開する。

バージョンとコミットを明記することで、Wiki の記述がどの規格状態に対応するかを追跡できます。

## 8. この Wiki の検証状態

2026-12-15、参照コミット `e985a50` 時点:

- 日英 23 対（46 ページ）の対応と、`_Sidebar` からの到達性をチェックスクリプトで検証。
- 内部リンクとアンカー: すべて解決。
- 外部リンク（規格原文・SDK・GitHub プロフィール・図の SVG など）: すべて HTTP 200 を確認。
- JSON 例: `manifest.schema.json` / `protocol.schema.json` に対して 34 件が有効。断片として示した 4 件（integrity / permissions の抜粋）は意図的に完全な JSON ではありません。
- コード例: Chromium 上のテストハーネス（`validation/`）で実行。
  - チュートリアルの `app.js`: 10 項目すべて成功。
  - [実装例](Input-Examples)のスニペット: 15 項目すべて成功。
  - SDK を使わないクライアント例: 5 項目すべて成功。
  - [ツールチェーンなしの開発](No-Android-Toolchain)のブラウザ用モック: 5 項目すべて成功。
- 実機での動作は、W2IN Box の検証記録に基づき、未検証事項を明記。

ハーネスは `validation/` にあり、GitHub Wiki のページとしては公開されません。再検証は `python verify_wiki.py` と、`validation/` の HTML をブラウザで開いて行えます。

## 次に読む

- [Home](Home)
- [仕様の概要](Specification-Overview)
- [FAQ](FAQ)
