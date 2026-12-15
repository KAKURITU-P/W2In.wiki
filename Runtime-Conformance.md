# 適合性と互換性

[English](Runtime-Conformance-EN) | **日本語**

> **位置付け**: 規格解説。規範原本は `docs/03-spec.md` §3.10–3.11、`docs/19-specification-maturation.md` §19.9・§19.16–19.18。参照コミット `e985a50`。
> **凡例**: MUST / SHOULD / MAY は規格要件。「提案」は未承認の将来構想。「未検証」は確認されていない事項。

## 1. 適合性とは

W2IN の「適合性（conformance）」は、規格の要件を満たすことを意味します。**認証プログラムではありません。** 適合性テストスイートはまだ存在せず、提案段階です（§19.16）。

役割ごとの要件:

### Runtime

- manifest を厳格に検証し、未知の権限を拒否する。
- セッション層のメッセージを検証し、ack を返す。
- 実効権限を計算し、未認可操作を転送しない。
- 押下台帳を持ち、解放を保証する。
- 実装する capability を `session.ready` で正しく列挙する。
- 実装しない機能を「実装済み」と詐称しない。

### Package

- 有効な manifest と entry を持つ。
- 要求する権限を最小にする（SHOULD）。
- `client.hello` を最初に送る。
- 受信した `error` を無視せず、必要に応じて UI に出す（SHOULD）。

### Adapter

- 対象ホストのプロトコルに忠実で、W2IN の意味論を壊さない。
- 能力差（認証なし・ack なし等）を文書化する。
- 切断時に二重入力を避ける（再送より取りこぼしを選ぶ）。

## 2. バージョンの互換性

| 名前 | 現在 | 交渉 |
| --- | --- | --- |
| `specVersion`（パッケージ仕様） | `0.1`（`0.1.x` 可） | manifest の `specVersion` |
| `protocolVersion`（セッション層） | `1` | manifest の `protocol.min/max` と `client.hello.protocolVersion` |
| 拡張 | 未定義 | 提案中 |
| SDK | `0.1` | SDK はランタイムが配信 |
| W2IN Box | `0.1.0-beta.9` | アプリのバージョン |
| Input | 個別 | `manifest.version`（SemVer） |

- 破壊的変更は `protocolVersion` を上げ、`protocol.min/max` で交渉する。
- 0.1 の間は互換保証をしない。
- `specVersion`、プロトコル版、Input の版、SDK 版、Box 版は独立して管理する。
- 任意フィールドは自動的に後方互換とは限らない。読み手の未知フィールド挙動を確認する。

## 3. Capability と Graceful degradation

`session.ready.capabilities` はランタイムが実装する機能の全体です。権限の付与ではありません。

- Input は capability を確認し、無い機能を無効化・代替表示する。
- 例: `display.info` が無ければ既定テーマで動く。
- 例: `input.display-touch` が無ければトグルを隠す。
- 例: `transport.legacy-tcp-v1` の有無を RDP 接続の有無と混同しない。
- ランタイムは、実装していない capability を列挙しない。
- 権限は capability とは別に、manifest 宣言とユーザー承認で決まる。

## 4. 独立 Runtime を実装するには

1. 仕様の優先順位を守る（規範本文 > Schema > テストベクタ > SDK > 参照実装 > 実装メモ）。
2. Android の型をコアに持ち込まない。`runtime-core` は `org.json` 以外の Android 依存を持たない。
3. トランスポートを仕様から分離する。ホストごとに adapter を書く。
4. 承認 UI を自分で所有し、パッケージ HTML で制御させない。
5. 権限の積を強制し、未認可を転送しない。
6. 台帳と解放保証を実装する。
7. パッケージ/trust identity ごとに origin と保存領域を分ける。
8. 古いページのメッセージを新セッションに混ぜない（世代）。
9. ホスト API には実際のユーザー操作を要求する。
10. 実装していない機能は `NOT_SUPPORTED` を返し、能力を偽らない。
11. 検証結果を「ソース確認 / 実測 / 未検証」で記録する。

## 5. 拡張の名前空間（提案）

`docs/19-specification-maturation.md` §19.9 の提案です。**規範ではありません。**

- `w2in.*` — 規範/コア拡張
- `std.*` — 標準の任意拡張
- ベンダー逆 DNS プレフィックス（例: `com.example.feature`）
- `experimental.*` — 不安定な実験

拡張宣言は id、version、capabilities、permissions、資源制限、required/optional を持つべきです。未知の拡張メッセージは拒否します。任意拡張が無ければ degrade し、必須拡張が無ければその Input 機能だけを拒否し、無関係なコア利用は壊しません。中央レジストリは不要という提案です。

## 6. 適合性チェックリスト

テストスイートが無いため、以下は手動の確認項目です（§19.16 の提案を要約）。

- [ ] ZIP/manifest: 正常、トラバーサル、重複、過大、entry 欠落
- [ ] integrity/signature: 正常、不一致、不完全署名
- [ ] protocol: hello、権限拒否、剥奪、不正 JSON、レート制限、拡張キー、ポインタ値
- [ ] ledger: down/up 順序、停止時解放、二重 down
- [ ] lifecycle: suspend/resume（提案）、target 変更、古い世代
- [ ] storage: 名前空間分離、移行承認、削除
- [ ] host APIs: one-shot gesture、document の古い結果、clipboard/share
- [ ] Web environment: ネットワーク拒否、origin 分離、予約パス

各項目は、入力・期待結果/エラー・状態遷移・副作用・必須/任意 capability を持ちます。合格は安全性の認証ではありません。

## 7. 適合性の表明例

実際に実装した機能についてだけ表明します。

- 「W2IN 0.1、プロトコル v1、キーボードとポインタを実装」
- 「W2IN パッケージをサポートするが `input.display-touch` は非対応」
- 「`session.disconnect` は非対応のため `NOT_SUPPORTED` を返す」

してはいけない表明:

- 「W2IN 認定」 — 認定制度は存在しない。
- 「公式 Runtime」 — 公式 SDK や参照実装との混同。
- 「RDP 接続を保証」 — トランスポートは仕様外。
- 「署名済みだから安全」。

## 8. 既知の相違・制限

- メッセージサイズの不整合（[Protocol](Protocol#8-サイズ制限の既知の不整合)）。
- WebView のベンダー差を吸収しきれていない。
- `session.ready.limits` は実装で追加フィールドがあり得る。
- `capabilities` イベントは SDK の `.d.ts` に未宣言。
- 拡張機構・ライフサイクルイベント・チャンク転送は提案。
- アクセシビリティ監査・性能評価は未実施。

## 9. 矛盾を見つけたら

仕様、Schema、SDK、参照実装の間で矛盾を見つけた場合:

1. 勝手に補完・修正しない。
2. どの版・コミットで、どのファイルのどの記述が矛盾するかを記録する。
3. 優先順位（規範本文 > Schema > テストベクタ > SDK > 実装）に従って調査する。
4. リポジトリの issue などで報告し、互換性への影響を書く。

この Wiki では、矛盾を発見した箇所に「資料間で状態が異なる」と明記しています。

## 次に読む

- [Runtime 開発](Runtime-Development)
- [Runtime セキュリティ](Runtime-Security)
- [更新とバージョン](Updates-and-Versions)
- [FAQ](FAQ)
