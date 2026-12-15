# 入力イベント

[English](Input-Events-EN) | **日本語**

> **位置付け**: 規格解説。規範は `spec/02-protocol.md` §4.4・§4.7・§4.8。参考: `docs/17-input-developer-guide.md` §17.7。参照コミット `e1abd50`。
> **凡例**: MUST / SHOULD / MAY は規格要件。「参照実装」は W2IN Box の挙動。

## 1. キーボード

| type | フィールド | 範囲 | 必要権限 |
| --- | --- | --- | --- |
| `key.down` | `code` | 0..127（Windows Set-1） | `input.keyboard` |
| `key.up` | `code` | 0..127 | `input.keyboard` |
| `key.tap` | `code` | 0..127。down と up を 1 メッセージで行う | `input.keyboard` |
| `text` | `text` | 印刷可能 BMP、最大 64 コードポイント | `input.text` |

- `extended`（boolean、既定 false）: 拡張スキャンコード。
- 同じキーの二重 down は無視、押していないキーの up は無視（冪等）。
- `key.tap` 中に同じキーが押されている場合は `INVALID_ARGUMENT`（`key_already_held`）。
- **修飾キーはパッケージが明示的に down/up する。** ランタイムは `c/s/a/w` フラグを合成しません。同時押しは `SHIFT down → A down → A up → SHIFT up` のように送ります。
- `text` はクライアントが最大 64 コードポイントの文字列を 1 メッセージで送れる。ランタイムは検証し、ホストへは 1 コードポイントずつ入力イベントとして渡す。サロゲート/非 BMP と制御文字は `INVALID_ARGUMENT`（`text_unsupported`）。
- キーリピートは生成しません。長押し repeat はパッケージ側の責務です。

```json
{ "v": 1, "type": "key.down", "code": 42 }
```

```json
{ "v": 1, "type": "key.down", "code": 30, "extended": false }
```

```json
{ "v": 1, "type": "text", "text": "W2IN text" }
```

### 拡張キー

`extended` を省略した場合、SDK は標準の E0 テーブル（Delete、矢印、PageUp/PageDown、Home/End、Win など）を使います。テーブル外のキーは明示してください。

```js
W2IN.key.down(0x53, true);   // Delete, E0
W2IN.key.up(0x53, true);
```

## 2. ポインタ

| type | フィールド | 範囲 | 必要権限 |
| --- | --- | --- | --- |
| `pointer.move` | `dx`, `dy` | 各 ±2048 | `input.pointer` |
| `pointer.button` | `button` (`left`/`right`), `down` | — | `input.pointer` |
| `pointer.click` | `button` | — | `input.pointer` |
| `wheel` | `dx`, `dy` | 各 ±1200 | `input.scroll` |

- `pointer.move` の単位は **W2IN ポインタ単位**（デバイス非依存、ホストのカーソル感度適用前）。
- Runtime Core は範囲検証だけを行い、値を変更せずホストへ渡します。Transport もカーソル感度を適用しません。ホスト（WingRDP Display）が自身の感度を適用します。
- `button` down/up は冪等。保持中に `pointer.click` は `INVALID_ARGUMENT`（`button_already_held`）。
- `wheel` の `dy` 正は下方向。

```json
{ "v": 1, "type": "pointer.move", "dx": 12, "dy": -8 }
```

```json
{ "v": 1, "type": "pointer.button", "button": "left", "down": true }
```

```json
{ "v": 1, "type": "wheel", "dx": 0, "dy": 120 }
```

### ポインタ単位の責任分界

| 層 | 責任 |
| --- | --- |
| Input パッケージ | 自分のジェスチャから相対デルタを生成する。自前のタッチパッド感度は可 |
| SDK | `pointer.move(dx, dy)` を整数に丸め、そのまま送る |
| Runtime Core | ±2048 の範囲検証のみ。値のスケーリングや再解釈をしない |
| Transport | ホストのプロトコルにエンコードする。カーソル感度を適用しない |
| ホスト | 自身の感度（WingRDP Display は現状 ×2）を適用する |

> **注意**: 以前「legacy アダプタが 2 倍する」と説明していたのは**文書の誤り**でした。`LegacyTcpTransport` は `dx`/`dy` を変更しません。transport 固有の補正を新しい Input に入れないでください。

## 3. 表示・制御

| type | フィールド | 意味 | 必要権限 |
| --- | --- | --- | --- |
| `display.touch` | `enabled` (bool) | Display 側タッチ入力を切り替える | `input.display-touch`（拡張） |
| `input.releaseAll` | — | 押下中の key/button をすべて解放 | 不要（常に安全） |
| `session.disconnect` | — | 解放 → `disconnect` → flush → 停止 | `session.disconnect`（拡張） |
| `ping` | `t` (number) | `pong` を返す | 不要 |

`session.disconnect` は解放イベントを送信キューへ積み、**書き込み完了を待ってから**切断します。切断後の再接続はユーザー操作（またはランタイムのポリシー）で行います。

`input.releaseAll` と `client.bye` は、常に安全側に働くため権限不要です。

## 4. 押下台帳と解放順序（規範）

ランタイムは 1 つの台帳で key（スキャンコード + extended）と button を保持します。

- down は冪等。上限（キー 16、ボタン 2）超過は `INVALID_ARGUMENT`（`input_limit`）。
- up は保持していない場合無視。
- 一括解放は「キーを後ろから、次にボタンを後ろから」。
- 送信失敗時は台帳をロールバックし、`NOT_CONNECTED`。
- トランスポートが切断済みなら台帳だけ破棄し、`input.released` に `sent:0` を記録する（再送しない）。

`spec/02-protocol.md` §4.7 の解放順序:

1. キー: **後から押した順**に up（結果として修飾キーが最後）。
2. ボタン: **後から押した順**に up。
3. キー解放 → ボタン解放の順。
4. `session.disconnect` では、解放 → `disconnect` フレーム → flush → ソケット停止。
5. トランスポート切断を検出した場合、台帳は再送せず破棄し、`input.released` に `sent:0` を記録する。

例: `A down, Shift down, left button down` の解放は `Shift up, A up, left up`。

`input.released` の `count` は解放対象数、`sent` は実際に送れた数です。ランタイムは「解放したつもり」を避けるため、この 2 つを区別します。

## 5. 解放を起こす契機

- `input.releaseAll`
- `client.bye`
- `session.disconnect`
- パッケージの blur / WebView 破棄
- アプリ停止
- 画面回転などページの破棄を伴う変化
- トランスポート切断
- 権限剥奪
- 管理 UI など信頼されたダイアログの表示

> ホスト側（legacy TCP）には自動解放がありません。クライアントの台帳が必須です。プロセス即時 kill や電源断では最終フレームを失い得ます。

## 6. 参照アダプタの legacy TCP 変換

`transport-legacy` は W2IN イベントを次のフレームへ変換します。W2IN の意味論（冪等性・台帳・範囲・権限）は Runtime 側で既に適用済みです。**これは W2IN の標準トランスポートではありません。**

| W2IN | legacy TCP |
| --- | --- |
| `Key(sc, down, ext)` | `{"t":"key","sc":sc,"down":down,"c":0,"s":0,"a":0,"w":0,"e":ext?1:0}` |
| `Text(cp)` | `{"t":"unicode","cp":cp}` |
| `PointerMove(dx,dy)` | `{"t":"mouse","dx":dx,"dy":dy}` |
| `PointerButtonEvent` | `{"t":"btn","btn":"left","down":true}` |
| `PointerClick` | `{"t":"tap","btn":"left"}` |
| `Wheel(dx,dy)` | `{"t":"scroll","dx":dx,"dy":dy}` |
| `DisplayTouch` | `{"t":"display_touch","enabled":true}` |
| `Disconnect` | `{"t":"disconnect"}` |
| （接続時） | `{"t":"hello","v":1,"app":"wingrdpad-w2in","displayTouch":true}` |

正確な形は WingRDP 側の `docs/INPUT_PROTOCOL.md` と `transport-legacy/.../LegacyTcpTransport.kt` を正とします。

legacy TCP の性質: 認証なし、ack なし、再送なし、1 クライアント、IPv4 ループバック限定、自動解放なし。

## 次に読む

- [セッション・プロトコル](Protocol)
- [権限と Host Services](Permissions-and-HostServices)
- [実装例](Input-Examples)
- [SDK リファレンス](SDK-Reference)
