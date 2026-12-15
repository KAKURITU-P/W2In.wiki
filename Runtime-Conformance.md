# 適合性と互換性

[English](Runtime-Conformance-EN) | **日本語**

> **位置付け**: 規格解説。規範原本は `spec/05-conformance.md`、`spec/06-compatibility.md`、`spec/CONVENTIONS.md`、`spec/08-reference-implementation-status.md`。参照コミット `e1abd50`。W2IN 1.0 は 2026-12-15 に**正式制定されました**。
> **凡例**: MUST / SHOULD / MAY は規格要件。「参照実装」は W2IN Box の挙動。「提案」は未承認の将来構想。「未検証」は確認されていない事項。

## 1. 適合性とは

W2IN の「適合性（conformance）」は、規格の要件を満たすことを意味します。**認証制度ではありません。** 認定機関は存在せず、「W2IN certified」と表示してはなりません。テストの合格は安全性の証明ではありません。

`spec/05-conformance.md` は、規格の採用と実装の認証を区別します。

- 規格が採用されても、どのランタイムも認証されない。
- 実装がテストに合格しても、規格が制定されたことにはならない。
- 「W2IN 1.0 が採用された」は「W2IN Box が完全適合」を意味しない。

## 2. 適合性プロファイル

| プロファイル | 対象 | 最低限の主張 |
| --- | --- | --- |
| **Package** | `.w2in` パッケージ | パッケージ形式と使用するプロトコル・メッセージ |
| **Runtime** | パッケージを実行するホスト | パッケージ検証、権限強制、セッション、制限 |
| **Adapter** | W2IN 入力からホストトランスポートへの橋渡し | 保持する W2IN 意味論と、ホスト側で満たせない制限 |
| **SDK（任意）** | 公式 SDK または別のクライアントライブラリ | 実装する API 表面 |

プロファイルの主張は、部分集合を明示できます。

> 「W2IN 1.0 runtime、protocol 1、キーボードとポインタ、legacy TCP adapter、`input.display-touch` 非対応」

主張してよいのは実際に実装した範囲だけです。プロファイルの MUST を満たせない場合、その主張は **「partial, not fully conformant」** であり、満たせない要件を列挙しなければなりません。

## 3. 主張の要件

主張には次を含めます。

- W2IN 規格のバージョン
- プロトコル版
- 実装するプロファイルと capability
- 未対応と分かっている capability
- 必要ならホスト/プラットフォーム（例: Android reference implementation）

次の主張は禁止です。

- 署名済み = 安全という含意
- ランタイムが「公式」または必須という含意
- 実装していない capability の主張
- 製品バージョンを規格バージョンの代わりに使うこと

## 4. 何が検査されるか

### Package

- `manifest.json` が ZIP のルートにあり、解析できる。
- entry が存在し、パッケージ内の HTML である。
- パス、サイズ、エントリ数、予約パスが有効。
- integrity がある場合、全 content ファイルを列挙し一致する。
- signature がある場合、検証でき、integrity がある。
- 宣言した権限が既知で最小（SHOULD）。
- 使用するメッセージが有効なプロトコル・メッセージである。
- 拒否された optional 権限と `message_too_large` を扱える。

### Runtime

- 未知の権限、危険なパス、過大パッケージ、不正署名を拒否する。
- 実効権限を宣言 ∩ 承認 ∩ 実装で計算する。
- 入力にアクティブで前面のセッションを要求する。
- 保持入力の台帳を持ち、blur・切断・停止・剥奪・明示切断で解放する。
- メッセージとペイロードの上限を強制する。
- 構造化エラーを返し、権限・サイズのエラーでセッションを終了しない。
- パッケージを trust identity（または同等の保存主体）で分離する。
- 生の RDP、ネットワーク、ファイルシステム、Android 入力 API を公開しない。
- 実装した capability を `session.ready` で正直に列挙する。

### Adapter

- W2IN イベントをホストプロトコルへ忠実に変換する。
- ホストの制限（認証なし、ack なし、1 クライアント、ボタン種別）を文書化する。
- 切断後は二重入力より取りこぼしを選ぶ。
- 文書化されていないスケーリングを適用しない。

## 5. 適合性テストスイート

リポジトリには最小のスイートがあります。

```text
conformance/
  README.md
  manifest/           manifest.schema.json の JSON ベクタ
  protocol/           protocol.schema.json の JSON ベクタ
  web-environment/    手動の Web 実行環境プローブ
tools/
  run_conformance.py  Schema レベルのランナー
runtime-core/src/test/.../ConformanceVectorsTest.kt
                       Runtime レベルのベクタ（manifest + client messages）
```

実行:

```powershell
python tools\run_conformance.py
.\gradlew.bat :runtime-core:test --console=plain
```

- W2IN 1.0 用の最小スイートです。デバイスなしで検査できる中核 MUST を対象にします。
- Schema は必要十分ではありません。UTF-8 バイト長、フィールド間の合計、integrity の網羅、権限、セッション状態は表現できません。Runtime のテストがそれを補います。
- 合格は安全性の認証ではありません。

## 6. Schema が表現できない条件

`docs/26-phase3-verification.md` と `docs/28` に記録されています。

- UTF-8 バイト上限と JSON Schema のコードポイント `maxLength`。
- 権限の合計 16 個、required/optional 間の重複。
- entry と全ファイルの integrity 網羅。
- `protocol.min <= max` と現行プロトコルの包含。
- 実効権限の状態。
- 16 KiB のメッセージ全体上限。

Schema と Runtime の差は意図的に記録されています。

- `pointer.button.down` と `display.touch.enabled` は Schema で必須だが、v1 Runtime は既定値を許容する。
- Runtime は大容量の bulk event を 16 KiB 超で送れる（制御メッセージ上限とは別）。

## 7. 互換性ポリシー（1.x）

`spec/06-compatibility.md` より。

1.x ランタイムは:

- `specVersion` 0.1 / 0.1.x で protocol 1 を含むパッケージを形式・互換性の水準で**受理 MUST**。
- 1.0 で定義した v1 メッセージの意味を維持 MUST。
- 1.x で権限識別子を削除してはならない（先に廃止予定）。
- 未知のメッセージは拒否するが、capability-gated のメッセージは追加 MAY。
- セキュリティ境界（生 RDP・ネットワーク・ファイル・Android 入力 API を渡さない）を維持 MUST。
- 対応を主張するパッケージ形式を維持 MUST。

1.x 仕様は:

- 既存 MUST の反対を major なしで変更してはならない。
- 必須より任意の capability を追加 SHOULD。
- 廃止と移行を文書化 MUST。

「0.1 パッケージを受理する」は、署名検証・権限承認・ユーザー同意・サイズ/パス/範囲/integrity・ホスト API の可用性を省略しません。「0.1 だから実行する」でも、信頼の根拠でもありません。

## 8. バージョンの軸と廃止

| 軸 | 1.0 時点 | 意味 |
| --- | --- | --- |
| W2IN 規格 | 1.0（2026-12-15 制定） | 規範文書の改訂 |
| package `specVersion` | 0.1 | `.w2in` の形式 |
| session `protocolVersion` | 1 | ワイヤ互換 |
| 拡張 | なし | capability |
| SDK | 0.x | 任意 |
| Runtime | 製品ごと | W2IN Box は 1.0.0 |
| Input | 個別 | パッケージの SemVer |
| WOSP | Draft | 運用ポリシー |

- 製品バージョンは規格バージョンを含意しません。規格バージョンは製品のリリースを要求しません。
- 廃止機能は 1.x で利用可能なまま残し、削除は次の major で行います。
- 廃止予告には代替と最短削除時期を書きます。
- Runtime は警告 SHOULD、挙動を黙って変えてはなりません。

## 9. 独立 Runtime を実装するには

1. 規範ソースの優先順位を守る（`spec/CONVENTIONS.md` §11）。
2. Android の型をコアに持ち込まない。`runtime-core` は `org.json` 以外の Android 依存を持たない。
3. トランスポートを仕様から分離し、ホストごとに adapter を書く。
4. 承認 UI を自分で所有し、パッケージ HTML で制御させない。
5. 権限の積を強制し、未認可を転送しない。
6. 台帳と解放保証を実装する。
7. 保存主体（Package ID + trust identity）ごとに保存と origin を分離する。
8. 古いページのメッセージを新セッションに混ぜない（世代）。
9. ホスト API には実際のユーザー操作を要求する。
10. 未実装機能は `NOT_SUPPORTED` を返し、能力を偽らない。
11. 検証結果を「ソース確認 / 実測 / 未検証」で記録する。

`spec/07-web-environment.md` の最小契約（HTML/DOM、CSS、ES2017、Pointer Events、IME、`<dialog>`、UTF-8、相対リソース、メッセージチャネル）も満たす必要があります。

## 10. Capability と拡張

- capability は v1 では不透明な文字列で、完全一致で検出します（MUST）。未知は無視します（MUST）。
- capability は権限付与ではありません。
- 拡張の名前空間は提案段階です（`docs/19` §19.9）: `w2in.*`、`std.*`、ベンダー逆 DNS、`experimental.*`。
- 拡張は id、version、capabilities、permissions、資源制限、required/optional を持つべきです。
- 未知の拡張メッセージは拒否します。
- 任意拡張が無ければ degrade し、必須拡張が無ければその機能だけを拒否します。

## 11. 手動チェックリスト

- [ ] ZIP/manifest: 正常、トラバーサル、重複、過大、entry 欠落
- [ ] integrity/signature: 正常、不一致、不完全署名
- [ ] protocol: hello、権限拒否、剥奪、不正 JSON、レート制限、拡張キー、ポインタ値
- [ ] ledger: down/up 順序、停止時解放、二重 down
- [ ] storage: 名前空間分離、移行承認、削除
- [ ] host APIs: one-shot 操作、document の古い結果、clipboard/share
- [ ] Web environment: ネットワーク拒否、origin 分離、予約パス
- [ ] 16 KiB のメッセージ上限と、ペイロード上限との最小値
- [ ] 0.1 パッケージの受理と、拒否すべき条件

各項目は、入力・期待結果/エラー・状態遷移・副作用・必須/任意 capability を持ちます。

## 12. 既知の相違・制限

- WebView のベンダー差を吸収しきれていない。
- `session.ready.limits` は実装で追加フィールドがあり得る。
- Schema と Runtime の差（§6）。
- 拡張機構・ライフサイクルイベント・チャンク転送は提案。
- アクセシビリティ監査・性能評価は未実施。
- 規範文書の言語が日本語と英語に分かれている（公式な翻訳の位置付けは未定義）。
- `spec/README.md` と `spec/01`–`04` には RC1 / Beta の表記が残る。
- 適合性テストは最小で、網羅的ではない。
- W2IN Box は完全適合ではない（`spec/08`）。
- 第三者 Input の実行報告はあるが、体系的検証ではない（`docs/33`）。

## 13. 矛盾を見つけたら

1. 勝手に補完・修正しない。
2. どの版・コミットで、どのファイルのどの記述が矛盾するかを記録する。
3. 優先順位（規範本文 > Schema > テストベクタ > SDK > 実装）に従って調査する。
4. issue などで報告し、互換性への影響を書く。

## 次に読む

- [Runtime 開発](Runtime-Development)
- [Runtime セキュリティ](Runtime-Security)
- [更新とバージョン](Updates-and-Versions)
- [FAQ](FAQ)
