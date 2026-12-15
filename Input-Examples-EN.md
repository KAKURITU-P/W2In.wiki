# Examples

**English** | [日本語](Input-Examples)

> **Scope**: Developer examples. package 0.1 / protocol v1, using only official SDK 0.1 APIs. Reference commit `e1abd50`.
> **Note**: The snippets are excerpts for readability. Check error handling, permission availability and host connection in a real Input.

## 1. Keyboard pad (modifier-aware)

The package must press and release modifiers explicitly.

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

For simple chords, use `W2IN.key.chord(['SHIFT'], 'A')`.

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

- Without `touch-action: none`, the browser may consume a gesture as scrolling and `pointermove` stops.
- You may tune sensitivity in the Input, but do not add transport-specific compensation.
- Using two-finger `dy` directly for scrolling is a minimal example; inertia and natural scrolling are your design.

## 3. Managing held input

The runtime always releases, but the Input should clean up too. For a hold-to-press UI, never forget the up.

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

// Release when the page is no longer visible.
document.addEventListener('visibilitychange', () => {
  if (document.hidden) releaseEverything();
});
window.addEventListener('blur', releaseEverything);
window.addEventListener('pagehide', releaseEverything);

// Learn when the runtime released.
W2IN.on('released', (event) => {
  heldButtons.clear();
  console.log('runtime released', event.count, 'sent', event.sent);
});
```

- A duplicate up is idempotently ignored by the runtime, but tracking the ledger yourself keeps the UI correct.
- If `input.released.sent` is less than `count`, the releases were not actually sent.
- Never replay held input after a transport reconnect.

## 4. Long-press repeat (package responsibility)

The runtime does not generate key repeat.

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

Mind the rate limit (400 msg/s) and host load; avoid excessive repeat.

## 5. Responsive layout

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

- Do not assume fixed pixels or LG WING dimensions.
- `env(safe-area-inset-*)` can be used as well.
- The viewport changes when the IME appears; do not cache the first value.

## 6. Saving a preset

```js
const SAVE_KEY = 'preset.main';

async function savePreset(preset) {
  try {
    // Keep it small: the message limit is 16 KiB.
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
    return null; // Never apply a corrupt preset.
  }
}
```

- **Validate imported JSON before applying it.**
- Never store secrets in `storage.private`.
- For large data, mind the 16 KiB limit and split across keys.

## 7. Document import/export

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

- Requires `storage.document` and a user action.
- Only one request may be pending.
- The current SDK rejects with an `Error` on cancellation, so the `catch` path runs. The code also checks `cancelled` in case a future SDK resolves with a result.
- UTF-8 text up to 256 KiB.

## 8. Common mistakes

| Mistake | Correct approach |
| --- | --- |
| Using browser `alert()` for confirmation | Use HTML `<dialog>` |
| Assuming the runtime adds modifier flags | Press and release modifiers yourself |
| Doubling `pointer.move` for the transport | Do not compensate; the host applies sensitivity |
| Navigating away while a button is held | Release on `blur` / `visibilitychange` / `pointercancel` |
| Treating `ok:true` as host delivery | It means runtime acceptance only |
| Using `localStorage` for durable presets | Use `storage.private` |
| Packing huge text into one message | Respect 16 KiB and 64 code points |
| Throwing on a denied permission and stopping the UI | Degrade gracefully |

## Read next

- [SDK reference](SDK-Reference-EN)
- [Input development](Input-Development-EN)
- [Build, sign and debug](Build-Sign-Debug-EN)
