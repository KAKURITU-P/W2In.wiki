# W2IN とは

[English](What-is-W2IN-EN) | **日本語**

> **位置付け**: 規格解説。参照版: W2IN 1.0（2026-12-15 制定）/ package 0.1 / protocol v1、参照コミット `e1abd50`（2026-12-15）。
> **凡例**: MUST / SHOULD / MAY は規格要件。「参照実装」は W2IN Box の挙動。「提案」は未承認の将来構想。「未検証」は確認されていない事項。

## 1. 一言でいうと

**W2IN は、リモートデスクトップ用の Input パッドを配布・実行するための、実装非依存のパッケージ形式と制限付き実行環境の規格**です。

- パッケージ `.w2in` は **ZIP** で、`manifest.json` と HTML のエントリポイント、任意の CSS / JavaScript / 画像などを含みます。
- Input の主要な開発技術は **HTML / CSS / JavaScript** です。
- ランタイムは、生の RDP・ファイルシステム・ネットワーク・ネイティブ入力 API ではなく、**権限で制御された小さな入力 API** をパッケージに公開します。
- 公式 SDK は**任意**です。SDK を使わなくても、プロトコルに従えば Input を実装できます。

```
.w2in (ZIP) ──► Runtime ──► Transport ──► Host / Remote desktop
   manifest        package validation      (implementation-defined)
   content/        permission intersection
                   input ledger
```

> **規格上の要点**: トランスポート層は W2IN 仕様の一部ではありません。W2IN が定めるのは、パッケージ、セッション・プロトコル、ランタイムの権限・台帳・制限です。

## 2. 何を定め、何を定めないか

### 定めるもの

| 層 | 内容 | 出典 |
| --- | --- | --- |
| パッケージ層 | ZIP レイアウト、manifest、任意の整合性、任意の署名、権限宣言 | [Package-Format](Package-Format)、[Integrity-and-Signing](Integrity-and-Signing) |
| セッション層 | ランタイムと Input の間の JSON メッセージ、ack、イベント | [Protocol](Protocol)、[Input-Events](Input-Events) |
| ランタイム層 | 承認、実効権限、押下台帳、リソース制限、パッケージの分離 | [Runtime-Development](Runtime-Development)、[Runtime-Security](Runtime-Security) |
| 適合性 | ランタイム・パッケージ・アダプタが満たすべき条件 | [Runtime-Conformance](Runtime-Conformance) |

### 定めないもの

- RDP クライアント自体の実装。
- Android への入力注入（untrusted な経路のみ）。
- パッケージストア、決済、配信、DRM。
- 特定の UI フレームワークやレンダラの強制。
- VN/FX の完全なコード移植（操作互換を評価する）。
- **特定のトランスポート**。legacy TCP は参照アダプタであり、標準ではありません。

## 3. W2IN と W2IN Box の違い

| | W2IN | W2IN Box |
| --- | --- | --- |
| 何か | 規格（パッケージ形式、プロトコル、ランタイム要件） | Android 向けの**参照ランタイム実装** |
| 依存 | 実装非依存 | Android / WebView を使う |
| 提供物 | 仕様文書、JSON Schema、SDK、参照パッケージ | APK（`W2IN-Box.apk`） |
| バージョン | W2IN 規格 1.0（2026-12-15 制定）、package `specVersion` 0.1、`protocolVersion` 1 | アプリのバージョン **v1.0.0**（versionCode 13） |
| 関係 | 規格が原本 | 規格を実装する一例 |

W2IN Box の UI・管理画面・バックキー操作・バージョン管理画面は**製品固有の挙動**であり、規格の必須要件ではありません。逆に、Box が対応していないことも規格が要求しない限り「非適合」とは限りません。

## 4. クライアント・Runtime・ホストの関係

W2IN には「公式認定クライアント一覧」のようなものがありません。このリポジトリと公開資料で確認できる範囲は次のとおりです。

| 役割 | 例 | 状態 |
| --- | --- | --- |
| **Runtime**（パッケージを検証・実行） | W2IN Box | 参照実装。Android。**v1.0.0**（完全適合ではない） |
| | 独立 Runtime | 規格上は可能。この Wiki で確認済みの第三者 Runtime はない |
| **Input**（パッケージ） | `packages/sample`, `packages/minimal` | 参照・テンプレート |
| | VN / FX | 公式 Input は [W2In-Pads](https://github.com/KAKURITU-P/W2In-Pads) が開発・配布。W2IN の特権は持たない |
| **Host**（RDP 表示側） | WingRDP Display | 参照アダプタの接続先 |
| | SWingRDP | 公開 Runtime インターフェース経由の再利用が文書で示される。統合の実測は未検証 |
| **Transport** | legacy TCP adapter | `127.0.0.1:3390`。認証なし。W2IN の標準ではない |
| **SDK** | `sdk/w2in-sdk.js` | 任意。Runtime が `/__w2in/sdk.js` として配信する |

> **誤解しないこと**
> - W2IN は Android 専用ではありません。Android/WebView は参照実装の手段です。
> - W2IN は WingRDP や FreeRDP を必須にしません。
> - legacy TCP は互換用アダプタで、W2IN の標準トランスポートではありません。
> - 公式 SDK を使わなくても規格に適合できます。
> - 特定の配布元や W2IN Family への所属は規格要件ではありません。W2IN Family は KAKURITU-P が運営する情報ポータルです。

## 5. 設計の層

![構成図](https://raw.githubusercontent.com/wiki/KAKURITU-P/W2In/diagrams/what-is-w2in-ja-1.svg)

<details>
<summary>Mermaid ソース</summary>

```text
flowchart TB
    P["パッケージ層<br/>.w2in / manifest / 整合性 / 署名"]
    S["セッション層<br/>JSON メッセージ / ack / イベント"]
    R["ランタイム層<br/>承認 / 実効権限 / 台帳 / 制限"]
    T["トランスポート層<br/>W2IN 仕様の外"]
    H["ホスト / リモートデスクトップ"]
    P --> R
    S --> R
    R --> T --> H
```

</details>

- **パッケージ層**と**セッション層**は実装非依存です。
- **ランタイム層**は能力と制限を強制します。
- **トランスポート層**はホストごとに異なります。W2IN はここを標準化しません。

## 6. 中核原則

規格の中核原則は次のとおりです。

> Common APIs, individual permissions, non-destructive rejection, transparent trust decisions, and freedom of implementation.

日本語では、共通 API、個別の権限、非破壊的な拒否、透明な信頼判断、実装の自由、と要約できます。

- 権限は**既定で拒否**。
- 拒否は入力・セッション・RDP を終了させず、構造化エラーを返す。
- パッケージは**既定で untrusted**。
- 署名の有無は信頼の代替にならない。

## 7. 最初に知っておくべき制約

- W2IN 1.0 は 2026-12-15 に**正式制定**されました。WOSP は **Draft** です。
- 実 RDP セッションへの最終入力注入は**代表が 2026-12-15 に動作確認**しました（詳細は未記録）。それ以前の Beta 証跡はホストの入力ハンドラによる受信までで、履歴として残っています。
- 署名の**trust anchor は仕様上未定義**です。参照実装は TOFU による鍵指紋のピン留めのみを行います。
- legacy TCP には認証・ack・自動解放がありません。
- W2IN Box v1.0.0 は製品版ですが、**完全適合ではありません**（`spec/08`）。
- 適合性テストは最小限で、認定制度はありません。
- フリックと Android の戻るジェスチャーが競合する場合があるとの報告があります（修正時期未定、`docs/32`）。
- セキュリティ監査は行われていません。

## 次に読む

- [最初の Input](First-Input) — 実際に作る
- [仕様の概要](Specification-Overview) — 用語と全体像
- [Runtime 開発](Runtime-Development) — 実行側を作る
- [W2IN Box](W2IN-Box) — 参照実装を使う
