# Runtime セキュリティ

[English](Runtime-Security-EN) | **日本語**

> **位置付け**: セキュリティ解説。規範は `spec/01-overview.md` §3.3 と `spec/07-web-environment.md`。参考: `docs/07-threat-model.md`、`docs/14-security-review.md`。参照コミット `e1abd50`。
> **凡例**: MUST / SHOULD / MAY は規格要件。「参照実装」は W2IN Box の挙動。「未検証」は確認されていない事項。
> **注意**: Beta の仕様・実装は監査を受けていません。このページは安全性の保証ではありません。

## 1. 資産

| 資産 | 重要度 | 所在 |
| --- | --- | --- |
| RDP セッションの制御（入力） | 高 | ホスト |
| RDP 資格情報 | 最高 | ホストのみ。W2IN には渡さない |
| 端末の他アプリ・データ | 高 | OS |
| ユーザーの意図（誤操作しないこと） | 高 | UI |
| パッケージの保存データ | 中 | ランタイム専用領域 |
| パッケージの身元・整合性 | 中 | manifest / 署名 |
| 端末の可用性 | 中 | ランタイム |

W2IN が**持たない**もの: 画面内容、RDP 資格情報、ファイルシステム、ネットワーク、Android 入力注入権限。

## 2. 想定攻撃者

1. **悪意あるパッケージ作者** — 任意の HTML/JS を同梱できる。
2. **パッケージの改変者** — 配布経路で ZIP を差し替える。
3. **同一端末の悪意あるアプリ** — loopback の入力ポートに接続できる。
4. **ユーザーの誤操作** — 権限を過剰に許可する。
5. **ネットワーク攻撃者** — W2IN の外（RDP 自体の脅威）。

## 3. 必須の防御

- パッケージを**既定で untrusted** として扱う。
- ZIP のパス・重複・サイズ・エントリ数を検証する。
- manifest を厳格に検証し、未知の権限を拒否する。
- integrity と署名を、ある場合には必ず検証する（fail closed）。
- 権限は宣言 ∩ 承認 ∩ 実装。
- 入力には前面・ハンドシェイク済み・停止していないセッションを要求する。
- 押下台帳で解放を保証する。
- 保存領域と origin をパッケージ/trust identity ごとに分離する。
- ネットワークを遮断する。
- RDP 資格情報を渡さない。
- 承認 UI をランタイムが所有する。
- 古いページのメッセージを新しいセッションに混ぜない（世代バインディング）。
- ホスト API には実際のユーザー操作を要求する。

## 4. 脅威と対策

`docs/07-threat-model.md` の要約です。

| # | 脅威 | 主な対策 | 残存リスク |
| --- | --- | --- | --- |
| T1 | パッケージからのデータ持ち出し | ネットワーク全面禁止、CSP、`file://`/`content://` 遷移禁止、origin 分離、ファイル選択/カメラ/マイク/位置情報/ネイティブダイアログ拒否 | WebView の未知のバイパス、将来の機能追加。端末内サイドチャネルは対象外 |
| T2 | パス・トラバーサル / ZIP 爆弾 | 絶対パス・`..`・`\`・`:`・NUL 拒否、重複拒否、サイズ/数上限、検証後展開、staging → rename | 上限内のメモリ圧迫 |
| T3 | 整合性の偽装・改変 | 全ファイル列挙、SHA-256 照合、余剰/欠落拒否、manifest バイト列への署名、署名には integrity 必須 | 攻撃者が自分の鍵で再署名した場合は「改変されていない」ことしか分からない |
| T4 | 発行者のなりすまし | 「自己申告」表示、鍵指紋の TOFU、鍵変更時の再承認 | 初回接触の鍵が正しい保証はない。`publisher.id` の一意性・鍵所有は中央の信頼なしには検証できない。失効・ローテーション未実装 |
| T5 | 過剰な権限・誤操作 | 権限分割、required/optional、理由表示、承認の束縛、実行中の剥奪、剥奪時の解放 | 全許可した場合は入力と保存を自由に使える。自動化は権限に含まれる |
| T6 | 押下キーの残留 | 単一台帳、blur/破棄/停止/切断/剥奪/明示 disconnect で解放、逆順解放、flush 待ち | プロセス即時 kill・電源断。ホストに自動解放が無い |
| T7 | ローカルアプリによる入力乗っ取り | ホストは legacy クライアントを untrusted として扱い、Android 入力注入を許可しない。RDP 入力だけに限定 | RDP セッションへの不正入力は防げない。認証付きトランスポートは未実装 |
| T8 | メッセージ flood / DoS | 16 KiB、400 msg/s・バースト 200、キー 16、ボタン 2、デルタ ±2048、ホイール ±1200、テキスト 64、保存 256 KiB | 上限内の高頻度入力でホストを飽和させ得る |
| T9 | WebView / ブリッジの脆弱性 | 公開ブリッジは `post`/`log` のみ、JSON 戻り値、origin 分離、ネイティブダイアログ拒否、`addJavascriptInterface` は自前 WebView のみ | WebView エンジンの 0-day、`evaluate` 経由の注入。UI 表示時のエスケープが必要 |
| T10 | サプライチェーン（SDK / ビルド） | SDK はランタイム配信、決定的 ZIP、依存は Apache-2.0 中心 | 配布 APK の署名鍵・開発鍵の管理は運用課題。秘密鍵は git 管理外 |
| T11 | RDP 資格情報の漏洩 | パッケージ API に資格情報が存在しない。config のみ転送 | ホスト側の実装・ログに依存。W2IN は関与しない |
| T12 | 承認 UI の偽装・更新時の権限昇格 | 承認 UI は WebView の外でランタイムが生成、ネイティブダイアログ拒否、承認を指紋・鍵・権限に束縛、鍵変更で再承認 | ユーザーが警告を読まずに承認する。初回 TOFU の限界 |
| T13 | 追加ホスト API の悪用 | 選択された文書だけを 256 KiB で渡す。自動選択不可。クリップボードは書込のみ・8 KiB・前面のみ。共有はテキストと件名のみ。触覚は前面のみ | ユーザーが悪意ある文書を選ぶ。共有先アプリの挙動。触覚の物理差 |
| T14 | パッケージ切替時の古い JavaScript | `RuntimeBinding` の世代番号、旧世代の `closed`、破棄後の post/log 拒否、history/form data 消去 | WebView エンジンの未知の不具合。競合の自動再現テストは未作成 |
| T15 | パッケージ ID なりすましによる保存領域アクセス | 保存領域と origin を「パッケージ ID + 署名鍵指紋」（未署名はインストール ID）で分離。旧 ID のみの領域は承認後にコピー | 同じ ID の未署名同士は同一名前空間。旧 origin の localStorage は自動移行しない |

## 5. WebView サンドボックス（参照実装）

`WebRuntime` の要点:

- origin はパッケージ ID と trust identity（署名鍵指紋、未署名はインストール ID）から導出される `https://p-<hash>.w2in.local`。trust identity が違えば別 origin になる。
- `shouldInterceptRequest` はパッケージ内の安全な相対パスのみを配信し（`.w2in/`、`META-INF/`、`__w2in/` などの予約パスは除外）、canonical path を検証する。`WebViewAssetLoader` は使っていない。
- `cacheMode = LOAD_NO_CACHE`、DOM storage 有効、database 無効、Cookie 拒否。
- ナビゲーションは同一パッケージ origin のみ。`file://`、`content://`、`javascript:`、外部 URL は拒否。
- CSP: `default-src 'self'`、`connect-src 'none'`、`frame-src 'none'`、`object-src 'none'`、`worker-src`、`child-src`、`manifest-src`、`prefetch-src` も制限。
- JS bridge は `W2INNative.post(json)` と `log(text)` だけ。
- ファイル選択、カメラ/マイク、位置情報、ネイティブ JS ダイアログを拒否。HTML `<dialog>` は許可。
- HTML 配信時にランタイム所有の shim を先頭へ注入し、`navigator.clipboard` / `geolocation` / `mediaDevices` / `getUserMedia` と copy/cut/paste の `execCommand` を無効化（多層防御）。
- viewport 変化を `viewport.changed` で通知。

> `docs/08-architecture.md` §8.4 も、現在は origin を storageSubject（Package ID + trust identity）から導出し、パッケージルートを配信する記述になっています。`spec/README.md` §3 は、具体的な origin のホスト名・ハッシュ式を**実装固有**（規格要件ではない）としています。

> **重要**: shim による JS API の隠蔽は**多層防御であり、セキュリティ境界ではありません**。境界は WebView の設定、CSP、ナビゲーション遮断、権限付きブリッジです。悪意あるページはここに列挙されていない WebView 固有 API を見つけるかもしれません。

## 6. ホスト API とユーザー操作

権限と前面チェックだけでは「ユーザー操作に由来する」ことを証明できません。JavaScript の自己申告は信頼できません。参照実装は Activity の `dispatchTouchEvent` / `dispatchKeyEvent` で**実際の**操作を記録し、`clipboard.write` / `storage.document` / `system.share` が 1 回の操作を消費します。合成 DOM イベントは数えません。

残存リスク: パッケージは短い時間枠内で複数回呼び得る。レート制限は被害を抑えるが、意図の証明にはならない。ユーザーが別の理由で操作している間にクリップボードを書くこともできる。

## 7. 保存領域と origin の分離

- 署名付き: パッケージ ID + 署名公開鍵の SHA-256。
- 未署名: パッケージ ID + 永続インストール ID。
- 同じ署名者・同じ ID の通常更新は同じ名前空間。
- 別署名者、署名↔未署名は別名前空間・別 origin。
- trust 変更をまたぐ移行は別承認。W2IN private storage のみコピーし、元を保持。
- WebView の localStorage / IndexedDB はランタイムが移行できない。

## 8. パッケージ検証の要点

- ZIP パス検証（絶対パス、`..`、`\`、`:`、NUL、重複）。
- サイズ・エントリ数上限。
- manifest の厳格な検証。
- entry の存在。
- integrity がある場合の全件照合（過不足なし）。
- 署名がある場合の Ed25519 検証と integrity 必須。
- 検証完了前に書き込まない。
- staging → rename。
- 展開後に再ハッシュし、保存メタデータだけを信頼しない（更新時）。

## 9. セキュリティ上の前提

- OS と HTML エンジンには最新の修正が適用されている。
- 端末はユーザーが管理し、他アプリは信頼できるとは限らない。
- loopback の入力ポートは同一端末の任意アプリから到達可能。
- ユーザーは権限ダイアログを読む（が誤操作は起こり得る）。
- Beta の仕様・実装は監査を受けていない。

## 10. やっていはいけないこと

- 署名済みだから安全、公式だと表示する。
- legacy TCP が untrusted であることを理由に Android 側の保護を弱める。
- RDP 資格情報を Input に渡す。
- WebView の shim をセキュリティ境界とみなす。
- 未検証の機能を検証済みと記録する。

## 11. 検証済み・未検証

検証済み（参照実装の記録）:

- JVM テスト: 権限の積、ホスト API 拒否、文書結果の束縛、解放順、不正メッセージ、アーカイブ上限、origin ポリシー。
- G8341: 外部・loopback・予約 manifest・ランタイムメタデータ・WebSocket の遮断。
- G8341: VN と FX の origin が異なり localStorage が越えない。
- G8341: 署名者指紋・未署名インストール ID でネイティブ保存領域と origin が分かれる。

代表により確認済み:

- 実 RDP セッションへの最終入力注入（2026-12-15）。入力種別・端末・ホストの詳細は未記録（`docs/26` の追記、`docs/30` §30.5）。

未検証:

- セッション切替競合の実機再現。
- SAF ピッカー表示中の `storage.document` 剥奪。
- すべての WebView バージョン・ベンダービルド。
- Web 実行環境プローブの実機実行。
- アクセシビリティ監査、性能の定量評価。

## 次に読む

- [Runtime 開発](Runtime-Development)
- [適合性と互換性](Runtime-Conformance)
- [権限と Host Services](Permissions-and-HostServices)
- [W2IN Box](W2IN-Box)
