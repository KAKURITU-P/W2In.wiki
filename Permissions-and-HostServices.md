# 権限と Host Services

[English](Permissions-and-HostServices-EN) | **日本語**

> **位置付け**: 規格解説。規範原本は `spec/01-overview.md` §3.5、`spec/04-identity-permissions.md`、`spec/02-protocol.md` §4.4.6。参照コミット `e1abd50`。
> **凡例**: MUST / SHOULD / MAY は規格要件。「参照実装」は W2IN Box の挙動。

## 1. 権限モデルの基本

```
実効権限 = 宣言 (manifest) ∩ ユーザー承認 ∩ ランタイム実装
入力送出 = 実効権限 ∧ 有効な実行セッション（hello 済み・前面・停止していない）
```

- 権限は**既定で拒否**。
- 3 つの条件がすべて揃ったものだけが有効です（MUST）。
- 権限を宣言しても、承認されなければ使えません。
- 承認されても、ランタイムが実装していなければ使えません。
- 入力の送出には、さらに**前面の実行セッション**が必要です。
- `capabilities`（`session.ready`）はランタイムが実装する機能の全体で、権限の付与ではありません。

### 身元と保存の規範（W2IN 1.0）

`spec/04-identity-permissions.md` §6.12 より:

- ランタイムは Package ID、Trust identity、Content identity を別概念として扱う（MUST）。
- Package ID だけを認証・分離境界にしてはならない（MUST NOT）。
- 異なる Trust identity は、Package ID が同じでも package-private storage と origin-scoped storage を共有してはならない（MUST NOT）。
- 同一 Trust identity の通常更新では Storage principal を維持する（MUST）。
- 別 Trust identity への移行は明示的なユーザー承認を必要とし、空の移行先にだけコピーし、移行元を保持する（MUST）。
- 具体的な機構（Web Origin、保存領域の分割、コンテナ等）は実装定義（MAY）。

詳細は[ライフサイクルと保存領域](Lifecycle-and-Storage)と[更新とバージョン](Updates-and-Versions)。

![構成図](https://raw.githubusercontent.com/wiki/KAKURITU-P/W2In/diagrams/permissions-and-hostservices-ja-1.svg)

<details>
<summary>Mermaid ソース</summary>

```text
flowchart LR
    M["manifest の宣言"] --> I{"積 (intersection)"}
    U["ユーザー承認"] --> I
    R["ランタイム実装"] --> I
    I --> E["実効権限"]
    E --> G{"前面・hello 済み・停止していない?"}
    G -->|はい| S["入力送出"]
    G -->|いいえ| N["NOT_ACTIVE"]
```

</details>

## 2. コア権限

| 権限 | 許可される操作 | 主なメッセージ |
| --- | --- | --- |
| `input.keyboard` | キー down/up/tap | `key.*` |
| `input.pointer` | ポインタ移動、左/右ボタン、クリック | `pointer.*` |
| `input.scroll` | ホイール / スクロール | `wheel` |
| `input.text` | 印刷可能な Unicode（BMP）テキスト | `text` |
| `storage.private` | パッケージ専用のキー/値保存 | `storage.*` |
| `display.info` | ホストの表示設定（言語・テーマ・感度など）の取得 | `display.config`, `session.ready.display` |
| `storage.document` | ユーザーが明示的に選んだ文書の読み込み・保存 | `document.*`, `document.result` |
| `feedback.haptic` | 短い触覚フィードバック | `haptic.pulse` |
| `clipboard.write` | ユーザー操作に伴うクリップボードへの書き込み | `clipboard.write` |
| `system.share` | OS 標準の共有 UI の表示 | `share.text` |

## 3. ホスト拡張権限

ホストアダプタ固有の操作は、コア権限と同じ規則で扱います。

| 権限 | 許可される操作 | 主なメッセージ |
| --- | --- | --- |
| `input.display-touch` | Display 側タッチ入力の切替 | `display.touch` |
| `session.disconnect` | 入力の解放とトランスポート切断 | `session.disconnect` |

`text.unicode` や `transport.legacy-tcp-v1` は**能力（capability）**であり、パッケージが要求する権限ではありません。`input.releaseAll` と `client.bye` は権限不要です（常に安全側に働くため）。

## 4. 宣言と承認

- manifest は `required` と `optional` を区別できます（MAY）。
- 各権限には開発者の `reason` を付けられます（MAY）。推奨（SHOULD）ですが、必須ではありません。
- 理由が無くてもインストールは可能です。ランタイムは代替メッセージを表示します。
- ユーザーは required / optional を個別に承認・剥奪できます。
- 実行中に optional を追加承認、または既存権限を剥奪できます（SHOULD）。
- 参照実装では required は承認画面でチェック済み・ロック、optional は既定で未チェックです。

### 承認フロー（参照実装）

1. ユーザーが `.w2in` を選択（または同梱パッケージを選択）。
2. `PackageReader` が構文・パス・サイズ・整合性・署名を検証。
3. ランタイムが生成した承認画面に次を表示:
   - パッケージ名 / id / version
   - 開発者身元の主張（検証されていないこと）
   - 開発者が書いた説明（無い場合は代替文）
   - 要求された能力
   - 各能力について開発者の理由とランタイムの説明
   - required / optional
   - 判明している場合のパッケージ入手元
   - `.w2in` 全体の SHA-256 指紋
   - 署名検証結果
   - 署名鍵の信頼状態（新規 / ピン留めと一致 / 変更）
   - リモート入力と自動化のリスク警告
4. ユーザーが required / optional を個別に承認。
5. 承認は「パッケージ指紋 + 署名鍵指紋 + 権限集合」に束縛。
6. セッション開始。`session.ready` に実効権限を反映。
7. 実行中いつでも「Permissions」から変更でき、剥奪は次メッセージから即時反映。

承認 UI は**ランタイムが生成**し、パッケージ内容で制御されてはなりません。

### 警告文（参照実装）

- 許可された Input は、直接の物理操作なしに操作を生成できる。
- 悪意ある Input は、リモートコンピュータで意図しない操作やデータ損失を起こし得る。
- 有効な署名は安全な動作を保証しない。
- 開発者の説明は実際の動作を保証しない。

## 5. 自動化について

手動入力・マクロ・タイマー・自動入力は、結果の入力イベントから区別できません。したがって `input.*` 権限は**自動操作の可能性を明示的に含みます**。ランタイムは**能力**を強制し、操作の目的が正当かどうかを推測してはなりません。別個の「automation」権限は導入しません。

## 6. API の可用性と認可

SDK の API は権限が無くても存在します。呼び出しごとにランタイムが次を検証し、すべて揃った場合だけアダプタへ転送します。

1. 実行セッションとメッセージ送信元
2. メソッド名と引数
3. manifest の宣言
4. ユーザー承認
5. ランタイム能力と接続状態

未認可の操作をホストへ転送してはなりません（MUST NOT）。代わりに構造化エラーを返します。

| 状況 | code |
| --- | --- |
| 宣言が無い | `PERMISSION_NOT_DECLARED` |
| 宣言はあるが未承認 | `PERMISSION_DENIED` |
| 承認後に剥奪 | `PERMISSION_REVOKED` |
| 実装が無い | `NOT_SUPPORTED` |
| トランスポート未接続 | `NOT_CONNECTED` |
| 背面・停止・未ハンドシェイク | `NOT_ACTIVE` |

`OK` はランタイムの受理を意味し、リモート側での実行成功を保証しません。

## 7. Host Services

ホストが実装する抽象操作です。**Android 固有のクラスや Intent を規格上のインターフェースにしません。** 非対応ホストは `NOT_SUPPORTED` を返します。

| API | 抽象操作 | 制限 |
| --- | --- | --- |
| `document.open` / `document.save` | ユーザーが選んだ文書の読込・保存 | ユーザー操作必須、256 KiB、UTF-8 テキスト |
| `haptic.pulse` | 短い触覚効果 | 前面セッションのみ、短時間 |
| `clipboard.write` | テキストの書込のみ | 8 KiB、読取権限なし、前面のみ |
| `share.text` | OS 標準共有 UI | 内容をユーザーが確認、任意 Intent 不可 |

- ファイルシステムへの直接アクセスは与えません。ホストが選択 UI を仲介し、選ばれた内容だけを渡します。
- 自動的なファイル選択・保存は禁止です。
- バックグラウンドでの触覚・クリップボード操作は禁止です。
- クリップボードの**読み取り**権限はありません。
- 共有は任意の Intent 生成ではなく、テキストと件名だけに限定されます。
- `requestId` は同時に 1 件だけ保留できます。
- `document.open/save` の ack は「ホストの選択 UI を開始した」ことだけを意味し、結果は `document.result` で返ります。

### ユーザー操作の要求（参照実装）

- Activity が記録した**実際のタッチ・キーイベント**だけが根拠になります。合成 DOM イベントは数えません。
- `clipboard.write`、`storage.document`、`system.share` は 1 回のネイティブ操作を**消費**します。同じ操作で 2 回は認可されません。
- `feedback.haptic` は前面セッションを要求しますが、one-shot 規則は適用されません（遅延する長押し完了効果のため）。
- レート制限: haptic 45 ms 合流・最大 6 回/秒、clipboard 250 ms 合流、document 750 ms クールダウン、share 1 秒クールダウン。

## 8. セキュリティ通知

未宣言・未承認・剥奪済み・未実装の操作をブロックした場合、ランタイムは Input とは独立にユーザーへ通知できます（SHOULD）。通知は次を区別します。

- 未宣言の能力
- 宣言済みだが未承認
- 剥奪済み
- 未実装
- 通常の接続・ライフサイクル状態

繰り返しは集約し、通知の洪水を防ぎます（MUST）。未認可の API 呼び出しが自動的に権限付与ダイアログを開いてはなりません（MUST NOT）。

## 9. 剥奪と解放

- 権限剥奪時、押下中の入力はランタイムが解放します。
- `blur`、WebView 破棄、アプリ停止、画面回転、トランスポート切断でも解放します。
- 解放に失敗した場合（未接続など）は `input.released.sent` に実際に送れた数を出します。「解放した」と嘘をつきません。
- トランスポート切断後の再接続では押下を再生しません（二重入力より取りこぼしを選ぶ）。

## 10. 禁止事項（規範）

- パッケージに RDP 資格情報・Cookie・トークンを渡す（MUST NOT）。
- 署名の有無だけで権限を自動付与する（MUST NOT）。
- `publisher` 文字列を認証済み発行者として表示する（MUST NOT）。
- 未認可の操作を入力アダプタへ転送する（MUST NOT）。
- 権限エラーでセッションや RDP を終了させる（MUST NOT）。
- legacy TCP の「untrusted」を理由に Android 側の保護を弱める（MUST NOT）。

## 次に読む

- [セッション・プロトコル](Protocol)
- [ライフサイクルと保存領域](Lifecycle-and-Storage)
- [Runtime セキュリティ](Runtime-Security)
- [SDK リファレンス](SDK-Reference)
