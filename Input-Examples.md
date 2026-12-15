# 実装例

[English](Input-Examples-EN) | **日本語**

> **位置付け**: 開発者向けの例。package 0.1 / protocol v1、公式 SDK 0.1 の API のみを使用。参照コミット `e1abd50`。
> **注意**: 例は読みやすさのための抜粋です。エラー処理・権限の有無・ホスト接続を実際の Input で確認してください。

## 1. キーボードパッド（修飾キー対応）

修飾キーはパッケージが明示的に押し下げ・解放します。

```js
const held = new Set();

function keyDown(code) {
  if (held.has(code)) return;
  const ack = W2IN.key.down(code);
  if (ack.ok) held.add(code);
}

function keyUp(code) {
  if (!held.has(code)) return;
  held.delete(code);
  W2IN.key.up(code);
}

function releaseAllHeld() {
  for (const code of [...held].reverse()) keyUp(code);
}

document.querySelector('#shift').addEventListener('pointerdown', () => keyDown('SHIFT'));
document.querySelector('#shift').addEventListener('pointerup', () => keyUp('SHIFT'));
document.querySelector('#a').addEventListener('click', () => W2IN.key.tap('A'));
window.addEventListener('blur', releaseAllHeld);
```

より簡単な同時押しは `W2IN.key.chord(['SHIFT'], 'A')` です。

## 2. Trackpad

```js
const pad = document.querySelector('#pad');
const pointers = new Map();
let travel = 0;
let multi = false;

pad.addEventListener('pointerdown', (event) => {
  pad.setPointerCapture(event.pointerId);
  pointers.set(event.pointerId, { x: event.clientX, y: event.clientY });
  if (pointers.size === 1) {
    travel = 0;
    multi = false;
  } else {
    multi = true;
  }
});

pad.addEventListener('pointermove', (event) => {
  const previous = pointers.get(event.pointerId);
  if (!previous) return;

  const dx = event.clientX - previous.x;
  const dy = event.clientY - previous.y;
  previous.x = event.clientX;
  previous.y = event.clientY;

  if (pointers.size === 1) {
    travel += Math.abs(dx) + Math.abs(dy);
    W2IN.pointer.move(dx, dy);
  } else if (pointers.size === 2) {
    W2IN.pointer.scroll(0, dy);
  }
});

function end(event) {
  if (!pointers.has(event.pointerId)) return;
  pointers.delete(event.pointerId);
  if (pointers.size === 0 && !multi && travel < 8) W2IN.pointer.click('left');
}

pad.addEventListener('pointerup', end);
pad.addEventListener('pointercancel', end);
```

CSS:

```css
#pad {
  touch-action: none;
  user-select: none;
}
```

- `touch-action: none` が無いと、ブラウザがスクロールとして消費し、`pointermove` が途切れることがあります。
- 感度は Input 側で調整してかまいませんが、transport 固有の補正を入れないでください。
- 2 本指の `dy` をそのままスクロールに使うのは最小例です。実際は慣性や自然スクロールを自分で設計できます。

## 3. 保持入力の管理

ランタイムは必ず解放しますが、Input 自身も後始末するべきです。特にボタン保持 UI では、up を送り忘れないことが重要です。

```js
const heldButtons = new Set();

function press(button) {
  if (heldButtons.has(button)) return;
  const ack = W2IN.pointer.button(button, true);
  if (ack.ok) heldButtons.add(button);
}

function release(button) {
  if (!heldButtons.has(button)) return;
  heldButtons.delete(button);
  W2IN.pointer.button(button, false);
}

function releaseEverything() {
  for (const button of [...heldButtons].reverse()) release(button);
}

// ページが見えなくなったら必ず解放する。
document.addEventListener('visibilitychange', () => {
  if (document.hidden) releaseEverything();
});
window.addEventListener('blur', releaseEverything);
window.addEventListener('pagehide', releaseEverything);

// ランタイムが解放したことを知る。
W2IN.on('released', (event) => {
  heldButtons.clear();
  console.log('runtime released', event.count, 'sent', event.sent);
});
```

- 二重 up はランタイムが冪等に無視しますが、台帳を自分で持つと UI の状態も正しくなります。
- `input.released.sent` が `count` より小さい場合、実際には送れていません。
- トランスポート再接続後に保持入力を再生しないでください。

## 4. 長押しリピート（パッケージの責務）

ランタイムはキーリピートを生成しません。

```js
function startRepeat(code, intervalMs = 120) {
  const timer = setInterval(() => {
    W2IN.key.tap(code);
  }, intervalMs);

  return function stopRepeat() {
    clearInterval(timer);
  };
}
```

レート制限（400 msg/s）とホストの負荷に注意し、過剰なリピートを避けてください。

## 5. レスポンシブなレイアウト

```js
function applyViewport(viewport) {
  document.documentElement.style.setProperty('--app-width', viewport.widthCss + 'px');
  document.documentElement.style.setProperty('--app-height', viewport.heightCss + 'px');
  document.body.dataset.orientation = viewport.orientation;

  const insets = viewport.insetsCss || { top: 0, right: 0, bottom: 0, left: 0 };
  for (const side of ['top', 'right', 'bottom', 'left']) {
    document.documentElement.style.setProperty('--inset-' + side, insets[side] + 'px');
  }
}

W2IN.on('viewport', applyViewport);
if (W2IN.viewport) applyViewport(W2IN.viewport);
```

```css
body {
  padding: var(--inset-top) var(--inset-right) var(--inset-bottom) var(--inset-left);
  display: grid;
  grid-template-rows: auto 1fr auto;
  height: var(--app-height);
}

@media (orientation: landscape) {
  .keys { grid-template-columns: repeat(8, minmax(44px, 1fr)); }
}
```

- 固定 px や LG WING の寸法を前提にしない。
- `env(safe-area-inset-*)` も併用できる。
- IME 表示中は `viewport.changed` が来るので、最初の値をキャッシュしない。

## 6. プリセットの保存

```js
const SAVE_KEY = 'preset.main';

async function savePreset(preset) {
  try {
    // 16 KiB のメッセージ上限を意識して小さく保つ。
    await W2IN.storage.set(SAVE_KEY, JSON.stringify(preset));
    return true;
  } catch (error) {
    console.warn('save failed', error.message);
    return false;
  }
}

async function loadPreset() {
  const raw = await W2IN.storage.get(SAVE_KEY);
  if (!raw) return null;
  try {
    return JSON.parse(raw);
  } catch (_) {
    return null; // 壊れたプリセットは適用しない。
  }
}
```

- 取り込んだ JSON は**適用前に検証**する。
- `storage.private` には秘密を保存しない。
- 大きなデータは 16 KiB 制限に注意し、複数キーに分割するなどの設計を行う。

## 7. 文書の入出力

```js
async function exportPreset(preset) {
  try {
    await W2IN.document.save(JSON.stringify(preset, null, 2), {
      suggestedName: 'preset.json',
      mimeType: 'application/json'
    });
  } catch (error) {
    console.warn('export cancelled or failed', error.message);
  }
}

async function importPreset() {
  try {
    const result = await W2IN.document.open({ mimeTypes: ['application/json'] });
    if (result.cancelled || !result.text) return null;
    return JSON.parse(result.text);
  } catch (error) {
    console.warn('import cancelled or failed', error.message);
    return null;
  }
}
```

- `storage.document` 権限とユーザー操作が必要。
- 同時に 1 件だけ保留できる。
- 現行 SDK はキャンセル時に `Error` で reject するため `catch` に入る。将来の SDK は結果を返す可能性があるため `cancelled` も確認している。
- 最大 256 KiB の UTF-8 テキスト。

## 8. よくある間違い

| 間違い | 正しい扱い |
| --- | --- |
| ブラウザの `alert()` で確認する | HTML `<dialog>` を使う |
| 修飾キーのフラグをランタイムが付けると思う | 自分で down/up する |
| `pointer.move` を transport 用に 2 倍する | 補正しない。ホストが感度を適用する |
| down したまま画面遷移する | `blur` / `visibilitychange` / `pointercancel` で up する |
| `ok:true` をホスト到達と解釈する | ランタイムの受理まで。ホストは別 |
| `localStorage` を永続 preset に使う | `storage.private` を使う |
| 1 メッセージに大量のテキストを入れる | 16 KiB 制限と 64 コードポイント制限を守る |
| 権限拒否で例外を投げて UI を止める | graceful degradation する |

## 次に読む

- [SDK リファレンス](SDK-Reference)
- [Input 開発](Input-Development)
- [ビルド・署名・デバッグ](Build-Sign-Debug)
