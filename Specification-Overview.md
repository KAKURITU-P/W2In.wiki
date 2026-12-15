# 仕様の概要と用語集

[English](Specification-Overview-EN) | **日本語**

> **位置付け**: 規格解説。**W2IN 1.0（2026-12-15 制定）**、package `specVersion` 0.1、session `protocolVersion` 1。規範原本は `spec/`（索引: `spec/README.md`）、`schemas/`、SDK 型定義、`conformance/`。参照コミット `e1abd50`（2026-12-15）。W2IN Box の製品版は v1.0.0、WOSP は Draft。
> **凡例**: MUST / SHOULD / MAY は規格要件（`spec/CONVENTIONS.md`）。「参照実装」は W2IN Box の挙動。「提案」は未承認の将来構想。「未検証」は確認されていない事項。

## 1. 仕様の範囲

W2IN 1.0（2026-12-15 制定）は次を定めます。

1. **パッケージ層** — ZIP レイアウト、manifest、任意の整合性、任意の署名、権限宣言。実装非依存（`spec/03`）。
2. **セッション層** — HTML 実行環境とランタイムの間の JSON メッセージ、ack、イベント、サイズ契約（`spec/02`）。
3. **ランタイム層** — 権限、承認、押下台帳、リソース制限、UI の強制（`spec/04`、`spec/05`）。
4. **Web 実行環境** — HTML 実行環境が提供すべき最小契約（`spec/07`）。
5. **トランスポート層** — ホストへの入力経路。**W2IN 仕様の一部ではありません。**

HTML/CSS/JS が主要な開発技術です。WebView は参照実装の一手段にすぎません。SDK は任意で、実装は独自 SDK を持つことができます。

> **規範文書の言語**: `spec/01`–`04` は日本語、`spec/05`–`08`、`README`、`CONVENTIONS` は英語です。公式な翻訳の位置付けはまだ定義されていません。この Wiki の英語版は説明の翻訳であり、規範ではありません。

## 2. 用語集

| 用語 | 定義 |
| --- | --- |
| **パッケージ** | `.w2in`（ZIP）。`manifest.json`、HTML entry、任意の `content/` 資産と `META-INF/` を持つ |
| **ランタイム** | パッケージを検証・実行するホスト。例: W2IN Box |
| **ホスト** | RDP 表示側。例: WingRDP Display / SWingRDP |
| **トランスポート** | ランタイムからホストへ入力を運ぶ経路。例: legacy TCP adapter |
| **アダプタ** | トランスポートを W2IN の入力イベントに接続する実装 |
| **セッション** | 1 パッケージの実行と、その実行環境 ↔ ランタイム間の状態 |
| **承認 (approval)** | ユーザーがパッケージの実行と権限付与を明示的に許可すること |
| **押下台帳 (ledger)** | 送信済みの key/button down を追跡し、必ず up に戻すための状態 |
| **実効権限** | 宣言 ∩ ユーザー承認 ∩ ランタイム実装 |
| **能力 (capability)** | ランタイムが実装する機能。権限の付与ではない。v1 では不透明な文字列で、完全一致で検出する |
| **ハンドシェイク** | `client.hello` と `session.ready` のやり取り |
| **アクティブセッション** | ハンドシェイク済みで、前面にあり、停止していないセッション |
| **保持入力 (held input)** | down を送ったがまだ up を送っていないキー・ボタン |
| **パッケージ指紋** | `.w2in` 全体の SHA-256 |
| **署名鍵指紋** | 署名に使われた公開鍵の SHA-256 |
| **未署名インストール ID** | 未署名パッケージのインストールを識別する永続 ID |
| **Package ID** | `manifest.id`。自己申告の論理 identity |
| **Trust identity** | 署名付きなら署名公開鍵の SHA-256、未署名なら永続インストール ID |
| **Storage principal** | Package ID + Trust identity。保存領域の分離単位 |
| **Content identity** | `.w2in` 全体の SHA-256。作者を示さない |
| **TOFU** | Trust On First Use。初回承認時に鍵指紋をピン留めする方式 |
| **適合性 (conformance)** | 規格の要件を満たすこと。認証プログラムではない |
| **プロファイル** | 適合性の主張の範囲。Package / Runtime / Adapter / SDK（任意） |

## 3. セキュリティ原則（規範）

`spec/01-overview.md` §3.3 の規範原則です。

1. パッケージは**既定で untrusted**。署名の有無は信頼の代替にしない。
2. 権限は**既定で拒否**。宣言・承認・実装のすべてが揃ったものだけを有効化する（MUST）。
3. 入力の送出には、有効な実行セッション（ハンドシェイク済み、前面、停止していない）を必要とする（MUST）。
4. パッケージに公開する API は**許可された入力と保存**だけ。生の RDP、ファイル、ソケット、Android 入力、プロセス API を公開してはならない（MUST NOT）。
5. RDP の資格情報・セッション秘密をパッケージへ渡してはならない（MUST NOT）。
6. ネットワーク（インターネット / LAN / localhost）は既定で無効。パッケージは外部へ通信できない（MUST NOT）。
7. ユーザー承認なしに権限を付与してはならない（MUST NOT）。
8. down を送った key/button は、blur・切断・終了・権限剥奪・明示要求のいずれでも up に戻す（MUST）。戻せない場合は「送れなかった」ことを記録する。
9. 実装は未知の権限・未知のメッセージ・範囲外の値を拒否する（MUST）。
10. パッケージ固有の例外処理をランタイムに入れてはならない（MUST NOT）。
11. 権限エラーは入力・セッション・RDP を終了させない。構造化エラーを返す（MUST）。
12. 権限の説明は開発者の主張とランタイムの検証結果を区別して表示する（MUST）。

## 4. 身元の区別

これらは**別物**です。混同しないでください。

| 概念 | 何を表すか | 誰が保証するか |
| --- | --- | --- |
| package identity | `manifest.id` + version | パッケージ作者（自己申告） |
| publisher identity | `manifest.publisher` | パッケージ作者（自己申告） |
| developer info | `manifest.developer` | パッケージ作者（自己申告） |
| integrity | `integrity.files` の SHA-256 | 改変検出のみ |
| package fingerprint | `.w2in` 全体の SHA-256 | 改変検出のみ |
| signature | `META-INF/publisher.sig`（Ed25519） | 鍵の同一性のみ。信頼の根拠は別途必要 |
| key continuity | 署名鍵指紋のピン留め | ユーザー承認 + ランタイム |
| user approval | 実行・権限の同意 | ユーザー |
| granted permissions | 実際に有効な権限 | ランタイム |
| runtime session auth | セッション ID / ハンドシェイク | ランタイム |
| remote desktop auth | RDP の資格情報 | ホスト（W2IN の外） |

> **重要**: 署名は「この manifest がこの鍵の持ち主によって作られ、改変されていない」ことを示しますが、**発行者が誰か**は保証しません。`publisher.id` と鍵の結び付きも保証されません。

`spec/04` §6.12 は Package ID・Trust identity・Content identity を別概念として扱うことを MUST とし、Package ID だけを認証・分離境界にすることを禁止しています（MUST NOT）。具体的な分離機構（Web Origin、パーティション、コンテナ等）は実装定義です（MAY）。

## 5. バージョンとリリースの軸

これらは**独立**しています（`spec/06-compatibility.md`）。

| 軸 | 現在の値 | 意味 |
| --- | --- | --- |
| **W2IN 規格** | **1.0（2026-12-15 制定）** | 規範文書の改訂。1.0 は安定性の宣言で、機能追加ではない |
| **package `specVersion`** | **0.1**（`0.1.x` 可） | `.w2in` の manifest / パッケージ形式。**規格の版ではない** |
| **session `protocolVersion`** | **1** | ワイヤ・メッセージ互換 |
| 拡張 | なし | capability-gated の将来拡張 |
| SDK | 0.1 | 任意の公式 SDK。独自の 1.0 まで 0.x |
| **W2IN Box** | **1.0.0**（versionCode 13） | Android 参照実装の製品版 |
| Input | 個別 | 各パッケージの SemVer |
| **WOSP** | **Draft** | 仕様の運用ポリシー。採用前 |

- **W2IN 1.0 は package 0.1・protocol 1 のままでよい**（MAY）。
- `specVersion` はパッケージ形式の版であり、W2IN 規格 1.0 を意味しません。
- 製品のバージョンから規格の適合性を推定してはなりません（MUST NOT）。
- W2IN Box v1.0.0 は製品リリースであり、W2IN 1.0 の制定ではありません。

## 6. W2IN 1.0 が意味すること・意味しないこと

**意味すること（安定性の宣言）**

- 規範文書が特定され、一貫している。
- パッケージ形式とプロトコルの意味が 1.x 系で凍結される。
- 1.x ランタイムは 0.1 の機能だけを使うパッケージを形式・互換性の水準で受理する。
- 互換性と廃止の規則が公開される。
- 主張するプロファイルに対応する適合性テストが存在する。
- セキュリティ境界が記述される。
- WOSP の状態が定義される。

**意味しないこと**

- すべての任意 capability やホスト API。
- Android、WebView、特定 OS。
- TOFU / 明示承認を超える署名の信頼。
- RDP セッションの安全性。
- 第三者の特許からの自由。
- W2IN Box の完全適合。
- すべての 0.2 提案の実装。

> **状態の注意**: W2IN 1.0 は 2026-12-15 に正式制定されました（`spec-v1.0`）。規範文書の索引は `spec/README.md`、制定記録は `spec/09-adoption.md` です。

### 規格タグの履歴

| タグ | コミット | 意味 |
| --- | --- | --- |
| `spec-v1.0-rc1` | `de66a36` | RC1 公開レビュー |
| `spec-v1.0-rc2` | `59d2e15` | RC2 公開レビュー |
| **`spec-v1.0`** | **`e1abd50`** | **正式制定（2026-12-15）** |

製品タグ（`v1.0.0-rc.1`、`v1.0.0`）は別名前空間です。

## 7. 適合性プロファイルと主張

`spec/05-conformance.md` より。認定制度は存在せず、「W2IN certified」と表示してはなりません。

| プロファイル | 対象 | 最低限の主張 |
| --- | --- | --- |
| **Package** | `.w2in` | パッケージ形式と使用するプロトコル・メッセージ |
| **Runtime** | パッケージを実行するホスト | パッケージ検証、権限強制、セッション、制限 |
| **Adapter** | W2IN 入力からホストへの橋渡し | 保持する W2IN 意味論と、ホスト側で満たせない制限 |
| **SDK（任意）** | 公式 SDK または別のクライアントライブラリ | 実装する API 表面 |

主張には、規格バージョン、プロトコル版、プロファイルと capability、未対応 capability、必要ならプラットフォームを書きます。部分的な主張は、満たしていない MUST を列挙しなければなりません。

例:

> 「W2IN 1.0 runtime、protocol 1、キーボードとポインタ、legacy TCP adapter、`input.display-touch` 非対応」

W2IN Box は完全適合ではありません（`spec/08-reference-implementation-status.md`）。

## 8. 互換性ポリシー

`spec/06-compatibility.md` の要約:

- 1.x ランタイムは `specVersion` 0.1 / 0.1.x で protocol 1 を含むパッケージを形式・互換性の水準で**受理 MUST**。
- 「0.1 だから実行する」ではありません。不正署名、未宣言・未承認の権限、承認の欠如、範囲外の値は従来どおり拒否します。
- 1.x で権限識別子を削除してはなりません。まず廃止予定にします。
- 未知のメッセージは拒否しますが、capability-gated のメッセージは追加できます。
- セキュリティ境界（生の RDP・ネットワーク・ファイル・Android 入力 API を渡さない）を維持します。
- 破壊的変更は major 版と移行ノートを必要とします。
- 廃止機能は 1.x で利用可能なまま残し、削除は次の major で行います。

## 9. 最小 Web 実行環境

`spec/07-web-environment.md` は、特定の OS・ブラウザエンジン・WebView を要求せず、次を MUST とします（要約）。

- HTML / DOM、CSS（Flexbox / Grid）
- ECMAScript 2017（`async` / `await` を含む）
- `Promise`, `JSON`, `Map`, `Set`, `Symbol`, `Array.from`, template literals
- タイマー
- Pointer Events とキーボードイベント
- focus、テキスト入力、IME composition、HTML `<dialog>`
- UTF-8
- パッケージ origin からの相対リソース読み込み
- W2IN メッセージチャネル

外部ネットワーク、パッケージ間保存、ネイティブ API、任意ファイルアクセス、クリップボード読取、カメラ・マイク・位置情報、RDP 資格情報を公開してはなりません（MUST NOT）。`conformance/web-environment/` に手動プローブがあります。

## 10. 規範ソースの優先順位と文書クラス

`spec/CONVENTIONS.md` §11 の優先順位:

1. `spec/` の規範仕様本文
2. JSON Schema とプロトコル定義
3. 適合性ベクタ
4. SDK と型定義
5. 参照実装
6. 実装メモ・informative 文書

文書クラス: **Normative**（要件を持つ）、**Informative**（説明・記録）、**Implementation note**（特定実装）、**Verification record**（検証記録）、**Proposal**（未実装の将来設計）。

実装と仕様が食い違う場合、誤った文書に合わせて実装を変えるのではなく、調査・証跡記録・適切な修正を行います。`pointer.move` の倍率問題はその前例です。

## 11. 非目標

- RDP クライアント自体の再実装。
- Android への入力注入（untrusted 経路のみ）。
- パッケージストア、決済、配信、DRM。
- 特定 UI フレームワークの強制。
- VN/FX の完全なコード移植（操作互換を評価する）。

## 12. 中核原則

> Common APIs, individual permissions, non-destructive rejection, transparent trust decisions, and freedom of implementation.

- **共通 API** — Input 間で同じ API。
- **個別の権限** — 権限ごとに承認。
- **非破壊的な拒否** — 拒否してもセッションを壊さない。
- **透明な信頼判断** — 主張と検証結果を分ける。
- **実装の自由** — 特定の OS・レンダラ・SDK を強制しない。

## 次に読む

- [パッケージ形式](Package-Format)
- [セッション・プロトコル](Protocol)
- [権限と Host Services](Permissions-and-HostServices)
- [適合性と互換性](Runtime-Conformance)
