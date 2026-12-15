# Runtime 開発

[English](Runtime-Development-EN) | **日本語**

> **位置付け**: 実装ガイド。規範は `spec/01-overview.md` §3.10、`spec/04-identity-permissions.md` §6.7、`spec/07-web-environment.md`。参考: `docs/08-architecture.md`。参照コミット `e1abd50`。
> **凡例**: MUST / SHOULD / MAY は規格要件。「参照実装」は W2IN Box の挙動。

## 1. Runtime の責務

Runtime は `.w2in` を**検証・実行・制御**するホストです。

1. パッケージを検証する（ZIP、パス、サイズ、manifest、整合性、署名）。
2. 承認 UI を所有する。
3. 実効権限を計算する（宣言 ∩ 承認 ∩ 実装）。
4. HTML 実行環境を分離して提供する。
5. 入力メッセージを検証し、押下台帳を管理する。
6. 認可された入力だけをトランスポートへ渡す。
7. セッションのライフサイクルと前面状態を管理する。
8. 保存領域と非同期ホスト API を仲介する。
9. エラーを構造化して返し、セッションを壊さない。
10. 実装する能力を正直に `session.ready` で列挙する。

Runtime は **RDP クライアントではありません**。画面内容や RDP 資格情報を扱う必要はなく、扱ってはなりません。

## 2. Host と Input の境界

![構成図](https://raw.githubusercontent.com/wiki/KAKURITU-P/W2In/diagrams/runtime-development-ja-1.svg)

<details>
<summary>Mermaid ソース</summary>

```text
flowchart LR
    subgraph Runtime["W2IN Runtime"]
        PR["PackageReader / PackageStore"]
        S["W2inSession"]
        L["InputLedger"]
        HS["HostServices"]
        WB["HTML execution sandbox"]
    end
    P[".w2in Input"] --> PR --> S
    WB <-->|"session protocol"| S
    S --> L --> T["InputTransport"]
    T --> H["Host / remote desktop"]
    S <--> HS
```

</details>

- **Input** は HTML/CSS/JS と manifest。
- **Runtime** は検証・承認・権限・台帳・制限・分離を担当。
- **Host** は RDP 表示側。Runtime はホストの資格情報を Input に渡さない。
- **Transport** はホストへの経路。W2IN の仕様ではない。

境界の原則:

- Input には許可された入力と保存だけを公開する（MUST）。
- RDP 資格情報・セッション秘密を渡さない（MUST NOT）。
- Android 固有のクラスや Intent を規格上のインターフェースにしない。
- パッケージ固有の分岐を Runtime に入れない（MUST NOT）。

## 3. 権限モデル

```
実効権限 = 宣言 ∩ 承認 ∩ 実装
入力送出 = 実効権限 ∧ 有効な実行セッション（hello 済み・前面・停止していない）
```

呼び出しごとに次を検証します。

1. 実行セッションとメッセージ送信元
2. メソッド名と引数
3. manifest の宣言
4. ユーザー承認
5. ランタイム能力と接続状態

すべて揃った場合だけ入力アダプタへ転送します。未認可の操作は**決して転送しない**（MUST NOT）。代わりに構造化エラーを返します。

エラーの区別:

| 状況 | code |
| --- | --- |
| 宣言なし | `PERMISSION_NOT_DECLARED` |
| 未承認 | `PERMISSION_DENIED` |
| 剥奪済み | `PERMISSION_REVOKED` |
| 未実装 | `NOT_SUPPORTED` |
| 未接続 | `NOT_CONNECTED` |
| 非アクティブ | `NOT_ACTIVE` |
| 引数不正 | `INVALID_ARGUMENT` + `detail` |

権限エラーは入力・セッション・RDP を終了させません（MUST）。

詳細は[権限と Host Services](Permissions-and-HostServices)。

## 4. 入力配送

### パイプライン

```
HTML page
  → bridge (post)
  → Runtime
  → session / source / args / declaration / approval / capability / connection
  → InputLedger
  → InputTransport.send
  → host protocol
```

- ブリッジは最小限にする。参照実装は `post(json)` と `log(text)` だけ。
- 戻り値は同期 ack の JSON。
- 非同期イベントは別の受信口からページへ渡す。
- メッセージは 1 つずつ、UTF-8、16 KiB 以内。
- レート制限（400 msg/s、バースト 200）を強制する。

### InputTransport

参照実装のインターフェースは 4 メソッドの狭い接口です。

```kotlin
interface InputTransport {
    val kind: String
    val state: TransportState
    fun start(listener: Listener)
    fun stop()
    fun retryNow() {}
    fun send(event: InputEvent): Boolean
    fun flush(timeoutMs: Long): Boolean = true
}
```

これ以上抽象化しません。W2IN の標準トランスポートは未定で、Beta では legacy TCP だけが実装されています。将来の transport は `kind` を変えて追加できます。

## 5. 押下台帳

`InputLedger` は key（スキャンコード + extended）と button を保持します。

- down は冪等。上限（キー 16、ボタン 2）超過は `INVALID_ARGUMENT`（`input_limit`）。
- up は保持していない場合無視。
- 一括解放は「キーを後ろから、次にボタンを後ろから」。
- 送信失敗時は台帳をロールバックし、`NOT_CONNECTED`。
- トランスポートが切断済みなら台帳だけ破棄し、`input.released` に `sent:0` を記録する（再送しない）。

`Session.releaseAll` は解放イベントを送り、`input.released` に `count` と `sent` を入れます。

## 6. セッション管理

- `client.hello` は最初の 1 回だけ。二重は `handshake_duplicate`。
- 成功で `session.ready` を返す。
- 入力は前面・停止していないセッションでのみ受け付ける。
- `client.bye` は保持入力を解放し、実行認可を取り消す。
- 権限剥奪・管理 UI 表示・blur・WebView 破棄・アプリ停止・切断で保持入力を解放する。
- セッション終了時は解放 → flush → stop の順。
- 再接続後に保持入力を再生しない。
- 各メッセージに同期 ack を 1 つ返す（MUST）。ack は受理/拒否だけを意味し、ホスト到達や非同期処理の完了を意味しない。
- ack と非同期イベントの順序は保証しない。パッケージは `requestId` で対応付ける（`spec/02` §4.13）。
- 非同期イベントの配送時にセッション世代とページの active 状態を確認する（MUST）。旧世代のイベントを新しいページへ送らない（MUST NOT）。

### 世代バインディング（参照実装）

ページ切替時に古い JavaScript の遅延呼び出しが新しいセッションへ届くのを防ぐため、`RuntimeBinding(generation)` で bridge・listener・host dialog を束縛します。

- 古い世代の bridge 呼び出しは拒否。
- 古い listener のイベントは破棄。
- 文書要求は生成元セッション・世代・権限に束縛し、結果の前後で再認可。
- 新しいロードで保留中の要求を破棄。

独立 Runtime でも、同様の「古いページのメッセージを新セッションに混ぜない」仕組みが必要です。

## 7. HTML 実行環境

規格は WebView を要求しません。しかし実行環境は次を満たす必要があります。

- パッケージごとに分離された origin（または同等の分離）。
- 外部ネットワークへのアクセスを遮断する。
- ネイティブ API・ファイル選択・カメラ・マイク・位置情報など、許可していない機能を公開しない。
- パッケージ間で保存状態を共有しない。
- ネイティブの JS ダイアログを信頼 UI に使わせない。HTML `<dialog>` はサポートする（MUST）。
- ランタイム所有の UI をパッケージが覆ったり干渉したりできない（MUST NOT）。
- viewport の変化を通知する。
- `spec/07-web-environment.md` の最小契約: HTML/DOM、CSS（Flexbox/Grid）、ECMAScript 2017、タイマー、Pointer Events とキーボード、focus / IME / `<dialog>`、UTF-8、パッケージ origin からの相対リソース、W2IN メッセージチャネル。
- 外部ネットワーク、パッケージ間保存、ネイティブ API、任意ファイルアクセス、クリップボード読取、カメラ・マイク・位置情報、RDP 資格情報を公開しない（MUST NOT）。

参照実装（WebView）の詳細は[Runtime セキュリティ](Runtime-Security)と[W2IN Box](W2IN-Box)。

## 8. HostServices

OS 固有の UI や文書選択を抽象化します。

| 操作 | 抽象 API | 非対応時 |
| --- | --- | --- |
| 文書の読込・保存 | `document.open/save` | `NOT_SUPPORTED` |
| 触覚 | `haptic.pulse` | `NOT_SUPPORTED` |
| クリップボード書込 | `clipboard.write` | `NOT_SUPPORTED` |
| 共有 UI | `share.text` | `NOT_SUPPORTED` |

- 前面セッションのみ。
- ユーザーのネイティブ操作を要求する。
- ファイルシステムを直接公開しない。
- 自動操作を許可しない。
- レート制限を設ける。

## 9. 最小限の適合 Runtime

規格の MUST を満たす最小構成:

- [ ] `.w2in` の ZIP 検証（パス、重複、サイズ、エントリ数）
- [ ] manifest の検証（必須フィールド、未知の権限の拒否）
- [ ] entry の存在
- [ ] 任意の integrity / signature の検証（ある場合は必須）
- [ ] 承認 UI（ランタイム所有）
- [ ] 実効権限の計算
- [ ] `client.hello` と `session.ready`
- [ ] 前面・アクティブのゲート
- [ ] 押下台帳と解放保証
- [ ] 範囲・引数の検証
- [ ] レート制限・サイズ制限（16 KiB メッセージ、各ペイロード上限と最小値）
- [ ] 同期 ack / 非同期イベントの契約
- [ ] 構造化 ack / error
- [ ] パッケージごとの実行分離
- [ ] Storage principal（Package ID + Trust identity）による保存分離
- [ ] 最小 Web 実行環境の契約
- [ ] 未知メッセージ・未知権限の拒否

実装しない機能は「実装済み」と主張せず、`NOT_SUPPORTED` を返します。

## 10. Runtime Core の再利用

`runtime-core` は Android API に依存しません（`org.json` のみ）。JVM で単体テストでき、別ホストにも載ります。再利用できるもの:

- manifest / package / session / ledger / 署名
- SDK と型定義
- Schema と仕様

ホスト側で差し替えるもの:

- パッケージ展開先（ファイル API）
- HTML レンダラ
- トランスポート（ホストの入力 API に合わせた adapter）

APK 仮想化や Android 互換レイヤは不要です。「Android クラスを参照しない」ことが条件で、テストで担保します。

## 11. 設計上の非目標

- 汎用プラグイン機構（権限は列挙型で固定）。
- パッケージ間通信。
- ランタイム内での UI フレームワーク提供。
- VN/FX 固有の分岐。互換はパッケージ側で吸収する。

## 次に読む

- [Runtime セキュリティ](Runtime-Security)
- [適合性と互換性](Runtime-Conformance)
- [セッション・プロトコル](Protocol)
- [ライフサイクルと保存領域](Lifecycle-and-Storage)
