# ライフサイクルと保存領域

[English](Lifecycle-and-Storage-EN) | **日本語**

> **位置付け**: 規格解説 + 参照実装の挙動。規範は `spec/02-protocol.md` と `spec/04-identity-permissions.md` §6.10・§6.12。参考: `docs/21-package-updates.md`、`docs/19-specification-maturation.md` §19.5・§19.13。参照コミット `e1abd50`。
> **凡例**: MUST / SHOULD / MAY は規格要件。「参照実装」は W2IN Box の挙動。「提案」は未承認の将来構想。

## 1. セッションのライフサイクル

![構成図](https://raw.githubusercontent.com/wiki/KAKURITU-P/W2In/diagrams/lifecycle-and-storage-ja-1.svg)

<details>
<summary>Mermaid ソース</summary>

```text
stateDiagram-v2
    [*] --> Selected: パッケージ選択
    Selected --> Approved: 承認画面で権限を承認
    Approved --> Loading: WebView ロード
    Loading --> Handshaken: client.hello
    Handshaken --> Active: session.ready + 前面
    Active --> Background: 背面 / 管理 UI
    Background --> Active: 前面へ復帰
    Active --> Released: 終了・切断・剥奪
    Background --> Released: 終了・切断・剥奪
    Released --> [*]: 解放 → flush → stop
```

</details>

### 規格上の要点

- 入力の送出には、**ハンドシェイク済み・前面・停止していない**セッションが必要です（MUST）。
- `client.bye` は押下をすべて解放し、実行認可を取り消します。以後は再 hello が必要です。
- 権限エラーはセッションを終了させません。
- セッション終了時は、解放 → flush → stop の順です（`session.disconnect` の場合）。

### 参照実装の挙動

- パッケージは同時に 1 セッションのみ。複数パッケージの同時実行は未対応。
- 管理画面を開くと保持入力を解放し、パッケージ入力を遮断する。閉じると同じセッションを再開し、WebView を再ロードしない。
- `RuntimeBinding` の世代番号で bridge・listener・host dialog を束縛し、旧世代の遅延メッセージを拒否する。
- WebView は同一の保存/origin subject の通常更新では再利用し、subject が変わると再生成する。
- レンダラクラッシュ時は入力を解放し、Reload で WebView を再生成する。

### 提案（未実装）

`docs/19-specification-maturation.md` §19.5 は次のイベントを提案しています。**規範ではありません。**

```text
session.suspended   runtime -> client  (reason, targetGeneration)
session.resumed     runtime -> client  (targetGeneration)
session.terminating runtime -> client  (reason)
session.targetChanged runtime -> client (targetGeneration, display config)
```

提案の規則: suspend は新しい入力を拒否し保持入力を解放する。resume 後に保持入力を再生しない。旧 target generation の入力と非同期結果を破棄する。

## 2. Viewport

`session.ready.viewport` と `viewport.changed` は次を返します。

| フィールド | 意味 |
| --- | --- |
| `widthCss`, `heightCss` | CSS px の利用可能領域 |
| `devicePixelRatio` | 端末の密度スケール |
| `densityDpi` | 密度 |
| `orientation` | 向き |
| `displayId` | ディスプレイ識別子 |
| `insetsCss {top,right,bottom,left}` | 安全領域 |

- CSS px はレイアウト単位です。Android WebView では既定ズーム時におおむね dp に対応します。物理 px = CSS px × `devicePixelRatio`。
- 端末ごとに同じピクセルサイズを仮定しないでください。
- 回転・分割・IME 表示で `viewport.changed` が届きます。最初の値をキャッシュし続けないでください。
- W2IN Box の管理 UI は表示中、Input の viewport に含まれません（Input は下で一時停止）。

## 3. 保存領域 `storage.private`

### メッセージ

```json
{ "v": 1, "type": "storage.get", "requestId": 1, "key": "preset.main" }
```

```json
{ "v": 1, "type": "storage.set", "requestId": 2, "key": "preset.main", "value": "..." }
```

応答:

```json
{ "v": 1, "type": "storage.value", "requestId": 1, "key": "preset.main", "value": null }
```

```json
{ "v": 1, "type": "storage.ack", "requestId": 2, "ok": true, "key": "preset.main" }
```

### 規則

- 必要権限: `storage.private`。
- `requestId` はクライアントが採番し、応答と対応付ける（数値または文字列）。
- `key`: `^[A-Za-z0-9._-]{1,64}$`。
- `value`: UTF-8 で最大 **64 KiB**。合計 **256 KiB** を超えると `storage_full`。
- 保存はキー/バリューのみ。スキーマ・マイグレーションはパッケージの責務。
- 失敗時は `storage.ack`（`ok:false`）と `error` の両方が届き得る。
- `storage.private` に RDP 資格情報・トークン・秘密を保存しないでください（そもそもパッケージに渡されません）。

> **サイズの注意**: セッション・メッセージの上限は 16 KiB です。64 KiB の value を 1 メッセージで送ることはできません（`spec/02-protocol.md` §4.9）。実効上限はメッセージ上限とペイロード上限の最小値です。`requestId` の文字列は最大 256 文字です。パッケージは読み込んだデータを書き戻せない場合に備えなければなりません（MUST）。

## 4. 保存領域の名前空間

`spec/04-identity-permissions.md` §6.12 は W2IN 1.0 の規範要件です。参照実装では、保存領域と WebView origin は次の単位で分離されます。

- **署名付きパッケージ**: パッケージ ID + **署名公開鍵の SHA-256 指紋**
- **未署名パッケージ**: パッケージ ID + **永続インストール ID**

規範:

- 異なる trust identity は保存を共有してはならない（MUST NOT）。
- 同一 trust identity の通常更新は storage principal を維持する（MUST）。
- trust をまたぐ移行は明示承認・空の移行先・移行元の保持（MUST）。
- 具体的な機構は実装定義（MAY）。

これにより:

- 同一署名者・同一 ID の通常更新は名前空間を引き継ぐ。
- 異なる署名鍵、または署名↔未署名の切替は別の名前空間・別の origin になる。
- 同じ自己申告 ID を使う別のパッケージが、既存の preset を読むことはできない。
- 旧 ID だけの Beta 保存領域は、**ユーザーの明示的な承認後**にコピーされる。元データは保持される。

> **残存リスク**: 同じ ID の未署名パッケージ同士は、同じインストールを選べば同一名前空間です。旧 origin の localStorage は自動移行されません。

## 5. 保存データの削除

- Input の削除時に「設定を残す」か「設定を削除する」をユーザーが選べます。
- パッケージのアンインストールと保存データの削除は別の操作です。
- 再インストール（同じ ID + 署名者）では `storage.private` が復元され得ます。データ管理 UI は将来の課題です。
- `WebStorage.deleteOrigin()` / `deleteAllData()` は**削除要求**であり、WebView の localStorage / IndexedDB 等が実際にすべて削除されたことは未検証です。完全削除を保証しません。
- ログも「削除を要求した」と記録します。

## 6. WebView の localStorage と W2IN の保存

- `storage.private` は W2IN の保存 API で、署名者/インストール ID に紐づきます。
- WebView の `localStorage` / IndexedDB は origin 単位の実装依存ストレージです。W2IN はこれを保存 API として規定しません。
- 参照実装はパッケージごとに origin を分けますが、trust change をまたぐ移行・選択削除は保証しません。
- 永続的な preset には `storage.private` を使ってください。

## 7. 文書の保存（Host Service）

`document.open` / `document.save` は、ユーザーが選んだ文書だけを扱います。

- UTF-8 テキスト、最大 256 KiB。
- ユーザー操作が必要。
- ホストの選択 UI を仲介し、パッケージは URI を受け取らない。
- 結果は非同期の `document.result`。

ファイルシステム全体へのアクセスではありません。

## 8. ライフサイクル上の保持入力の解放

解放の契機と順序は[入力イベント](Input-Events#4-押下台帳と解放順序規範)を参照してください。`input.released` の `count` と `sent` は別の値です。

## 次に読む

- [セッション・プロトコル](Protocol)
- [権限と Host Services](Permissions-and-HostServices)
- [更新とバージョン](Updates-and-Versions)
- [Runtime 開発](Runtime-Development)
