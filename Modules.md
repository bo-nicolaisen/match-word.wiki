# Modules

Every non-UI JavaScript module: core helpers, models, views, controllers, the entry point and the data files. UI components are documented on [Components](Components).

```
assets/js/
  site.js                      entry point
  app/
    core/        EventEmitter.js, dom.js
    models/      TermsModel.js, ScreenshotModel.js, StickerModel.js
    views/       AppView.js, SidebarView.js, ToolbarView.js, StageView.js
    controllers/ AppController.js, DragController.js
  components/    → see Components
```

## Data flow (MVC)

```
user action ─▶ component callback ─▶ Controller ─▶ Model ──'change'──▶ View ─▶ re-render components
```

- **Models** hold state, emit `'change'`, and never touch the DOM.
- **Views** subscribe to models and render components into a page slot. They don't change models.
- **Controllers** create the models and views, and turn user actions (passed in as callback props) into model calls.
- **Components** never import models or controllers.

---

# Entry point

## site
**File:** [`assets/js/site.js`](https://github.com/bo-nicolaisen/match-word/blob/main/assets/js/site.js)

Loaded by `index.html` as `<script type="module">`. Creates `AppController` on `#app` and calls `init()`.

---

# Core

## EventEmitter
**File:** [`app/core/EventEmitter.js`](https://github.com/bo-nicolaisen/match-word/blob/main/assets/js/app/core/EventEmitter.js) · **Export:** `class EventEmitter`

A minimal pub/sub. All models extend it.

| Method | Returns | Description |
|---|---|---|
| `on(event, fn)` | `() => void` | Subscribe. Returns an unsubscribe function. |
| `emit(event, payload?)` | `void` | Call every listener for `event` |

## dom
**File:** [`app/core/dom.js`](https://github.com/bo-nicolaisen/match-word/blob/main/assets/js/app/core/dom.js) · **Exports:** `el`, `mount`

| Function | Description |
|---|---|
| `el(tag, attrs?, ...children)` | Creates an element. `attrs` takes: `class` (a string or an array, with falsy entries skipped), `dataset` (object), `style` (object), `on<Event>` (listener, e.g. `onClick`, `onDragstart`), or any attribute/property. `null`, `undefined` and `false` values and children are skipped; strings become text nodes; arrays are flattened. |
| `mount(parent, ...children)` | Replaces all children of `parent` |

```js
el('button', { class: ['a-button', active && 'is-active'], onClick }, 'Save')
```

---

# Models

## TermsModel
**File:** [`app/models/TermsModel.js`](https://github.com/bo-nicolaisen/match-word/blob/main/assets/js/app/models/TermsModel.js) · **Extends:** `EventEmitter` · **Emits:** `'change'`

Holds the subjects and terms from `terms.json`, and which subject is active.

| Member | Type | Description |
|---|---|---|
| `constructor(url = 'assets/data/terms.json')` | | |
| `subjects` | `Subject[]` | All subjects |
| `activeSubjectId` | `string \| null` | Set to the first subject after loading |
| `load()` | `Promise<void>` | Fetches the JSON and emits `change`. Throws if the response is not OK. |
| `setSubject(id)` | `void` | Emits `change` if the subject changed |
| `activeSubject` | `Subject \| null` | getter |
| `activeTerms` | `Term[]` | getter. The terms of the active subject. |
| `findTerm(termId)` | `Term \| null` | Searches all subjects |

## ScreenshotModel
**File:** [`app/models/ScreenshotModel.js`](https://github.com/bo-nicolaisen/match-word/blob/main/assets/js/app/models/ScreenshotModel.js) · **Extends:** `EventEmitter` · **Emits:** `'change'`

The current screenshot and the list of bundled example images.

| Member | Type | Description |
|---|---|---|
| `constructor(url = 'assets/data/screenshots.json')` | | |
| `manifest` | `{ title, src }[]` | Bundled images |
| `src` | `string \| null` | What the `<img>` shows: an asset path or a `blob:` URL |
| `assetSrc` | `string \| null` | The selected bundled image; `null` when the image was pasted or dropped |
| `loadManifest()` | `Promise<void>` | Fetches the manifest and emits `change` |
| `setFromBlob(blob)` | `void` | Pasted or dropped image. Creates an object URL and revokes the previous one. |
| `setFromAsset(src)` | `void` | Bundled image. `''` clears the image. |

## StickerModel
**File:** [`app/models/StickerModel.js`](https://github.com/bo-nicolaisen/match-word/blob/main/assets/js/app/models/StickerModel.js) · **Extends:** `EventEmitter` · **Emits:** `'change'`

Stickers on the current screenshot. **Not saved**: they are lost on reload and cleared when the image changes.

| Member | Type | Description |
|---|---|---|
| `stickers` | `Sticker[]` | `{ id, termId, label, explanation, x, y }`. `x` and `y` are a percentage (0–100) of the image. |
| `add(term, x, y)` | `void` | Creates a sticker with the id `s1`, `s2`, … |
| `move(id, x, y)` | `void` | |
| `remove(id)` | `void` | |
| `clear()` | `void` | Emits only if there were stickers |

`x` and `y` are clamped to 0–100.

---

# Views

Each view gets a **slot** element from the page, the models it reads, and a handlers object it passes to its components as callback props. Re-rendering keeps keyboard focus on the same element.

## AppView
**File:** [`app/views/AppView.js`](https://github.com/bo-nicolaisen/match-word/blob/main/assets/js/app/views/AppView.js)

`new AppView(root, { terms, screenshot, stickers }, handlers)` mounts `MatchWordPage` in `root` and creates the three views below, each in its own slot. Exposes `sidebar`, `toolbar` and `stage`, and has a `render()` method that renders all three.

## SidebarView
**File:** [`app/views/SidebarView.js`](https://github.com/bo-nicolaisen/match-word/blob/main/assets/js/app/views/SidebarView.js) · **Slot:** `sidebar` · **Renders:** `Sidebar` · **Listens to:** `TermsModel`

| Method | Description |
|---|---|
| `render()` | Re-renders the sidebar |
| `showError(message)` | Shows a loading error in place of the term list |

Handlers used: `onSubjectChange`, `onTermDragStart`, `onTermActivate`.

## ToolbarView
**File:** [`app/views/ToolbarView.js`](https://github.com/bo-nicolaisen/match-word/blob/main/assets/js/app/views/ToolbarView.js) · **Slot:** `toolbar` · **Renders:** `Toolbar` · **Listens to:** `ScreenshotModel` (the image, and whether it was pasted), `StickerModel` (for the sticker count)

Also holds two pieces of temporary UI state that don't belong in a model:

| Method / getter | Description |
|---|---|
| `render()` | Re-renders the toolbar |
| `setCopyState(state)` | `'idle' \| 'copying' \| 'copied' \| 'downloaded' \| 'error'`. Result states go back to `'idle'` after 2 s. |
| `copyState` | getter. The current copy state, used by `AppController` to ignore double clicks. |
| `showNotice(message)` | Shows a message in `.o-toolbar__notice` for 5 s |

Handlers used: `onImageChange`, `onPasteImage`, `onCopySnapshot`, `onClearStickers`.

## StageView
**File:** [`app/views/StageView.js`](https://github.com/bo-nicolaisen/match-word/blob/main/assets/js/app/views/StageView.js) · **Slot:** `stage` · **Renders:** `Stage` and `Sticker` atoms · **Listens to:** `ScreenshotModel`, `StickerModel`

Renders in two parts so the image isn't replaced and the scroll position is kept:

| Method / getter | Description |
|---|---|
| `render()` | Re-mounts `Stage` **only when `screenshot.src` changes**, then calls `renderStickers()` |
| `renderStickers()` | Re-mounts only the stickers in `.o-stage__layer` |
| `canvas` | getter. `.o-stage__canvas`; sticker percentages are relative to this element. |
| `scroller` | getter. `.o-stage`, the scroll container. |
| `setDropActive(bool)` | Turns the `.o-stage--drop-active` highlight on or off |
| `snapshot()` | `Promise<Blob>`. A PNG of the image with its stickers, made by [`renderSnapshot`](#snapshot). Rejects if no image is loaded. |

Handlers used: `onDragOver`, `onDragLeave`, `onDrop`, `onStickerPointerDown`, `onStickerKeyDown`, `onStickerRemove`.

## snapshot
**File:** [`app/views/snapshot.js`](https://github.com/bo-nicolaisen/match-word/blob/main/assets/js/app/views/snapshot.js) · **Export:** `renderSnapshot(canvasEl): Promise<Blob>` · **Used by:** `StageView.snapshot()`

Draws the screenshot and its stickers onto an off-screen `<canvas>` and returns a PNG.

- **Resolution:** the image's natural size (scale = `naturalWidth / displayed width`), capped at 16,000 px per side. Stickers are scaled by the same factor, so the PNG looks exactly like the screen.
- **Matches the screen:** each sticker's position, size, background, border, radius, font, color and `box-shadow` are read from the rendered DOM (`getBoundingClientRect`, `getComputedStyle`). Restyling stickers in CSS or changing tokens changes the snapshot automatically. Never hard-code sticker styles here.
- The sticker's invisible remove button is left out of the drawn box.
- Same-origin images and `blob:` URLs are safe to draw. An image from another origin without CORS would make `toBlob` fail.

---

# Controllers

## AppController
**File:** [`app/controllers/AppController.js`](https://github.com/bo-nicolaisen/match-word/blob/main/assets/js/app/controllers/AppController.js)

`new AppController(root).init()`:
1. Creates `models = { terms, screenshot, stickers }`.
2. Creates a `DragController` and an `AppView`, passing handlers from both.
3. Listens for `paste` (Ctrl+V) on `document`. A pasted image clears the stickers and calls `screenshot.setFromBlob`.
4. Loads `terms.json` and `screenshots.json` in parallel. If the terms fail to load, the sidebar shows an error (with a hint when the page is opened as a file).

Handlers it defines:

| Handler | Behavior |
|---|---|
| `onSubjectChange(id)` | `terms.setSubject(id)` |
| `onImageChange(src)` | Clears the stickers, then calls `screenshot.setFromAsset(src)` |
| `onClearStickers()` | `stickers.clear()` |
| `onPasteImage()` | "Paste image from clipboard" in the picker. Reads the clipboard with `navigator.clipboard.read()` (the browser may ask for permission) and loads the first image like Ctrl+V does. If there is no image, or reading is unsupported or blocked, it shows a notice via `toolbar.showNotice` telling the user to take a screenshot or press Ctrl+V. |
| `onCopySnapshot()` | Copies `stage.snapshot()` to the clipboard as `image/png` with `navigator.clipboard.write([new ClipboardItem(...)])`, so students can paste it into a document. Shows progress with `toolbar.setCopyState`. If clipboard writing fails (unsupported, not a secure context, permission denied), it **downloads** `match-word.png` instead (state `'downloaded'`). |

> The PNG is passed to `ClipboardItem` as a **promise**, created synchronously in the click handler. Safari only allows clipboard writes that start inside the user gesture, so don't `await` before calling `clipboard.write`.

> The Clipboard API needs a secure context: `https` or `localhost` (Live Server is fine).

> Stickers are always cleared **before** the image changes, so old stickers never flash on the new image.

## DragController
**File:** [`app/controllers/DragController.js`](https://github.com/bo-nicolaisen/match-word/blob/main/assets/js/app/controllers/DragController.js)

`new DragController({ terms, stickers }, getStageView, onImageFile)`. Its `handlers` getter returns:

| Handler | Interaction |
|---|---|
| `onTermDragStart(e, termId)` | HTML5 drag. Writes the term id under the MIME type `application/x-match-word-term` (and `text/plain`). |
| `onDragOver(e)` | Accepts the drag if it is a term (and an image is loaded) or a file. Highlights the stage. |
| `onDragLeave(e)` | Removes the highlight when the drag leaves the stage |
| `onDrop(e)` | A dropped image file calls `onImageFile`. A dropped term becomes `stickers.add(term, x%, y%)`, with the position measured against `StageView.canvas`. |
| `onTermActivate(termId)` | Keyboard: places the term in the center of the visible part of the image |
| `onStickerPointerDown(e, id)` | Moves a sticker with pointer events (mouse and touch) and pointer capture. Updates the position live and calls `stickers.move` on release (only if it moved). |
| `onStickerKeyDown(e, id)` | Arrow keys move 1% (5% with Shift). Delete or Backspace removes. |
| `onStickerRemove(id)` | × button or double-click |

---

# Data files

## terms.json
**File:** [`assets/data/terms.json`](https://github.com/bo-nicolaisen/match-word/blob/main/assets/data/terms.json) · **Read by:** `TermsModel`

```json
{ "subjects": [ { "id": "css", "name": "CSS", "terms": [
  { "id": "css-flexbox", "term": "Flexbox", "explanation": "…" } ] } ] }
```
Term `id`s must be unique across **all** subjects. Use the subject id as a prefix, e.g. `css-…`.

## screenshots.json
**File:** [`assets/data/screenshots.json`](https://github.com/bo-nicolaisen/match-word/blob/main/assets/data/screenshots.json) · **Read by:** `ScreenshotModel`

```json
[ { "title": "Example: Coffee shop", "src": "assets/img/screenshots/coffee-shop.svg" } ]
```
`src` is relative to `index.html`. The images are stored in `assets/img/screenshots/`.
