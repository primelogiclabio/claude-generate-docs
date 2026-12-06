---
name: generate-docs
description: Generate project documentation or research documentation as a self-contained HTML file (system/light/dark theme, jump-to-section nav menu, no external network calls), a plain Markdown file, a PDF, or any mix of the three — HTML + Markdown by default. Use this whenever the user asks to document, write up, explain, or create project documentation, research documentation, an overview/comparison/decision doc for a technical topic, system, or architecture choice, or a step-by-step guide (how-to, setup or install steps, runbook, with fill-in fields for values the reader supplies) — even if they just say "write this up," "document this," or "create an overview of X" without naming a format. Especially relevant for cross-project research, architecture explainers, build-vs-buy comparisons, and anything meant to be read later by the user or a colleague rather than just answered in chat.
---

# Generate docs

Produces a doc for a technical topic in up to four formats, all from the same source material — write the content once, then render it once per format:

- **HTML** — one self-contained `.html` file people can just double-click open.
- **Markdown** — the same content in a plain `.md` file (for pasting into a wiki, diffing in git, or reading in a terminal).
- **PDF** — a print of the HTML, for attaching, emailing or printing.
- **Claude artifact** — the same HTML published as a private page at a claude.ai link, which the user can share from claude.ai. Only offered when this session has the artifact publishing tools (`publish_files` / `publish_version`).

## Pick the formats first

Before writing anything, settle which formats to produce:

- **If the request already says** ("just the HTML", "markdown only", "and a PDF", "as an artifact", "give me a link"), use that and don't ask.
- **Otherwise ask once**, as a multi-select question with HTML, Markdown and PDF as the choices (plus Claude artifact when the publishing tools are available) and HTML + Markdown preselected / marked recommended. Any non-empty combination is valid (HTML only, Markdown only, HTML + PDF, artifact only…).
- **If you can't ask** (a non-interactive or scheduled run), produce HTML + Markdown.

## Why these shapes

The HTML version is the one people actually read: it's visual, its diagrams answer back when clicked, it follows the reader's system light/dark setting (with a toggle to override it, and a choice of accent colour), and it has a jump-to-section menu so a 10-section doc doesn't turn into endless scrolling. The Markdown version exists because not every place a doc ends up (a git repo, a work wiki, a Slack paste) wants to run arbitrary HTML — Markdown travels better there. The PDF is for places that want a fixed, printable file (an email attachment, a ticket, a printout); it loses the interactivity, so it's an extra, not a replacement. The artifact is for sharing a link instead of a file: colleagues open it in claude.ai with the theme, nav and fields still working. HTML + Markdown is the default because together they cover reading and reuse.

## Before writing: gather the real content first

Don't start from the template. Start from the actual facts, numbers, trade-offs, and sources for the topic — research it, read the relevant code, or use what's already been established in the conversation. The template below is just the container; a good-looking doc with thin or made-up content is worse than no doc. If the topic involves comparing options (stack choices, tools, architectures), verify claims rather than reciting priors — e.g. check an actual LICENSE file before stating a tool is free, or check version/config files before describing what's "currently installed."

## HTML structure

Build the HTML whenever HTML, PDF or Claude artifact was chosen (the PDF is printed from it and the artifact is published from it; if only PDF was chosen, build the HTML in a scratch location and don't deliver it). One HTML file serves all three: don't fork a separate artifact version. Build one `<html>` file, inline `<style>` and `<script data-doc>` (always mark the doc's own scripts `data-doc`), nothing loaded from a CDN or network — it has to open and work offline, forever, with no dependency rot. Rough shape for explainers and comparisons, adapt section count/order to the topic (step-by-step guides use the outline under **Guides and fill-in fields** instead):

1. **Header** — the pixel character (see **The character**) left of the title, then the title, one-line description, maybe a short stats row if there are a few headline numbers worth surfacing immediately.
2. **Why this / the problem** — a short plain-language framing before diving into mechanics. If there's a real-world analogy that helps (e.g. "think of the broker as the front desk for a building with many tenant companies"), use it.
3. **Core explainer section(s)** — the main content: what the thing is, how it works, comparisons. Prefer:
   - **Real `<table>` markup** for comparisons, not prose trying to do a table's job, with the row and column highlight from **Tables** below.
   - **Interactive diagrams** for architecture and flow, by default. You list the parts, the labeled links between them and any walkthroughs; the page draws the picture and lets the reader hover or click a part to light up what it talks to and read what it does, and step through a scenario hop by hop. Read [diagrams.md](diagrams.md) for the markup, CSS and JS before drawing one. Draw a static inline SVG only if the user asks for one; never paste in a screenshot or an image that won't theme or scale.
   - **Scenario walkthroughs** ("what happens when X fails," "one request step by step") when tracing a concrete path through the system clarifies it better than describing it abstractly. When the path runs through a diagram, make it one of the diagram's walkthroughs, and keep the prose for the why.
4. **Decision framework / verdict**, if the doc is a comparison — be concrete about when each option actually wins, not just a feature list. A reader should be able to find themselves in it ("if you have fewer than N servers, do A; past that, B").
5. **Open questions / limits** — say plainly what isn't decided or what the doc doesn't cover. Don't paper over gaps.
6. **References** — this section is always included, not optional. Link to the primary sources actually used while researching (official docs, license files, RFCs, vendor pages), plus anything the reader would need to download or install to act on the doc. Group them if there are several categories (e.g. "official docs," "libraries mentioned," "alternatives considered"). If a tool has lookalike/scam/reseller domains that show up in search results, name the real official one explicitly and call out the lookalikes by domain so the reader doesn't land on the wrong site. Every factual claim or comparison point in the doc should trace back to something in this list — don't cite a source in the body and then leave it out of References, and don't put a link in References that nothing in the doc actually relied on.
7. **Version stamp** — the page ends with one quiet line saying which version of this skill made it and when (see **Version stamp** below).

### Version stamp

This skill changes from release to release, so **every doc records which version made it**: a small footer line at the very end of the page, and a `generator` meta tag in `<head>`. Anyone who finds an old doc can then tell whether it predates a feature or a fix.

- **Read the version from this skill's `.claude-plugin/plugin.json`** (the `version` field; the folder this SKILL.md is in holds it) each time you write a doc. Never write it from memory or copy it from another doc. If the file can't be read, leave the number out ("Generated on 2026-12-05 with generate-docs") rather than guess.
- **The date is today's local date**, written `YYYY-MM-DD`.
- **Updating a doc refreshes the stamp** to the version and date of the update, since that's the version whose rules the page now follows.
- It goes after References, outside `<main>`, in the `<footer>`; print and the PDF keep it, a guide's filled copy keeps it as it was, and an artifact shows it like any page.

```html
<meta name="generator" content="generate-docs 0.6.2"> <!-- in <head> -->
...
<footer class="doc-stamp">Generated on 2026-12-05 with generate-docs 0.6.2</footer> <!-- last thing in .content -->
```

```css
.doc-stamp{margin:56px 0 0; padding-top:12px; border-top:1px solid var(--line); font-size:.78rem; color:var(--muted)}
```

### The character

**Every HTML doc has the pixel character in its header**, left of the title: a small still picture of the author, drawn from `buddy.svg` in this skill's folder. Read that file and paste its `<svg>` element as it is into the header, inside a `<span class="buddy" aria-hidden="true">` (it is decoration: the title already says what the page is). Don't redraw it, recolour it or write it from memory. It is one path, about 6 KB, with no ids or scripts, so it works offline, in the artifact and in the PDF. Leave it out only if the user asks for a doc without it, or for one that goes outside their own circle.

```css
.title-row{display:flex; align-items:center; gap:12px}
.buddy{flex:none; width:48px; height:48px; line-height:0}
.buddy svg{width:100%; height:100%; image-rendering:pixelated}
@media (max-width:700px){ .buddy{width:36px; height:36px} }
```

```html
<div class="title-row"><span class="buddy" aria-hidden="true"><!-- the contents of buddy.svg --></span><h1>Doc title</h1></div>
```

The Markdown version has no character.

### Light/dark theme

**Default to the system theme**: with no saved choice, the page follows the reader's OS/browser light/dark setting (`prefers-color-scheme`) and switches live if that setting changes. A small toggle button in the header cycles **System → Light → Dark** and shows the current mode ("Theme: System"). Persist an explicit Light or Dark choice with `localStorage` (keyed per doc, like the fields' `STORE`); choosing System removes the saved key. Wrap every `localStorage` call in `try/catch` (the snippets below do): it works in a local file and usually in a published artifact, but a sandboxed frame may refuse it, and the page must still work — it just forgets the choice. Only start in a fixed theme if the user asks for one.

Use CSS custom properties on `:root` for the light palette, overridden under `[data-theme="dark"]`. The script always sets `data-theme` to the *resolved* theme, so the CSS needs only that one dark selector. Leave `--accent` and `--accent-soft` out of both palettes: the accent rules (below) set them. Put the first part in a `<script>` at the top of `<head>` so the page never flashes the wrong theme or accent:

```css
:root{color-scheme:light; /* light palette vars, no --accent */}
[data-theme="dark"]{color-scheme:dark; /* dark palette vars, no --accent */}
```

```html
<!-- top of <head>; every script the doc writes is marked data-doc (see guide-fields.md) -->
<script data-doc>
  var THEME_KEY = 'topic-name-theme';
  var darkMQ = window.matchMedia('(prefers-color-scheme: dark)');
  function savedTheme() { try { return localStorage.getItem(THEME_KEY); } catch (e) { return null; } } // 'light' | 'dark' | null (= system)
  function applyTheme() { var t = savedTheme(); document.documentElement.setAttribute('data-theme', t || (darkMQ.matches ? 'dark' : 'light')); }
  applyTheme();
  // accent colour (see Accent colour below): the reader's saved pick, or the doc's default
  var ACCENT_KEY = 'topic-name-accent', ACCENT_DEFAULT = 'blue', ACCENTS = ['blue', 'teal', 'green', 'purple', 'orange', 'pink'];
  function savedAccent() { try { var a = localStorage.getItem(ACCENT_KEY); return ACCENTS.indexOf(a) >= 0 ? a : null; } catch (e) { return null; } }
  document.documentElement.setAttribute('data-accent', savedAccent() || ACCENT_DEFAULT);
</script>
```

```html
<div class="theme-tools"> <!-- in the header -->
  <button type="button" class="theme-btn" id="theme-btn"></button>
  <!-- the accent swatches (below) -->
</div>
```

```js
var themeBtn = document.getElementById('theme-btn');
function labelTheme() { var t = savedTheme(); themeBtn.textContent = 'Theme: ' + (t === 'light' ? 'Light' : t === 'dark' ? 'Dark' : 'System'); }
themeBtn.addEventListener('click', function () {
  var next = { '': 'light', light: 'dark', dark: '' }[savedTheme() || ''];
  try { if (next) localStorage.setItem(THEME_KEY, next); else localStorage.removeItem(THEME_KEY); } catch (e) {}
  applyTheme(); labelTheme();
});
darkMQ.addEventListener('change', applyTheme); // only changes anything while on System
labelTheme();
```

### Accent colour

**Every HTML doc lets the reader pick its accent colour**: a row of six swatches next to the theme button. The accent colours links, the current-section mark and anything else the doc highlights, and each swatch has a light and a dark value, so a pick works in either theme. Set `ACCENT_DEFAULT` to the swatch that suits the topic. Save the reader's pick per doc like the theme (`ACCENT_KEY`, in `try/catch`), and remove the key when they pick the default again. If the user asks for a particular colour, add it as a seventh accent, with a light and a dark value that each reach 4.5:1 against the page and surface backgrounds, and make it the default.

The accent rules set `--accent` and `--accent-soft`. Derive any other accent tint from `--accent` with `color-mix()` rather than writing a fixed colour, or a swatch won't change it. The dark values sit in `@media screen`, so a print uses the light value of the reader's accent.

```css
/* on <html> (set by the head script) and on each swatch, so a swatch shows its own colour */
[data-accent="blue"]{--accent:#2556c4}
[data-accent="teal"]{--accent:#0f6e6e}
[data-accent="green"]{--accent:#27702b}
[data-accent="purple"]{--accent:#6d3fc0}
[data-accent="orange"]{--accent:#a84a08}
[data-accent="pink"]{--accent:#be185d}
@media screen{
  [data-theme="dark"][data-accent="blue"], [data-theme="dark"] [data-accent="blue"]{--accent:#86a8ff}
  [data-theme="dark"][data-accent="teal"], [data-theme="dark"] [data-accent="teal"]{--accent:#5cc8c0}
  [data-theme="dark"][data-accent="green"], [data-theme="dark"] [data-accent="green"]{--accent:#7bd389}
  [data-theme="dark"][data-accent="purple"], [data-theme="dark"] [data-accent="purple"]{--accent:#b69cff}
  [data-theme="dark"][data-accent="orange"], [data-theme="dark"] [data-accent="orange"]{--accent:#f5a35c}
  [data-theme="dark"][data-accent="pink"], [data-theme="dark"] [data-accent="pink"]{--accent:#f48fb8}
}
:root{--accent-soft:color-mix(in srgb, var(--accent) 12%, var(--bg))}
.theme-tools{display:flex; flex-wrap:wrap; align-items:center; gap:12px}
.accent-pick{display:flex; gap:6px}
.swatch{width:20px; height:20px; padding:0; border-radius:50%; border:1px solid var(--line-strong); background:var(--accent); cursor:pointer}
.swatch[aria-pressed="true"]{box-shadow:0 0 0 2px var(--bg), 0 0 0 4px var(--fg)}
.swatch:focus-visible{outline:2px solid var(--fg); outline-offset:4px}
```

Each value reaches 4.5:1 against near-white (`#fff` to `#f1f3f7`) and near-black (`#14171c` to `#23272f`) backgrounds; keep the page's `--bg` and `--surface` in those ranges, or recheck.

Write the swatches into the HTML, inside `.theme-tools` after the theme button, rather than building them in the script: a guide's **Download filled copy** records the page after the scripts have run, so built buttons would be built a second time when the copy opens.

```html
<div class="accent-pick" role="group" aria-label="Accent colour">
  <button type="button" class="swatch" data-accent="blue" title="Blue" aria-label="Blue"></button>
  <button type="button" class="swatch" data-accent="teal" title="Teal" aria-label="Teal"></button>
  <button type="button" class="swatch" data-accent="green" title="Green" aria-label="Green"></button>
  <button type="button" class="swatch" data-accent="purple" title="Purple" aria-label="Purple"></button>
  <button type="button" class="swatch" data-accent="orange" title="Orange" aria-label="Orange"></button>
  <button type="button" class="swatch" data-accent="pink" title="Pink" aria-label="Pink"></button>
</div>
```

```js
var swatches = Array.prototype.slice.call(document.querySelectorAll('.swatch'));
function markAccent() { var a = document.documentElement.getAttribute('data-accent'); swatches.forEach(function (b) { b.setAttribute('aria-pressed', String(b.getAttribute('data-accent') === a)); }); }
swatches.forEach(function (b) {
  b.addEventListener('click', function () {
    var a = b.getAttribute('data-accent');
    try { if (a === ACCENT_DEFAULT) localStorage.removeItem(ACCENT_KEY); else localStorage.setItem(ACCENT_KEY, a); } catch (e) {}
    document.documentElement.setAttribute('data-accent', a); // set directly, so the pick still applies when storage is refused
    markAccent();
  });
});
markAccent();
```

### Section headings

**Make every heading level look different from the text and from each other**, so a reader skimming the page sees where each section starts and where its parts are. Each section (`<h2>`) opens with a banner: a band tinted with the accent, a shade deeper than the tinted boxes inside sections (fields, panels), with a solid accent bar on its left. Each part (`<h3>`) is in the accent colour with a rule under it. An `<h4>` is a small muted label. All three follow the reader's accent and theme.

```css
main h2{margin:56px 0 16px; padding:12px 18px; font-size:1.4rem; line-height:1.3; letter-spacing:-.005em;
  background:color-mix(in srgb, var(--accent) 26%, var(--bg)); border-left:6px solid var(--accent); border-radius:0 10px 10px 0;
  -webkit-print-color-adjust:exact; print-color-adjust:exact} /* the band prints too */
main h3{margin:32px 0 10px; padding-bottom:6px; font-size:1.15rem; line-height:1.35; color:var(--accent); border-bottom:1px solid var(--line)}
main h4{margin:20px 0 6px; font-size:.8rem; letter-spacing:.07em; text-transform:uppercase; color:var(--muted)}
main h2 + h3{margin-top:20px} /* a part right under its banner */
```

Titles inside cards, panels or grid cells are labels, not parts of the page outline: give them their own quieter style (`.card h3{color:var(--fg); border:0; padding:0; margin:0 0 6px}`), so a grid of cards doesn't look like a run of parts. Keep the banner off the `<h1>` title and the header.

### Tables

**Every table lights up where the reader is pointing**, so a long row or a tall column in a comparison is easy to follow. Hovering a cell tints its row and its column, the cell itself a little stronger, and the row's and column's header cells turn the accent colour: the reader sees at a glance which option and which criterion the cell belongs to. Hovering a column header lights the whole column (follow one option down), and a row header the whole row. Clicking or tapping a cell pins that highlight, with an outline, so it stays while the reader scrolls or reads on a touch screen; clicking it again, or anywhere outside the table, lets it go. This holds for every table in the doc, two-column ones included.

Mark tables up so the headers are real: column headers as `<th scope="col">` in a `<thead>`, and the first cell of each row as `<th scope="row">`. In a comparison, put the options in columns and the criteria in rows, so "follow one option down" is a column. A divider row that spans the whole table (`<td colspan="4">`) is fine: it lights with its row, never with a column.

**A table wider than the screen scrolls sideways inside its own box**, never widening the page: on a phone a wide page also pushes the sticky menu bar out of view. The script wraps every table in a `.table-scroll` box for this, so the doc's markup needs nothing extra. Keep cell text short enough that a comparison of three or four options still reads on a phone; the scroll is the fallback, not the plan.

```css
/* each table sits in a box that scrolls sideways when the table is wider than the screen */
.table-scroll{max-width:100%; overflow-x:auto; margin:16px 0}
.table-scroll > table{margin:0}
@media print{ .table-scroll{overflow:visible} }
/* screen only: the tint is an inset shadow over the cell's own background, so striped rows keep their stripes and no background rule can hide it */
@media screen{
  main table .hl-row, main table .hl-col{--hl:color-mix(in srgb, var(--accent) 9%, transparent); box-shadow:inset 0 0 0 100vmax var(--hl)}
  main table .hl-cross{--hl:color-mix(in srgb, var(--accent) 20%, transparent)}
  [data-theme="dark"] main table .hl-row, [data-theme="dark"] main table .hl-col{--hl:color-mix(in srgb, var(--accent) 14%, transparent)}
  [data-theme="dark"] main table .hl-cross{--hl:color-mix(in srgb, var(--accent) 28%, transparent)}
  main table th.hl-row, main table th.hl-col{color:var(--accent)}
  main table.hl-pinned .hl-cross{outline:2px solid var(--accent); outline-offset:-2px}
}
```

```js
// row and column highlight: hover a cell, or click/tap it to pin, to light its row and column
document.querySelectorAll('main table:not(.values-table)').forEach(function (table) {
  if (!table.parentElement.classList.contains('table-scroll')) { // a guide's filled copy already has the box
    var box = document.createElement('div');
    box.className = 'table-scroll';
    table.parentNode.insertBefore(box, table);
    box.appendChild(table);
  }
  var grid = [], pos = new Map(), cols = 0, pinned = null, touch = false;
  // where each cell sits, so colspan and rowspan cells land in the right columns
  Array.prototype.forEach.call(table.rows, function (tr, r) {
    grid[r] = grid[r] || [];
    var c = 0;
    Array.prototype.forEach.call(tr.cells, function (cell) {
      while (grid[r][c]) c++;
      pos.set(cell, { row: r, col: c });
      for (var i = 0; i < cell.rowSpan; i++) for (var j = 0; j < cell.colSpan; j++) (grid[r + i] = grid[r + i] || [])[c + j] = cell;
      c += cell.colSpan;
    });
    cols = Math.max(cols, c);
  });
  function clear() {
    table.querySelectorAll('.hl-row, .hl-col, .hl-cross').forEach(function (c) { c.classList.remove('hl-row', 'hl-col', 'hl-cross'); });
  }
  function light(cell) {
    clear();
    if (!cell) return;
    var p = pos.get(cell), inHead = !!cell.closest('thead'), rowHead = cell.tagName === 'TH' && !inHead;
    if (!inHead) (grid[p.row] || []).forEach(function (c) { c.classList.add('hl-row'); });
    if (!rowHead && cell.colSpan < cols) grid.forEach(function (row) { var c = row[p.col]; if (c && c.colSpan < cols) c.classList.add('hl-col'); });
    cell.classList.add('hl-cross');
  }
  clear(); // a guide's filled copy may have been saved with a table lit
  table.classList.remove('hl-pinned');
  table.addEventListener('pointerdown', function (e) { touch = e.pointerType === 'touch'; });
  table.addEventListener('pointerover', function (e) {
    var cell = e.target.closest('td, th');
    if (!pinned && e.pointerType !== 'touch' && pos.has(cell)) light(cell);
  });
  table.addEventListener('pointerleave', function () { if (!pinned) clear(); });
  table.addEventListener('click', function (e) {
    var cell = e.target.closest('td, th');
    if (!pos.has(cell) || e.target.closest('a, button, input, select, textarea, summary') || String(getSelection())) return; // links work, and selecting text doesn't pin
    pinned = pinned === cell ? null : cell;
    table.classList.toggle('hl-pinned', !!pinned);
    light(pinned || (touch ? null : cell)); // unpinned with a mouse: back to plain hover
  });
  document.addEventListener('click', function (e) {
    if (pinned && !table.contains(e.target)) { pinned = null; table.classList.remove('hl-pinned'); clear(); }
  });
});
```

Put it in the same `<script data-doc>` as the nav code, or one of its own near the end of `<body>`, before a guide's fields script (which stays last). Besides the scroll box, it only adds and removes classes.

### Commands in more than one shell

**When a command is written differently in different shells, give it for each shell the reader might use**, as tabs over the code: **PowerShell** and **Command Prompt** for Windows, **bash** for Linux and macOS. Picking a tab switches every command on the page to that shell, and the pick is remembered, across docs too. With nothing picked yet, Windows readers start on PowerShell and everyone else on bash.

- **Write the Command Prompt version whenever the step can be done there**, in real cmd syntax: `set NAME=value`, `%NAME%`, `%USERPROFILE%`, `^` to continue a line, `mkdir`, `copy`, `curl.exe`, `tar`, `certutil -hashfile`. Leave it out when the step needs PowerShell (a cmdlet with no cmd counterpart, such as `Test-NetConnection`; object pipelines; here-strings); a Command Prompt reader then sees the PowerShell version with a note saying to run that one in PowerShell.
- **A command that's the same in every shell** (`git clone …`, `docker ps`) stays one plain `<pre>`, with no tabs.
- **A step for one platform only** (a registry change, a systemd unit) gives just that platform's shells, and the prose says so.
- Fill-in tokens work inside every variant, and a guide's Copy button sits on each one.
- Use shell tabs, never a choice field, for commands that differ only by shell; choice fields are for other options (see **Guides and fill-in fields**).

```html
<div class="shells">
<pre data-shell="powershell"><code>New-Item -ItemType Directory -Force "$HOME\valkey-data" | Out-Null
docker run -d --name valkey -v "$HOME\valkey-data:/data" -p 6379:6379 valkey/valkey:8.1.1</code></pre>
<pre data-shell="cmd"><code>mkdir "%USERPROFILE%\valkey-data"
docker run -d --name valkey -v "%USERPROFILE%\valkey-data:/data" -p 6379:6379 valkey/valkey:8.1.1</code></pre>
<pre data-shell="bash"><code>mkdir -p ~/valkey-data
docker run -d --name valkey -v ~/valkey-data:/data -p 6379:6379 valkey/valkey:8.1.1</code></pre>
</div>
```

```css
.shells{margin:12px 0 16px}
.shells pre{margin-top:0}
.shell-tabs{display:flex; flex-wrap:wrap; gap:4px; margin:0 0 6px}
.shell-tabs button{font:inherit; font-size:.8rem; padding:3px 12px; border-radius:999px; border:1px solid var(--line-strong); background:var(--surface); color:var(--muted); cursor:pointer}
.shell-tabs button:hover{color:var(--fg)}
.shell-tabs button[aria-pressed="true"]{background:var(--accent); border-color:var(--accent); color:var(--bg)}
.shell-note{margin:0 0 6px; font-size:.85rem; color:var(--muted)}
.shell-off{display:none !important}
@media print{
  .shell-tabs, .shell-note{display:none !important}
  html:not(.shell-picked) .shells .shell-off{display:block !important} /* nothing picked (such as the generated PDF): every shell */
  .shells pre[data-shell]::before{display:block; margin:0 0 6px; font-family:system-ui, sans-serif; font-weight:650; font-size:.8rem}
  .shells pre[data-shell="powershell"]::before{content:"PowerShell"}
  .shells pre[data-shell="cmd"]::before{content:"Command Prompt"}
  .shells pre[data-shell="bash"]::before{content:"bash"}
}
```

```js
// commands in more than one shell: tabs over each group, one pick for every command, remembered across docs
(function () {
  var SHELL_KEY = 'generate-docs-shell', NAMES = { powershell: 'PowerShell', cmd: 'Command Prompt', bash: 'bash' };
  var groups = Array.prototype.slice.call(document.querySelectorAll('.shells'));
  if (!groups.length) return;
  var picked = null;
  try { picked = localStorage.getItem(SHELL_KEY); } catch (e) {}
  if (!NAMES[picked]) picked = null;
  var platform = (navigator.userAgentData && navigator.userAgentData.platform) || navigator.platform || '';
  var chosen = picked || (/win/i.test(platform) ? 'powershell' : 'bash');

  function variants(g) { // a guide's fields script wraps each <pre> with its Copy button: hide the wrapper with it
    return Array.prototype.filter.call(g.querySelectorAll('pre[data-shell]'), function (pre) { return NAMES[pre.getAttribute('data-shell')]; })
      .map(function (pre) { return { shell: pre.getAttribute('data-shell'), el: pre.closest('.code') || pre }; });
  }
  function apply() {
    groups.forEach(function (g) {
      var vs = variants(g), has = function (s) { return vs.some(function (v) { return v.shell === s; }); };
      if (!vs.length) return;
      // the picked shell, else the other Windows shell (Command Prompt readers get PowerShell), else the first one given
      var shown = has(chosen) ? chosen : chosen === 'cmd' && has('powershell') ? 'powershell' : chosen === 'powershell' && has('cmd') ? 'cmd' : vs[0].shell;
      vs.forEach(function (v) { v.el.classList.toggle('shell-off', v.shell !== shown); });
      g.querySelectorAll('.shell-tabs button').forEach(function (b) { b.setAttribute('aria-pressed', String(b.getAttribute('data-for') === shown)); });
      var note = g.querySelector('.shell-note');
      note.textContent = shown === chosen ? '' : 'No ' + NAMES[chosen] + ' version of this one: run it in ' + NAMES[shown] + '.';
      note.hidden = shown === chosen;
    });
    document.documentElement.classList.toggle('shell-picked', !!picked); // a print shows the picked shell, or every shell if none was picked
  }
  function init() { // runs after every script, so a guide's filled copy is saved without the tabs
    groups.forEach(function (g) {
      var vs = variants(g);
      if (!vs.length || g.querySelector(':scope > .shell-tabs')) return;
      var bar = document.createElement('div'), note = document.createElement('p');
      bar.className = 'shell-tabs';
      bar.setAttribute('role', 'group');
      bar.setAttribute('aria-label', 'Shell');
      note.className = 'shell-note';
      vs.forEach(function (v) {
        var b = document.createElement('button');
        b.type = 'button';
        b.textContent = NAMES[v.shell];
        b.setAttribute('data-for', v.shell);
        b.addEventListener('click', function () {
          var y = b.getBoundingClientRect().top;
          chosen = picked = v.shell;
          try { localStorage.setItem(SHELL_KEY, v.shell); } catch (e) {}
          apply();
          window.scrollBy(0, b.getBoundingClientRect().top - y); // blocks above may change height: keep the pressed tab still
        });
        bar.appendChild(b);
      });
      g.insertBefore(note, g.firstChild);
      g.insertBefore(bar, note);
    });
    apply();
  }
  if (document.readyState === 'loading') document.addEventListener('DOMContentLoaded', init); else init();
})();
```

Put it in a `<script data-doc>` near the end of `<body>`; it waits until every script has run, so it works with a guide's Copy buttons wherever it sits. The pick's key is shared by every doc on purpose: a reader's shell is the same from one doc to the next.

### Jump-to-section menu

Every doc gets a navigation menu linking to each major section. This is what "context menu" or "nav menu" requests are almost always asking for, as distinct from a literal right-click menu — check with the user once if a request is ambiguous, but default to this reading.

- **Wide screens (≥ 1024px): a left pane, always open.** The page is a two-column grid: a sticky section list on the left, the doc on the right. Desktop readers have the width, so don't hide the sections behind a button — a collapsed floating button in a corner is the wrong default here.
- **Narrow screens (< 1024px): the same list collapses** into a sticky bar at the top with a "Sections" button that drops the list down. It's one `<nav>` restyled by a media query, not two copies of the list.
- **Highlight where the reader is** as they scroll: the section in view, and the part in view when the nav lists parts (below). After a click on a link, mark that link until the reader scrolls on their own, even when the section is too short or too near the end of the page to reach the top. Keep the highlighted link visible if the pane has to scroll.
- **The doc's title heads the menu**, as a link back to the top of the page: in the wide pane above the section list (up to three lines, then cut off with "…"), and in the narrow bar beside the "Sections" button (one line, cut off with "…"). It keeps the reader oriented once the header has scrolled away. Use the same words as the `<h1>`, shortened if they run long. The `<nav>` keeps `aria-label="On this page"`, so screen readers still hear what the list is.
- **One nav only.** Don't also put a row of section links in the header; the pane replaces it.

#### Subheadings in the nav

Sections often have parts (`<h3>`s). Decide section by section whether those parts get their own links, nested under the section's link:

- **List the parts** when a section has two or more that a reader could want to jump to on their own: separate components, interfaces, options, steps, scenarios, sub-analyses. Long, multi-part sections are where readers get lost, so these benefit most.
- **Keep it one link** when the section has a single `<h3>`, or its `<h3>`s are labels rather than destinations: card or panel titles in a side-by-side grid, or a few short groups under one heading (like vendor groups in References).
- **Two levels at most.** Never put `<h4>`s in the nav. A section that seems to need a third level is usually two sections.
- **Long nav, collapse the parts.** If the nav would have more than about 25 links in total, add the `collapse-subs` class to the `<nav>`: each section's parts then show only while the reader is in that section. Each section that has parts gets a chevron beside its link (pointing right while its parts are hidden, down while they show), so the reader can see which sections have parts and open or close them without leaving their place on the page. A section they open stays open until they close it; the section they're in opens by itself. Under about 25, show them all.
- Every listed `<h3>` needs an `id`. While one of its parts is active, the section's link stays marked in a quieter style, so the reader still sees which section they're in.
- The Markdown file needs nothing extra: the parts are already its `###` headings.

A starting point that meets all of this (adapt the colors to the page's own variables, keep the behavior):

```html
<div class="layout">
  <nav class="sidenav" id="sidenav" aria-label="On this page"> <!-- add class "collapse-subs" past ~25 links -->
    <button type="button" class="sidenav-btn" aria-expanded="false" aria-controls="sidenav-list">Sections</button>
    <a class="sidenav-title" href="#top">Valkey and Postgres setup</a> <!-- the doc's title; #top is the top of the page -->
    <ol id="sidenav-list">
      <li><a href="#problem">The problem</a></li>
      <li><a href="#interfaces">Interfaces</a>
        <ol>
          <li><a href="#agent-api">Agent HTTP API</a></li>
          <li><a href="#app-api">App API</a></li>
        </ol>
      </li>
      <!-- one <li> per section, in page order -->
    </ol>
  </nav>
  <div class="content"><!-- header, main, footer --></div>
</div>
```

```css
.sidenav ol{list-style:none; margin:0; padding:0}
.sidenav a{display:block; padding:5px 12px; border-left:2px solid transparent; color:var(--muted); text-decoration:none; font-size:.9rem; line-height:1.35}
.sidenav a:hover{color:var(--fg)}
.sidenav a[aria-current="true"]{color:var(--accent); border-left-color:var(--accent); font-weight:650}
/* parts: indented under their section, which stays marked while one of its parts is active */
.sidenav ol ol{margin:0 0 4px}
.sidenav ol ol a{padding:3px 12px 3px 26px; font-size:.84rem}
.sidenav li.in-path > a:not([aria-current="true"]){color:var(--fg); font-weight:650}
/* collapse-subs: parts show while the reader is in the section (in-path) or after they open it (open); shut closes the current one */
.sidenav.collapse-subs li:not(.in-path):not(.open) > ol, .sidenav.collapse-subs li.shut > ol{display:none}
.sidenav li.has-parts{display:grid; grid-template-columns:minmax(0, 1fr) auto; align-items:start}
.sidenav li.has-parts > ol{grid-column:1 / -1}
.sub-toggle{display:grid; place-items:center; width:32px; height:32px; margin:0 4px 0 0; padding:0; border:0; border-radius:6px; background:none; color:var(--muted); cursor:pointer}
.sub-toggle:hover{background:var(--accent-soft); color:var(--fg)}
.sub-toggle:focus-visible{outline:2px solid var(--accent); outline-offset:1px}
.sub-toggle::before{content:""; width:6px; height:6px; margin-left:-3px; border-right:2px solid currentColor; border-bottom:2px solid currentColor; transform:rotate(-45deg); transition:transform .15s} /* a chevron pointing right */
.sub-toggle[aria-expanded="true"]::before{margin:-3px 0 0; transform:rotate(45deg)} /* pointing down */
@media (prefers-reduced-motion:reduce){ .sub-toggle::before{transition:none} }
/* narrow: sticky top bar + drop-down */
.sidenav{position:sticky; top:0; z-index:20; display:flex; align-items:center; gap:12px; margin:-32px -16px 24px; padding:8px 16px; background:var(--bg); border-bottom:1px solid var(--line)}
.sidenav .sidenav-title{flex:1; min-width:0; padding:0; border:0; overflow:hidden; white-space:nowrap; text-overflow:ellipsis; font-weight:650; font-size:.95rem; line-height:1.3; color:var(--fg)} /* .sidenav .sidenav-title outranks .sidenav a */
.sidenav .sidenav-title:hover{color:var(--accent)}
.sidenav-btn{font:inherit; font-size:.9rem; font-weight:650; padding:6px 14px; border-radius:999px; border:1px solid var(--line-strong); background:var(--surface); color:var(--fg); cursor:pointer}
.sidenav > ol{display:none; position:absolute; left:16px; right:16px; top:100%; max-height:70vh; overflow:auto; padding:8px; background:var(--surface); border:1px solid var(--line-strong); border-radius:12px; box-shadow:0 8px 24px var(--shadow)}
.sidenav.open > ol{display:block}
main [id]{scroll-margin-top:64px}
/* wide: left pane, always open */
@media (min-width:1024px){
  .layout{display:grid; grid-template-columns:220px minmax(0, 1fr); gap:48px; max-width:1320px; margin:0 auto}
  .content{min-width:0; margin:0} /* no auto margins: they size the column to its widest table and the page scrolls sideways */
  .sidenav{display:block; top:32px; align-self:start; max-height:calc(100vh - 64px); overflow-y:auto; margin:0; padding:0; background:none; border:0}
  .sidenav-btn{display:none}
  .sub-toggle{width:24px; height:24px; margin-top:3px}
  .sidenav .sidenav-title{display:-webkit-box; -webkit-box-orient:vertical; -webkit-line-clamp:3; white-space:normal; margin:0 0 12px 14px}
  .sidenav > ol{display:block; position:static; max-height:none; overflow:visible; padding:0; background:none; border:0; border-left:1px solid var(--line); border-radius:0; box-shadow:none}
  .sidenav a{margin-left:-1px}
  main [id]{scroll-margin-top:16px}
}
```

The negative top margin and `top:32px` assume `body` has 32px of top padding and 16px side padding; match them to the page's actual padding.

```js
var nav = document.getElementById('sidenav');
var navBtn = nav.querySelector('.sidenav-btn');
function setOpen(open) { nav.classList.toggle('open', open); navBtn.setAttribute('aria-expanded', String(open)); }
navBtn.addEventListener('click', function () { setOpen(!nav.classList.contains('open')); });
nav.addEventListener('click', function (e) { if (e.target.closest('a')) setOpen(false); });
document.addEventListener('click', function (e) { if (!nav.contains(e.target)) setOpen(false); });
document.addEventListener('keydown', function (e) { if (e.key === 'Escape' && nav.classList.contains('open')) { setOpen(false); navBtn.focus(); } });

var links = Array.prototype.slice.call(nav.querySelectorAll('ol a')); // the section links, not the title
var ids = links.map(function (a) { return a.getAttribute('href').slice(1); });
var targets = ids.map(function (id) { return document.getElementById(id); });

// collapse-subs: a chevron beside each section that has parts shows or hides them, without scrolling the page
var partLists = Array.prototype.filter.call(nav.querySelectorAll('li'), function (li) { return li.querySelector(':scope > ol'); });
function partsShown(li) { return !li.classList.contains('shut') && (li.classList.contains('in-path') || li.classList.contains('open')); }
function syncToggles() {
  partLists.forEach(function (li) { var b = li.querySelector(':scope > .sub-toggle'); if (b) b.setAttribute('aria-expanded', String(partsShown(li))); });
}
if (nav.classList.contains('collapse-subs')) partLists.forEach(function (li, n) {
  var ol = li.querySelector(':scope > ol'), name = li.querySelector(':scope > a').textContent.trim();
  var b = li.querySelector(':scope > .sub-toggle'); // a guide's filled copy already has them
  if (!b) { b = document.createElement('button'); b.type = 'button'; b.className = 'sub-toggle'; li.insertBefore(b, ol); }
  li.classList.add('has-parts');
  ol.id = ol.id || 'sidenav-parts-' + n;
  b.setAttribute('aria-controls', ol.id);
  b.setAttribute('aria-label', name + ': ' + ol.children.length + ' parts');
  b.addEventListener('click', function () {
    var show = !partsShown(li);
    li.classList.toggle('open', show);                                  // opened by the reader: stays open
    li.classList.toggle('shut', !show && li.classList.contains('in-path')); // closed while in it: stays shut until they leave
    syncToggles();
    // wide pane: bring the opened parts into the pane's view (the page itself doesn't move)
    if (show && nav.scrollHeight > nav.clientHeight && ol.offsetTop + ol.offsetHeight > nav.scrollTop + nav.clientHeight) {
      nav.scrollTop = Math.min(li.offsetTop, ol.offsetTop + ol.offsetHeight - nav.clientHeight);
    }
  });
});

function setActive(i) {
  var a = links[i];
  links.forEach(function (l) { l.setAttribute('aria-current', String(l === a)); });
  nav.querySelectorAll('.in-path').forEach(function (li) { li.classList.remove('in-path'); });
  // mark the active link's <li> and its section's <li> (with collapse-subs, this opens that section's parts)
  for (var li = a.parentElement; li; li = li.parentElement.closest('li')) li.classList.add('in-path');
  nav.querySelectorAll('.shut:not(.in-path)').forEach(function (s) { s.classList.remove('shut'); }); // a section closed by the reader opens by itself next time
  syncToggles();
  // keep the active link in view when the pane itself scrolls (wide layout only)
  if (nav.scrollHeight > nav.clientHeight && (a.offsetTop < nav.scrollTop || a.offsetTop + a.offsetHeight > nav.scrollTop + nav.clientHeight)) {
    nav.scrollTop = a.offsetTop - nav.clientHeight / 2;
  }
}
var current = -1, queued = false;
function show(i) { if (i !== current) { current = i; setActive(i); } }
// while scrolling: the last heading that has passed a line just below where a jumped-to heading lands
function spy() {
  var line = (parseFloat(getComputedStyle(targets[0]).scrollMarginTop) || 0) + 64, i = 0;
  while (i + 1 < targets.length && targets[i + 1].getBoundingClientRect().top <= line) i++;
  if (window.innerHeight + window.scrollY >= document.documentElement.scrollHeight - 2) i = targets.length - 1;
  return i;
}
// a clicked link stays marked until the reader scrolls on their own: a short section, or one near the
// end of the page, can't be scrolled far enough for the rule above to pick it
var pinned = false, settledY = null, settleTimer;
function armSettle() { clearTimeout(settleTimer); settleTimer = setTimeout(function () { settledY = window.scrollY; }, 150); }
function pin(id) { var i = ids.indexOf(id); if (i < 0) return; pinned = true; settledY = null; show(i); armSettle(); }
document.addEventListener('click', function (e) { var a = e.target.closest('a[href^="#"]'); if (a) pin(a.getAttribute('href').slice(1)); });
window.addEventListener('hashchange', function () { pin(decodeURIComponent(location.hash.slice(1))); });
function update() { queued = false; show(spy()); }
window.addEventListener('scroll', function () {
  if (pinned) {
    if (settledY === null) { armSettle(); return; }        // still moving to the clicked heading
    if (Math.abs(window.scrollY - settledY) < 4) return;
    pinned = false;                                         // the reader scrolled: back to the rule
  }
  if (!queued) { queued = true; requestAnimationFrame(update); }
}, { passive: true });
window.addEventListener('resize', function () { if (!pinned) update(); });
if (location.hash && ids.indexOf(decodeURIComponent(location.hash.slice(1))) >= 0) pin(decodeURIComponent(location.hash.slice(1))); else update();
```

Keep all three parts: the scroll rule alone marks the next section after a click on a short section or one near the end of the page. The line follows the headings' `scroll-margin-top`, so keep `main [id]{scroll-margin-top:…}` on the headings the nav links to.

### Guides and fill-in fields

A guide is a doc the reader follows step by step: a how-to, a setup or install procedure, a runbook, a migration checklist. It uses this outline instead of the explainer one:

1. **Header** — the pixel character (see **The character**) left of the title, then the title, one line on what the reader ends up with, and the remember/reset control if the guide has fields.
2. **Prerequisites** — what must already be installed, running or known, with versions.
3. **Steps** — one `<h3>` per step, numbered in the heading ("3. Start Valkey"), each with what to do, the exact command, and what success looks like. Steps are destinations, so they get nested links in the nav.
4. **Verify** — how to confirm the whole thing worked.
5. **Troubleshooting** — the likely failures, each with its symptom and its fix.
6. **References** — same rules as any doc.
7. **Version stamp** — same as any doc.

A short background section before Prerequisites is fine when the reader needs context, but keep it brief; the steps are the point.

**Fill-in fields.** When a value the reader supplies (a version, host name, port, path, project name, ticket number) appears in two or more places, or a step has the reader gather details to paste somewhere else, make it a field instead of telling the reader to edit each command. Fields work in any doc, not just guides. Read [guide-fields.md](guide-fields.md) for the markup, CSS and JS before writing one, and follow these rules:

- **One field per value, at first use.** The input sits inline in the step where the value is first needed, with a label and a realistic example as its placeholder. Every later use is a highlighted token that shows the value (or `<name>` until it's filled in) and jumps back to the field when clicked.
- **Copy buttons on every code block** copy the filled-in text. If a block uses a value that's missing or fails its format check, the button sends the reader to that field instead of copying.
- **Format checks** where a value has a known shape (a version like 1.2.3, a port, a ticket key like OPS-123): a `pattern` plus a one-line hint, shown next to the field when the entry doesn't match.
- **Choice fields** when steps differ by an option the reader picks, other than their shell (install method, package manager, cloud provider, edition): a `<select>` placed before the first step it affects, preset to the likeliest option for this reader, with each variant block marked `data-when`. A difference one sentence can cover doesn't need a choice field. Commands that differ only by shell use shell tabs (**Commands in more than one shell**), not a choice field.
- **Output blocks** when the reader has to hand details to someone or something else (a ticket note, a config file, a message to ops): one block that assembles the values into paste-ready text, with its own Copy button.
- **Sharing the values.** Values live in each reader's own browser, so the values bar carries them between people: **Export values** saves a small values file, and **Import values** loads one (chosen, dropped or pasted) into the reader's own copy of the doc, where it's remembered like values they typed, with an Undo. **Copy values** gives plain-text `name=value` pairs, one per field, for a ticket, chat or config file, which Import also accepts.
- **Sharing the result.** **Save as PDF** prints the guide with the reader's values and chosen variants filled in, and **Download filled copy** makes a new `.html` file with the values built in. Every doc with fields gets all five buttons.
- **Values lock once entered.** A field locks when the reader leaves it with a good value, imports one, or copies a block that uses it, so a later step can't quietly change what earlier steps used. Its **Edit** button unlocks it and names the steps that use the value. Every doc with fields gets this; the fields script adds it.
- **Remembering is the reader's choice.** Values are saved in the browser for that doc by default. A "Remember my values on this device" checkbox turns that off (and deletes what was saved), and a Reset button clears everything.
- **Never make a field for a secret.** Passwords, tokens, API keys and private keys must not be typed into the page, saved, or copied by it. Have the command read an environment variable the reader sets in their own shell (`$env:PGPASSWORD`, `%PGPASSWORD%`, `"$PGPASSWORD"`), or leave a plain placeholder they replace after pasting, and say which.
- **No field for a value the author already knows.** Just write it.

### Verify before delivering

Before calling it done:
- Open the file in a real browser (the built-in browser pane, or Claude in Chrome) — don't just eyeball the source.
- Check both light and dark mode actually render correctly. With nothing saved, the page should match the system setting (emulate it with the pane's `colorScheme` option if available); the toggle should cycle System → Light → Dark, and a Light/Dark choice should survive a reload while System should not leave a saved key.
- Click each accent swatch in light and in dark mode: links, the nav mark and every accent tint change with it, and the pressed swatch is ringed. A pick should survive a reload, and picking the default again should leave no saved key. Print preview should use the light value of the picked accent.
- Hover across each table: the row and column light, the cell a little stronger, and their header cells turn the accent colour; a column header lights its column, a row header its row, a full-width divider row never lights as a column. Click a cell to pin it (outlined), click it again or outside the table to let go, and check a link in a cell still just opens. At a phone width, the widest table scrolls sideways inside its box while the page itself stays the screen's width (the sticky menu bar stays in view). Print preview shows no tint and nothing cut off.
- Skim the page: every section opens with its banner, parts stand out in the accent colour with a rule under them, and card titles don't look like parts. Check this in light, dark and print preview.
- Check the nav at a wide width (the left pane is visible without clicking anything and stays put while the page scrolls) and at a narrow width (it becomes the top bar, the "Sections" button opens and closes the list, and a jumped-to heading isn't hidden under the bar). In both, the doc's title heads the menu, a long one is cut off with "…" instead of pushing anything aside, and clicking it goes back to the top. In both, links work and the current-section highlight updates on scroll; clicking a short section's link or the last one marks that link, not the next one. If the nav lists parts, scroll through a multi-part section: the part highlight follows, the section link stays marked, and with `collapse-subs` only that section's parts are open. With `collapse-subs`, every section with parts shows a chevron (and none without): pressing it on another section opens its parts without the page moving, the section stays open as you scroll elsewhere, pressing it again closes it, and closing the section you're in hides its parts until you leave and come back. Try it in the narrow drop-down too: the list stays open.
- If the doc has fill-in fields: type a value and watch every use of it update; press Copy on a block with a value missing and with a malformed one (it should jump to the field, not copy); switch each choice field and check the right blocks show; reload with remembering on (values stay) and off (they're gone); press Reset. Then fill some values and check the share buttons: Copy values gives the `name=value` pairs under a `#` title line; Export values saves a values file; Download filled copy saves a file that opens with those values and only one set of Copy buttons per block; print preview (Save as PDF) shows the values, only the chosen variants and the values table, with no inputs, nav or buttons. Then Reset and import: the exported file fills every field and choice back in, pasting the Copy values list does the same, Undo import puts back what was there, a reload keeps the imported values (with remembering on), and pasting junk says nothing was imported. Then locking: leave a field with a good value and it locks (still in its box, bold in the accent colour, "· locked"); copying a block locks the values and the choice it uses; clicking a locked value's token goes to it without opening it; Edit unlocks it and lists the steps that use it, and leaving the field locks it again; importing over a locked value keeps it and says so; Reset unlocks everything; a reload and a filled copy keep the locks.
- If the doc has commands with shell tabs: with nothing saved, the tabs start on PowerShell on Windows and bash elsewhere; pick each tab and check every group on the page follows, the page doesn't jump, and the pick survives a reload. Pick Command Prompt and find a group with no cmd version: it shows PowerShell with the note. In a guide, each variant has its own Copy button and tokens fill in. Read each Command Prompt version once more for real cmd syntax (`%NAME%`, `set`, `^`). Print preview shows only the picked shell, labeled; the generated PDF shows every shell under its label.
- If the doc has a diagram, run the checks in [diagrams.md](diagrams.md): hover, click and keyboard on the parts, every walkthrough end to end, the image buttons, both themes, a narrow width and print preview.
- The header's character sits left of the title at the same height as the title block, is the pasted contents of `buddy.svg` (not a redrawn one), and stays in light, dark and print.
- The footer stamp names the version in this skill's `plugin.json` and today's date, and the `generator` meta tag matches it.
- Check the browser console for errors.
- Confirm there are no external network calls (no CDN `<script src>`, no remote fonts/images) — everything must be inline.

## Markdown version

Only when Markdown was chosen. Mirror the HTML's content and heading structure in plain Markdown: same sections, same tables (as Markdown tables), same scenario walkthroughs, same references list. Drop anything that's purely visual/interactive (the theme toggle, the accent swatches, the nav menu, the values bar) — render a diagram as a small ASCII sketch followed by its parts as a list and each walkthrough as a numbered list (see [diagrams.md](diagrams.md)). Give a command that has shell tabs once per shell, each fenced block under its label (*PowerShell*, *Command Prompt*, *bash*) and tagged `powershell`, `bat` or `bash`; where there's no Command Prompt version, say "Command Prompt: run the PowerShell version." The goal is that someone reading only the `.md` file gets the same information, just without the visual polish.

For a doc with fill-in fields, put a **Values used in this guide** table right after Prerequisites (or at the top of a non-guide doc): the placeholder (`<valkey-version>`), what it is, an example, its format, and which steps use it. Commands and output blocks keep the `<name>` placeholders. Steps that depend on a choice field show every variant, each labeled (*Docker*, *Installed package*).

End the file with the same version stamp as the HTML, after References: a `---` line, then `*Generated on 2026-12-05 with generate-docs 0.6.2*` with today's date and the version from `plugin.json`.

## PDF version

Only when PDF was chosen. Print it from the finished, verified HTML so the two never drift apart.

**Print stylesheet.** Every HTML doc gets an `@media print` block, whatever formats were chosen: it makes the reader's own Ctrl+P (and a guide's **Save as PDF** button) look right, and it's what the PDF step prints with:

```css
@media print{
  /* always print the light palette, whatever the screen theme: repeat the light vars here (not --accent: the accent rules print its light value), or rely on the PDF step's light emulation */
  .sidenav, .theme-tools, .values-bar, .copy-btn{display:none !important}
  .layout{display:block; max-width:none}
  body{padding:0}
  pre{white-space:pre-wrap; overflow-wrap:anywhere}  /* long lines wrap instead of being cut off */
  h2, h3{break-after:avoid}
  pre, table, figure, .field{break-inside:avoid}
  a[href^="http"]::after{content:" (" attr(href) ")"; font-size:.8em; color:var(--muted)} /* links stay usable on paper */
}
```

A doc with fill-in fields also needs the print rules and print-only values table from [guide-fields.md](guide-fields.md), and a doc with a diagram the print rules in [diagrams.md](diagrams.md) (they print the drawing, then the parts and walkthrough steps as lists). The PDF this step makes is printed blank (a fresh browser profile has no saved values), so its tokens show `<name>` placeholders and every choice variant appears under its label — the same content as the Markdown file. A reader who wants a PDF with their own values uses the guide's **Save as PDF** button.

**Producing the file.** Use a headless Chromium browser — Microsoft Edge is on every Windows machine; Chrome or Chromium elsewhere:

```bash
msedge --headless --disable-gpu --no-pdf-header-footer --user-data-dir="<scratch-dir>/edge-profile" --print-to-pdf="C:/path/topic-name.pdf" "file:///C:/path/topic-name.html"
```

Always pass a throwaway `--user-data-dir`: without it, if the reader already has Edge/Chrome open, the command hands off to that browser, exits 0, and writes no PDF. On Windows, run it through PowerShell's `Start-Process -Wait` so the call waits for the file. Check the PDF exists afterwards. (`chrome`/`google-chrome`/`chromium` take the same flags; on Windows the binaries are usually under `C:\Program Files (x86)\Microsoft\Edge\Application\msedge.exe` and `C:\Program Files\Google\Chrome\Application\chrome.exe`.) Headless printing uses the light `prefers-color-scheme` by default, so a System-themed page prints light. If no Chromium browser is available, say so and offer the HTML for the reader to print with Ctrl+P instead of reaching for another converter.

**Check it**: open the PDF (or render a page or two to an image) and confirm the nav and buttons are gone, nothing is cut off at the right edge, tables and code blocks aren't split awkwardly, and it's in the light palette.

## Claude artifact version

Only when Claude artifact was chosen. Publish the finished, verified HTML as it is; the snippets in this skill already handle the artifact frame. Read the artifact server's `guide` (topic `pages`) once per session before the first publish, and follow it over this section if they ever disagree.

**What changes inside an artifact**, and how the page copes:

- **Printing is refused.** A guide's **Save as PDF** button hides itself (the fields script detects the artifact by `window.claude`). Ctrl+P in the viewer prints claude.ai, not the doc, so if the user also wants a PDF, choose PDF as a format too.
- **Direct downloads are refused.** **Export values** and **Download filled copy** go through the `downloads` capability instead, and the viewer confirms each save. Declare it for any doc with fill-in fields or a diagram (below); without it those buttons hide themselves.
- **Import works as is**: choosing, dropping and pasting a file are allowed in the frame. This is how values travel between viewers of one artifact: each viewer's values stay in their own browser, so one exports and the other imports.
- **Copy buttons work** (clipboard writes from a click are allowed; the code already catches a refusal).
- **Diagrams work as is**; their Save PNG and Save SVG buttons use the same `downloads` capability, and Copy image needs none.
- **Storage may be missing.** `localStorage` keeps the theme and remembered values for one viewer in one browser, and may throw; the snippets wrap every call.
- **Section ids**: links only pass a plain `#name`, and claude.ai reserves some names. Never use `settings`, `sidebar`, `customize`, `upgrade`, `downloads` or anything starting `comment-` as an `id`.
- **Nothing loads from outside** — same as the offline rule, so no change. Links to other sites stay plain `<a href>`; the viewer opens them outside the page.

**Publishing**:

1. Write the HTML file first — in the docs folder when HTML was also chosen, otherwise in the same place (the file is the artifact's source, and later updates republish it; tell the user where it is).
2. Publish it with `publish_files` (`index.html` ← that file), with the doc's `<title>` as `title` and a one-word `icon` such as `book`. Without a files tool, use `publish_version` with the whole HTML as `content`.
3. If the doc has fill-in fields or a diagram, call `declare_capabilities` with `{"downloads": true}` on the new artifact, using the version the publish returned as `base_version`.
4. **Updating a doc that already has an artifact**: republish to the same artifact (`slug` + `base_version` from `get_artifact`, or find it with `list_artifacts` by title) rather than making a new one, so its link and sharing stay the same. If a capability is being added, declare it before publishing the page that uses it.
5. Give the user the link. New artifacts are private to them; they share it from the artifact's page on claude.ai (the tools can't change sharing).

**Check it**: open the link in the browser pane (the user may need to sign in to claude.ai there). Check the theme follows the system setting and the toggle works, the nav jumps and highlights, diagrams respond to clicks and walkthroughs, and for a guide: tokens update as you type, Copy values copies, Save as PDF is hidden, Export values and Download filled copy bring up the save confirmation (decline it — no need to download), and pasting a Copy values list into Import values fills the fields.

## Where to save and how to deliver

- **Project documentation** (about one project: its architecture, setup, stack, a decision made for it): save the chosen files into that project's `docs/` folder, creating it if it doesn't exist.
- **Research documentation** (cross-project research, tool or vendor comparisons, build-vs-buy studies with no single project as its home): ask the user where it goes, or use a general documentation folder if one is already established in the conversation.
- Name every file the same way aside from extension (`topic-name.html`, `topic-name.md`, `topic-name.pdf`). Deliver only the formats that were chosen — a scratch HTML built just to print a PDF stays out of the docs folder.
- Deliver files directly when the session can present them (`present_files`, `SendUserFile` or similar), and say where they were saved. An artifact is delivered as its link.

## A note on tone

These are explainer docs, often read by someone who isn't already deep in the topic. Write like you're teaching, not logging. Favor plain language over jargon where you can, and when you do use a technical term, it's fine to define it briefly in passing rather than assuming it's known. Guides keep the same tone with shorter, imperative steps: say what to do, then what the reader should see.
