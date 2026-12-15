# トラブルシューティング

[English](Troubleshooting-EN) | **日本語**

> **位置付け**: 症状別の確認手順。W2IN 1.0（2026-12-15 制定）/ package 0.1 / protocol v1、参照コミット `e1abd50`。規範原本は `spec/`・`schemas/`・`conformance/`。
> ここに無い問題は、リポジトリの issue や `docs/` を確認してください。推測で仕様を補わないでください。

## 1. パッケージが取り込めない

| 症状 | 考えられる原因 | 確認 |
| --- | --- | --- |
| パッケージとして認識されない | `manifest.json` が ZIP のルートに無い | ZIP の先頭が `manifest.json` か。親フォルダを含めていないか |
| entry が無い | `manifest.entry` のパスと実ファイルが違う | パス・大文字小文字・拡張子 `.html` |
| パスが拒否される | `..`、絶対パス、`\`、`:`、NUL、重複エントリ | ZIP のエントリ一覧を確認 |
| サイズで拒否される | 8 MiB / 32 MiB / 8 MiB / 512 エントリ超 | 圧縮前後のサイズとエントリ数 |
| integrity 不一致 | manifest のハッシュが古い、ファイルを編集した | ツールで再ビルドする |
| integrity が空で拒否される | テンプレートの `"files": {}` のまま | ツールでビルドするか、`integrity` を省略する（現在のテンプレートには含まれないが、古い雛形では起こり得る） |
| 署名が拒否される | manifest を署名後に編集した、鍵が違う | `inspect` で確認し、再ビルド |
| 未知の権限で拒否 | manifest に 0.1 で未定義の権限 | [権限一覧](Permissions-and-HostServices#2-コア権限) |
| バージョンで拒否 | SemVer でない、先頭ゼロ | `0.1.0` の形式 |
| 予約パスで拒否 | `.w2in/`、`__w2in/`、`META-INF/` を content に含めた | 予約ディレクトリを除く |

## 2. 権限エラー

ack の `code` で区別します。

| code | 意味 | 対処 |
| --- | --- | --- |
| `PERMISSION_NOT_DECLARED` | manifest に宣言が無い | manifest に権限を追加して再ビルド・再承認 |
| `PERMISSION_DENIED` | 宣言はあるが未承認 | 承認画面または Permissions で許可 |
| `PERMISSION_REVOKED` | 承認後に剥奪された | 再承認する。UI は権限なしで動き続けるべき |
| `NOT_SUPPORTED` | ランタイム/transport が未実装 | capability を確認し、機能を無効化 |
| `NOT_CONNECTED` | ホスト未接続 | Display などを起動・接続 |
| `NOT_ACTIVE` | 背面・停止・未ハンドシェイク | 前面に戻す。hello 済みか確認 |
| `INVALID_ARGUMENT` | 引数不正 | `detail`（`invalid_scancode`, `input_limit`, `text_unsupported` など）を確認 |

権限エラーでセッションや RDP が終了することはありません。Input 側が例外で UI を止めていないかも確認してください。

## 3. SDK が動かない

| 症状 | 原因 | 対処 |
| --- | --- | --- |
| `W2IN is not defined` | SDK を読み込んでいない | `/__w2in/sdk.js` を読み込む |
| SDK が 404 | パスが違う、ランタイムが配信していない | 相対パス `/__w2in/sdk.js` を使う。予約パスはパッケージに含めない |
| `bridge_unavailable` | 通常のブラウザで開いている | ランタイムで実行するか、テスト用モックを使う |
| `native bridge is unavailable` ログ | 同上 | 同上 |
| `ready` が来ない | hello 前、セッション未承認、背面 | `client.hello` が送られたか、前面か確認 |
| `display` が null | `display.config` がまだ来ていない、`display.info` 未承認 | `W2IN.on('config', ...)` で待つ。接続直後に 1 回だけ届く |
| storage が timeout | 権限なし、応答なし | `storage.private` の承認を確認 |

## 4. 入力がリモートに届かない

1. セッションが前面で hello 済みか（`NOT_ACTIVE` が出ていないか）。
2. トランスポートが `connected` か（`transport.state`）。
3. 権限が実効権限に含まれているか（`session.ready.permissions`）。
4. ack が `ok:true` か。`ok:true` でもホスト到達は保証されない。
5. ホスト側の入力ログを見る（WingRDP Display の logcat など）。
6. RDP セッション自体が接続されているか。Display のログは RDP 未接続時のみ画面に出る。
7. legacy TCP の場合は 1 クライアント制限に当たっていないか。

> RDP への最終入力注入は代表が 2026-12-15 に確認済みです（詳細は未記録）。ただし Display がイベントを受理したことと、特定の RDP セッションへ届いたことは別であり、ack もありません。届かない場合は上記 1〜7 を確認してください。

## 5. キー・ボタンが残る

- Input の `releaseAll()` を呼ぶ。
- `session.disconnect` で解放 → 切断する。
- ホストを切断・再接続する。
- ホスト側には自動解放がないため、必要なら RDP セッション側で対処する。
- アプリを強制終了した場合は最終フレームを失い得る。

Input 側は `pointerup` / `pointercancel` / `blur` / `visibilitychange` で必ず up を送ってください。

## 6. 保存データが残らない・読めない

| 症状 | 確認 |
| --- | --- |
| 保存したのに消える | `storage.private` を承認したか。`storage.set` の ack が `ok` か |
| 更新後に preset が無い | 署名者や ID が変わっていないか。trust 変更は名前空間を引き継がない |
| 同じ ID なのに読めない | 別の署名鍵・未署名の別インストールではないか |
| localStorage が消えた | WebView origin の状態。trust 変更や WebView 再生成で変わり得る。永続データは `storage.private` へ |
| 大きな値が失敗する | 64 KiB 上限、合計 256 KiB、16 KiB メッセージ上限 |
| 削除後も残る | `storage.private` は Input 削除時に「残す」を選ぶと残る。完全削除は未保証 |

## 7. 文書 API

| 症状 | 確認 |
| --- | --- |
| `document.open` が失敗 | `storage.document` 権限、ユーザー操作（実際のタップ）があるか |
| `document_request_pending` | 同時に 1 件だけ。前の要求が終わるのを待つ |
| キャンセルで reject | 現行 SDK は `Error` で reject する。`document` イベントも確認し、例外で UI を止めない |
| サイズで失敗 | 256 KiB の UTF-8 テキストか |
| 権限剥奪 | ピッカー表示中は未検証。結果前後で再認可される |

## 8. ポインタの動きがおかしい

- `pointer.move` は W2IN ポインタ単位で、transport はスケーリングしません。
- ホスト（WingRDP Display）が自身の感度を適用します。
- Input 側で「2 倍されている」前提の補正を入れていないか確認してください。それは文書の誤りに基づく補正です。
- 巨大な `dx`/`dy` は ±2048 で拒否されます。
- 2 本指スクロールの `dy` 符号はホストの自然スクロール設定と組み合わさります。

## 9. 画面・viewport

- 回転・分割・IME で `viewport.changed` が届きます。最初の値をキャッシュしない。
- `insetsCss` または `env(safe-area-inset-*)` を使う。
- Box の管理画面は Input の viewport に含まれない。
- WebView のベンダー差で見た目が異なることがあります。

## 10. 更新・ロールバック

| 症状 | 確認 |
| --- | --- |
| 更新できない | バージョンが SemVer か、署名者が同じか |
| ダウングレードを求められる | 明示的な承認が必要 |
| 権限が増えた | 新権限は再承認が必要 |
| 保存データが無い | trust 変更は引き継がない。移行は別承認 |
| 更新後に起動しない | 旧版が保持されているか。版管理画面でロールバック |
| 再起動後に状態が変 | 中断した staging/journal の復旧。起動時に処理される |

## 11. ビルド

| エラー | 対処 |
| --- | --- |
| Gradle が Java を見つけない | JDK 17 を設定 |
| Android SDK が見つからない | `ANDROID_HOME` または `local.properties` の `sdk.dir`（Box ビルド時） |
| `:tools:run` が失敗 | JDK/Gradle の設定、引数の順序 |
| 署名検証失敗 | ビルド後に manifest を編集していないか |
| ZIP が不正 | 手動 ZIP のパス・ルート配置 |

## 12. それでも解決しない場合

報告に含めるもの:

- W2IN Box のバージョン（例: 1.0.0）、参照コミット
- 端末・OS / API
- Input の manifest（秘密を除く）
- エラーコードと `detail`
- 再現手順
- 期待結果と実際の結果
- 「ソース確認 / 実測 / 未検証」のどれか

RDP 資格情報、秘密鍵、トークンを含めないでください。

## 13. Back ジェスチャーとフリックが競合する

**症状**: Input のフリック操作中に Android のシステム戻るジェスチャーが働き、意図せず W2IN Box の管理メニューへ遷移することがある、との報告があります。

**状態**:

- この環境では再現・確認していません（未検証）。
- Runtime 側のナビゲーション制御について改善を検討しています。研究バックログは `docs/32-back-navigation-research-backlog.md` にあります（BN-1〜BN-5）。
- 修正時期は未定です。

**当面の確認**:

- フリックの開始位置が画面端の戻るジェスチャー領域に重なっていないか。
- 管理メニューへ遷移した場合、Back で Input に戻れるか。
- Input 側にページ内の閉じる操作や代替ナビゲーションがあるか。

**設計上の注意**: パッケージが Runtime の管理 UI や緊急脱出経路を完全に塞げるようにしてはなりません。

## 次に読む

- [FAQ](FAQ)
- [セッション・プロトコル](Protocol)
- [W2IN Box](W2IN-Box)
- [Runtime セキュリティ](Runtime-Security)
