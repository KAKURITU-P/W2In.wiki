# 仕様の概要と用語集

[English](Specification-Overview-EN) | **日本語**

> **位置付け**: 規格解説。W2IN 0.1 Beta / protocol v1。規範原本は `docs/03-spec.md`、`docs/04-protocol.md`、`docs/05-package-format.md`、`schemas/`。参照コミット `e985a50`。
> **凡例**: MUST / SHOULD / MAY は規格要件。「参照実装」は W2IN Box の挙動。「提案」は未承認の将来構想。

## 1. 仕様の範囲

W2IN 0.1 は次を定めます。

1. **パッケージ層** — ZIP レイアウト、manifest、任意の整合性、任意の署名、権限宣言。実装非依存。
2. **セッション層** — WebView（または他の HTML 実行環境）とランタイムの間の JSON メッセージ。実装非依存だが、ランタイムの能力に依存する。
3. **ランタイム層** — 権限、承認、押下台帳、リソース制限、UI の強制。
4. **トランスポート層** — ホストへの入力経路。**W2IN 仕様の一部ではない。**

HTML/CSS/JS が主要な開発技術です。WebView は参照実装の一手段にすぎません。SDK は任意で、実装は独自 SDK を持つことができます。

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
| **能力 (capability)** | ランタイムが実装する機能。権限の付与ではない |
| **ハンドシェイク** | `client.hello` と `session.ready` のやり取り |
| **アクティブセッション** | ハンドシェイク済みで、前面にあり、停止していないセッション |
| **保持入力 (held input)** | down を送ったがまだ up を送っていないキー・ボタン |
| **パッケージ指紋** | `.w2in` 全体の SHA-256 |
| **署名鍵指紋** | 署名に使われた公開鍵の SHA-256 |
| **未署名インストール ID** | 未署名パッケージのインストールを識別する永続 ID |
| **trust identity** | 署名付きなら署名鍵指紋、未署名ならインストール ID |
| **TOFU** | Trust On First Use。初回承認時に鍵指紋をピン留めする方式 |
| **適合性 (conformance)** | 規格の要件を満たすこと。認証プログラムではない |

## 3. セキュリティ原則（規範）

`docs/03-spec.md` §3.3 の規範原則です。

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

## 5. バージョンの種類

これらは独立しています（[更新とバージョン](Updates-and-Versions)）。

| 名前 | 現在の値 | 意味 |
| --- | --- | --- |
| `specVersion` | `0.1`（`0.1.x` 可） | パッケージ仕様 |
| `protocolVersion` | `1` | セッション層のワイヤ互換 |
| package `version` | Input ごと | Input の SemVer |
| SDK version | `0.1` | `window.W2IN.version` |
| W2IN Box version | 例: `0.1.0-beta.9` | 参照ランタイムのアプリ版 |

- 破壊的変更は `protocolVersion` を上げ、manifest の `protocol.min/max` で交渉する。
- 0.1 の間は互換保証をしない。

## 6. 適合性の役割

`docs/03-spec.md` §3.10 より。

**ランタイム**は次を満たします。

- manifest を厳格に検証し、未知の権限を拒否する。
- セッション層のメッセージを検証し、ack を返す。
- 実効権限を計算し、未認可操作を転送しない。
- 押下台帳を持ち、解放を保証する。
- 実装する capability を `session.ready` で正しく列挙する。
- 実装しない機能を「実装済み」と詐称しない。

**パッケージ**は次を満たします。

- 有効な manifest と entry を持つ。
- 要求する権限を最小にする（SHOULD）。
- `client.hello` を最初に送る。
- 受信した `error` を無視せず、必要に応じて UI に出す（SHOULD）。

**アダプタ**は次を満たします。

- 対象ホストのプロトコルに忠実で、W2IN の意味論を壊さない。
- 能力差（認証なし・ack なし等）を文書化する。
- 切断時に二重入力を避ける（再送より取りこぼしを選ぶ）。

## 7. 非目標

- RDP クライアント自体の再実装。
- Android への入力注入（untrusted 経路のみ）。
- パッケージストア、決済、配信、DRM。
- 特定 UI フレームワークの強制。
- VN/FX の完全なコード移植（操作互換を評価する）。

## 8. 規範ソースの優先順位

矛盾を解消するときの優先順位（`docs/19-specification-maturation.md` §19.17）:

1. 規範仕様の本文
2. JSON Schema とプロトコル定義
3. テストベクタ
4. SDK と型定義
5. 参照実装
6. 実装固有のメモ

実装と仕様が食い違う場合、誤った文書に合わせて実装を変えるのではなく、調査・証跡記録・適切な修正を行います。`pointer.move` の倍率問題はその前例です。

## 9. 中核原則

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
