# W2IN Box（Android 参照実装）

[English](W2IN-Box-EN) | **日本語**

> **位置付け**: 参照実装の利用ガイド。W2IN Box は**規格そのものではありません**。規範原本は `spec/`・`schemas/`・`conformance/`。参照コミット `e1abd50`（W2IN 1.0、2026-12-15 制定）。W2IN Box の最新製品 Release は **v1.0.0**（タグ `c9da40b`、2026-12-15）。
> **凡例**: 「参照実装」は W2IN Box の挙動。「未検証」は実機で確認されていない事項。

## 1. 概要

**W2IN Box** は、W2IN 規格の Android 向け参照ランタイムです。

| 項目 | 値 |
| --- | --- |
| Application ID | `dev.w2in.reference` |
| 表示名 | W2IN Box |
| バージョン | **`1.0.0`（versionCode 13）** |
| minSdk / targetSdk / compileSdk | 28 / 34 / 34 |
| リリース資産 | `W2IN-Box.apk`, `SHA256SUMS.txt`, `device-check.w2in` |
| APK SHA-256 | `97dd661a15ee75102ffdaf15dc2cd32fa8422c2910bf93e82c39a2ee7b81154c` |
| 配布 | [GitHub Releases](https://github.com/KAKURITU-P/W2In/releases)（[v1.0.0](https://github.com/KAKURITU-P/W2In/releases/tag/v1.0.0)） |

W2IN Box は、パッケージの取込・承認・実行・権限管理・保存・更新を行う Android アプリです。Android の WebView を実行環境に使いますが、それは W2IN 規格の要件ではありません。

> **適合性**: W2IN Box v1.0.0 は製品版ですが、**完全適合ではありません**。`spec/08-reference-implementation-status.md` は PARTIAL / UNVERIFIED の項目（更新の実機フロー、WebView 保存削除、Web 環境プローブ、アクセシビリティ、性能など）を記録しています。製品版であることは規格適合の証明ではありません。

### リリース履歴

| Release | 日付 | versionCode | 位置付け |
| --- | --- | --- | --- |
| v0.1.0-beta.9 | 2026-12-14（APK 改訂 12-15） | 11 | Beta。この Wiki の旧版の参照 |
| v1.0.0-rc.1 | 2026-12-15 | 12 | 製品 RC |
| **v1.0.0** | 2026-12-15 | 13 | **現行の製品版** |

詳細は `docs/25-release-traceability.md`。

## 2. 導入

1. [Releases](https://github.com/KAKURITU-P/W2In/releases) から最新の `W2IN-Box.apk`、`SHA256SUMS.txt`、必要なら `device-check.w2in` を取得する（現行は [v1.0.0](https://github.com/KAKURITU-P/W2In/releases/tag/v1.0.0)）。
2. `SHA256SUMS.txt` で APK のハッシュを確認する。

   ```powershell
   Get-FileHash .\W2IN-Box.apk -Algorithm SHA256
   ```

3. Android 端末に APK をインストールする（提供元不明アプリの許可が必要な場合あり）。
4. 起動する。

> **公式 Input**: v0.1.0-beta.9 以降、Box の APK にはサンプル `.w2in` が同梱されません。公式 VN/FX は [W2In-Pads](https://github.com/KAKURITU-P/W2In-Pads) から取得します。Input が無い場合、管理画面がインポート経路とともに開きます。

## 3. パッケージの取り込み

1. Box を起動する。
2. 管理画面を開く（Android の Back。Input が無い場合は自動で開く）。
3. **Import .w2in** を選ぶ。
4. ファイル選択 UI で `.w2in` を選ぶ。
5. 承認画面を確認する:
   - パッケージ名 / ID / バージョン
   - 開発者の主張（検証されていないこと）
   - 説明
   - required / optional の権限と理由
   - パッケージ SHA-256、署名検証結果、鍵の連続性
   - リスク警告
6. **Allow** で承認する。Cancel は何も許可せず実行もしない。

v1.0.0 では、アイコンを含むパッケージの表示に対応しています（beta.8 で追加）。

## 4. 権限の承認と変更

- required 権限は承認画面でチェック済み・ロックされます。
- optional 権限は既定で未チェックです。必要に応じて承認します。
- 実行中も Permissions ダイアログで required / optional を変更できます。
- 剥奪は次のメッセージから即時反映され、保持入力は解放されます。
- 未対応の必須権限がある場合、実行できません。

## 5. 更新・ロールバック・保存データ

W2IN Box は次を実装しています（詳細は[更新とバージョン](Updates-and-Versions)）。

- 同一 trust identity のインプレース更新。
- trust identity ごとの現行版参照。
- 更新の分類（新規、更新、再インストール、ダウングレード、trust 変更）。
- 明示的なロールバックと保持版の管理。
- 新権限の再承認、変更のない権限の承認再利用。
- 署名者変更・署名削除・未署名↔署名付きは通常更新ではなく、trust と origin を引き継がない。
- trust 変更をまたぐ保存データの移行は別承認。W2IN private storage のみ。
- 削除時に「設定を残す」「設定を削除する」を選択。

実機で未検証: 実 preset を使った VN/FX の更新、更新後の再起動、trust 変更をまたぐ WebView storage、実際の Input での署名付きデータ移行、すべての trust 状態の UI スクリーンショット。

## 6. WingRDP との連携

参照トランスポートは **legacy TCP アダプタ**です。

- 接続先: `127.0.0.1:3390`（IPv4 ループバック）
- ホスト: 未改変の WingRDP Display
- 認証: **なし**
- ack / 再送: **なし**
- クライアント数: 1
- 自動解放: ホストには無い

これは W2IN の標準トランスポートではなく、既存 WingRDP との互換層です。W2IN はこの経路の認証を強化できません。認証付きトランスポートは将来の設計です。

> **RDP への最終入力注入**: 代表が **2026-12-15 に動作確認**しました（`docs/26-phase3-verification.md` の追記、`docs/30` §30.5）。入力種別・端末・ホストの詳細は記録されていません。以前の Beta 証跡は WingRDP Display の入力ハンドラによる受信までで、その記録は履歴として残っています。

## 7. 既知の制約

`docs/10-limitations.md` と `docs/11-verification.md` より。

- 同時に 1 パッケージのみ。複数パッケージの同時実行は未対応。
- 実 RDP セッションへの最終入力注入は代表が 2026-12-15 に確認（詳細は未記録）。検証記録のない経路は未検証のまま。
- 権限剥奪 → 入力拒否の実機証跡は限定的（JVM テストはあり）。
- WebView のベンダー差を吸収しきれていない。
- 画面回転・スワイプ時の viewport 更新は実装済みだが全ベンダー未検証。
- アクセシビリティ監査は未実施。
- 性能（レイテンシ、フレームレート）の定量評価は未実施。
- 署名鍵は開発用。配布鍵の管理・失効は未実装。
- ログは平文で端末内に保持される（デバッグ用）。
- `storage.document` は UTF-8 テキスト最大 256 KiB のみ。
- `feedback.haptic` の強度・効果は端末依存。非対応端末は `NOT_SUPPORTED`。
- `clipboard.write` は書込のみ。読み取りは無い。
- `system.share` はテキストと件名だけ。
- 追加ホスト API の実機操作証跡は限定的。
- WebView の完全削除は保証されない（削除要求のみ）。
- `display.config` は接続直後に 1 回だけ届く。WebView 初期化が遅いと `session.ready` に `display` が含まれないことがある。SDK は `config` イベントを待つ必要がある。
- Display は切断時に押下を解放しない。W2IN 以外のクライアントでは stuck key が起こり得る。
- Display のイベントログは RDP 未接続時のみ画面に出る。
- フリック操作と Android のシステム戻るジェスチャーが競合し、意図せず管理メニューへ遷移する場合がある（報告。この環境では未再現・未検証）。研究バックログ: `docs/32-back-navigation-research-backlog.md`。
- Runtime 側のナビゲーション制御について改善を検討している。
- 上記の修正時期は未定。

## 8. 開発者向け機能

- 設定の**開発者モード**（既定は無効）で、ログ、プロトコル/能力、指紋、transport、viewport、セキュリティイベントを表示。
- `adb logcat -s W2IN:I`
- debug ビルド限定の `grant_all` / `selftest` / `disconnect_test` / `eval_js`。Release には経路がありません。

## 9. ビルド

要件: JDK 17、Android SDK 34、Gradle 8.7（wrapper 同梱）。

```powershell
.\gradlew.bat :app:assembleDebug
.\gradlew.bat :app:assembleRelease
```

Release 署名にはリポジトリ外の署名設定が必要です。出力:

```
app/build/outputs/apk/debug/app-debug.apk
app/build/outputs/apk/release/app-release.apk
```

## 10. 検証の要約

実機検証（A142 / Android 16、G8341 / LineageOS 14）で確認されたこと:

- 未改変 WingRDP Display が W2IN を TCP 入力として認識。
- キー down/up、同時押し、長押し、マウス移動/ボタン/スクロール、Unicode。
- 切断時の保持入力解放（逆順）。
- 権限ゲートと承認 UI、鍵の TOFU 連続性、origin 分離、ネットワーク遮断。
- Release APK の取込・承認・実行・切替。
- Release APK に debug フックが無いこと。

未検証:

- VN/FX 本家との操作感の並置比較（完全には未実施）。
- すべての WebView ベンダー。
- アクセシビリティ、性能。
- 更新・ロールバックの実機フロー（`docs/31` のチェックリストは結果ではない）。
- Web 実行環境プローブ（`conformance/web-environment/`）の実機実行。
- WebView 保存データの完全削除。

代表により確認済み:

- 実 RDP セッションへの最終入力注入（2026-12-15）。詳細な入力種別・端末・ホストは未記録。

第三者実行の報告:

- 第三者 Input「Godan」の実機動作報告があるが、これは**実行インスタンス**であり、適合性の検証結果ではない（`docs/33-third-party-execution-reports.md`）。

A142 は **LG WING ではありません**（model `A142`、device `Pacman`、Android 16）。G8341 は Sony Xperia XZ1 相当で LineageOS です。詳細は `docs/11-verification.md`。

## 次に読む

- [W2IN とは](What-is-W2IN)
- [最初の Input](First-Input)
- [更新とバージョン](Updates-and-Versions)
- [トラブルシューティング](Troubleshooting)
