# bifrost

The shared look, as one package of plain CSS: goblog's tmux design (palette,
JetBrains Mono, frame, status bar, panes, info line) plus the components an
admin app needs. No build step, no preprocessor, no dependencies.

## Install

From a version tag on GitHub; there is no registry. The repository is private,
so the machine needs git access to it.

```sh
npm install github:dfryer1193/bifrost#v0.1.0
```

## Use

With a bundler such as Vite, which also picks up the fonts:

```js
import "bifrost/bifrost.css";
import "bifrost/blog.css"; // only for blog pages
```

Without one, serve the package's files together and link `bifrost.css`; its
font URLs are relative (`./fonts/…`).

Open [`demo.html`](demo.html) in a browser to see every class.

## Files

| File | What is in it |
|---|---|
| `bifrost.css` | fonts, palette, base elements, frame, status bar, panes, info line, admin components |
| `blog.css` | goblog's file tree, post lists and markdown bodies |
| `fonts/`, `licenses/` | JetBrains Mono (`.woff2`) and its SIL Open Font License 1.1 |

## Palette

Custom properties on `:root`:

| Colour | Normal | Bright |
|---|---|---|
| black | `--black` `#222222` | `--bright-black` `#666666` |
| red | `--red` `#e84f4f` | `--bright-red` `#d23d3d` |
| green | `--green` `#b7ce42` | `--bright-green` `#bde077` |
| yellow | `--yellow` `#fea63c` | `--bright-yellow` `#ffe863` |
| blue | `--blue` `#66aabb` | `--bright-blue` `#aaccbb` |
| magenta | `--magenta` `#b7416e` | `--bright-magenta` `#e16a98` |
| cyan | `--cyan` `#6d878d` | `--bright-cyan` `#42717b` |
| white | `--white` `#dddddd` | `--bright-white` `#cccccc` |

Also `--bg`, `--fg`, `--dim`, `--code-bg`, `--rule`, `--pane-border`,
`--bar-bg`, `--colour008`, `--colour245`, `--bar-h` (status bar height) and
`--font`.

## Frame and panes

`.frame` is the page: status bar, panes, info line. The panes scroll, not the
page (on phones the page scrolls and `.pane.side` is hidden).

```html
<div class="frame">
  <header class="tbar">…</header>
  <div class="panes">…</div>
  <footer class="info">…</footer>
</div>
```

### Status bar: `.tbar`, `.sess`, `.sep`, `.wins`, `.win`, `.cur`, `.wi`, `.wn`, `.grow`, `.right`

```html
<header class="tbar">
  <a class="sess" href="/">[wolfbot]</a><span class="sep">//</span>
  <nav class="wins">
    <a class="win cur" href="/" aria-current="page"><span class="wi">0</span><span class="wn">games:list</span></a><span class="sep">//</span>
    <a class="win" href="/schedule">1 schedule</a><span class="sep">//</span>
  </nav>
  <span class="grow"></span>
  <span class="right"><span class="sep">//</span>2026.12.29<span class="sep">//</span></span>
</header>
```

### Phone drawer: `.ham`, `.drawer`

Shown below 760px. A `<details>`, so it needs no JavaScript.

```html
<details class="ham"><summary aria-label="menu">☰</summary><nav class="drawer">…</nav></details>
```

### Panes: `.panes`, `.pane`, `.label`, `.side`, `.active`, `.err`

`.panes` is two columns: 34ch and the rest.

```html
<div class="panes">
  <aside class="pane side"><span class="label">tree</span>…</aside>
  <main class="pane active"><span class="label">game</span>…</main>
</div>
```

`class="pane active err"` draws the pane red.

### Info line and content: `.info`, `.content`, `.error-text`

```html
<footer class="info"><span>left</span><span>right</span></footer>
<div class="content"><h1>Title</h1><p class="error-text">Something failed.</p></div>
```

## Admin components

### Buttons: `.btn`, `.primary`, `.danger`, `.disabled`, `.actions`

```html
<div class="actions">
  <button class="btn">Default</button>
  <button class="btn primary">Schedule</button>
  <button class="btn danger">Kick</button>
  <button class="btn" disabled>Disabled</button>
  <a class="btn disabled" aria-disabled="true">Disabled link</a>
</div>
```

`.disabled` only changes the look; a link still needs its `href` removed.

### Form fields: `.field`, `.field-label`, `.input`, `.select`, `.checkbox`, `.help`, `.error-text`, `.err`

```html
<div class="field">
  <label class="field-label" for="name">Channel name</label>
  <input class="input" id="name" type="text">
  <span class="help">Defaults to werewolf.</span>
</div>
<div class="field">
  <label class="field-label" for="day">Day length</label>
  <input class="input" id="day" type="number">
  <select class="select" aria-label="unit"><option>hours</option></select>
</div>
<label class="checkbox"><input type="checkbox"> Require execution</label>
<div class="field err">
  <label class="field-label" for="min">Minimum players</label>
  <input class="input" id="min" type="number" aria-invalid="true">
  <span class="error-text">At least 5.</span>
</div>
```

### Tables: `.table-wrap`, `.table`, `.clickable`, `.num`

```html
<div class="table-wrap">
  <table class="table">
    <thead><tr><th>Channel</th><th class="num">Players</th></tr></thead>
    <tbody><tr class="clickable" tabindex="0"><td>werewolf</td><td class="num">8</td></tr></tbody>
  </table>
</div>
```

The click and Enter handlers are the app's; keep a real link in the row where
you can.

### Tabs: `.tabs`, `.tab`, `.cur`

```html
<div class="tabs" role="tablist">
  <button class="tab cur" role="tab" aria-selected="true">state</button>
  <button class="tab" role="tab" aria-selected="false">history</button>
</div>
```

`aria-selected="true"` or `aria-current="page"` marks the current tab too.

### Dialogs: `.dialog`, `.label`, `.danger`, `.backdrop`

With the native element, which brings its own backdrop and focus handling:

```html
<dialog class="dialog danger">
  <span class="label">cancel game</span>
  <p>Cancel with no winner?</p>
  <form method="dialog" class="actions"><button class="btn">Keep</button><button class="btn danger">Cancel game</button></form>
</dialog>
```

Open it with `showModal()`. Or, if the app manages the dialog itself:

```html
<div class="backdrop">
  <div class="dialog" role="dialog" aria-modal="true">
    <span class="label">confirm</span>
    <p>Advance now?</p>
  </div>
</div>
```

### Banners: `.banner`, `.err`, `.warn`, `.ok`

```html
<div class="banner err" role="alert"><strong>error</strong>DM failed.</div>
<div class="banner warn"><strong>warning</strong>Below the minimum.</div>
<div class="banner ok"><strong>ok</strong>Saved.</div>
```

### Loading: `.loading`

```html
<p class="loading" role="status">loading</p>
```

### Badges: `.badge`, `.ok`, `.warn`, `.err`, `.info`, `.dim`

```html
<span class="badge ok">village</span> <span class="badge err">wolves</span>
<span class="badge warn">waiting</span> <span class="badge info">night</span>
<span class="badge dim">archived</span> <span class="badge">signup</span>
```

## Blog classes (`blog.css`)

### File tree: `.tree`, `.sel`, `.tag`, `.fold`, `.more`, `.ell`

```html
<div class="tree"><strong>~/</strong>
<details class="fold" open><summary>├── <a href="/">posts/</a></summary>│   ├── <a class="sel" href="#">a.md</a>
<details class="more"><summary>│   └── <span class="ell">...</span></summary>│   └── <a href="#">b.md</a>
</details></details>└── <a class="tag" href="#">go</a></div>
```

### Post lists: `.meta`, `.draft`, `.tags`, `.posts`, `.title`, `.taglist`

```html
<div class="meta"><time>2026.12.29</time><strong class="draft">draft</strong></div>
<ul class="posts"><li><time>2026.12.29</time> <a class="title" href="#">A post</a><ul class="tags"><li><a href="#">#go</a></li></ul><p>Summary.</p></li></ul>
<ul class="taglist"><li><a href="#">#go</a> (3)</li></ul>
```

### Markdown bodies: `.body`, `.self-link`

```html
<div class="body"><h2 id="x">Subheading<a class="self-link" href="#x">#</a></h2><p>Text.</p></div>
```
