# Interactive diagrams: starting point

Read this before drawing a diagram in a doc: an architecture overview, a data flow, the path a request takes, a before and after. It's a tested starting point: copy the pieces, adapt the colors to the page's own variables, keep the behavior.

**Every diagram is interactive unless the user asks for a static one.** You write the diagram as plain lists (its parts, the links between them, and optional walkthroughs), and the script draws it as an SVG and wires it up:

- **Hover or tab to a part**: it, its links and the parts it talks to light up; the rest fades.
- **Click a part** (or press Enter): a panel under the drawing says what the part does and lists what it connects to; clicking a name there moves to that part. Click it again, click empty space or press Esc to clear.
- **Walk through** (optional): buttons above the drawing play a scenario one step at a time ("Cache miss", "A node fails"). Each step lights the hop it describes, with a moving dash showing which way it goes, and shows the step's text in the panel. Back, Next, the arrow keys and Esc work. **All steps** (or Back from the first step) shows the whole route at once: every part and hop it uses lit, each hop numbered in step order (a hop taken twice shows both numbers, and a reply gets an arrowhead the way it goes), and the panel lists every step; a number there jumps to that step.
- **Enlarge**: a button in the drawing's top right corner (two arrows pointing out) opens the diagram over the whole window, the drawing as big as the window allows, up to three times its size. The walkthroughs and the panel come with it and keep working. The button again (arrows pointing in) or Esc brings it back, with the page where the reader left it.
- **Copy image, Save PNG, Save SVG**: buttons above the drawing hand the reader a copy to paste into a chat or a slide, or to save: the drawing as the reader sees it, in their theme and accent, held still: plain, a selected part lit with its links, one walkthrough step, or a walkthrough's whole route numbered. A walkthrough's image has its title (and step) in a strip above the drawing and in the file name, so it explains itself when shared; the caption is the SVG's title. Both are twice the drawing's size; the PNG stays sharp at that size and the SVG at any size. Opened on its own in a browser, the SVG sits centred and fitted in the window on its own background colour, like a picture in an image viewer; placed in a page, a slide or a doc, it's an ordinary image.
- **Print and PDF**: the drawing prints as it is, followed by the parts with their details and each walkthrough as a numbered list, so paper loses nothing.

It follows the reader's theme and accent colour and loads nothing from the network. In a Claude artifact, Save PNG and Save SVG go through the `downloads` capability (declare it, see SKILL.md); without it those two buttons hide, and Copy image still works where the browser allows it.

## What to draw

Draw the mechanism the doc's argument turns on, not an inventory: the boundary being crossed, the hop being added, the store a request reaches. Label every link with what moves along it ("SQL", "writes", "polls every 30s"). When comparing options, draw each option as its own diagram, with the parts they share in the same cells, so the reader can see the link one adds or removes. Up to about 5 columns by 4 rows reads well; past that, split it into two diagrams.

## Markup

```html
<figure class="dg" id="dg-order-read">
  <ul class="dg-nodes">
    <li data-node="browser" data-at="1,1" data-kind="actor"><b>Browser</b> <p>The customer's web app. It only ever talks to the API.</p></li>
    <li data-node="api" data-at="2,1"><b>Orders API</b> <small>Node 22</small> <p>Checks the cache before the database, and fills the cache on a miss.</p></li>
    <li data-node="cache" data-at="3,1"><b>Cache</b> <small>Valkey 8</small> <p>Keeps each order for 5 minutes (<code>SET … EX 300</code>).</p></li>
    <li data-node="pay" data-at="1,2" data-kind="external"><b>Payments</b> <small>Stripe</small> <p>Run by Stripe. Calls our webhook when a payment settles.</p></li>
    <li data-node="db" data-at="3,2" data-kind="store"><b>Orders DB</b> <small>PostgreSQL 16</small> <p>The source of truth: every write lands here first.</p></li>
  </ul>
  <ul class="dg-links">
    <li data-link="browser>api">HTTPS</li>
    <li data-link="api>cache" data-dir="both">GET / SET</li>
    <li data-link="api>db">SQL</li>
    <li data-link="api>pay">charge</li>
    <li data-link="pay>api" data-style="dashed">webhook</li>
  </ul>
  <ul class="dg-groups">
    <li data-area="2,1 3,2">Private network</li>
  </ul>
  <div class="dg-walks">
    <ol data-walk="Cache miss">
      <li data-show="browser>api">The browser asks the API for order 42.</li>
      <li data-show="api>cache">The API looks in the cache first. It isn't there.</li>
      <li data-show="api>db">So the API reads the order from the database…</li>
      <li data-show="api>cache">…saves it in the cache for 5 minutes…</li>
      <li data-show="api>browser">…and sends it back.</li>
    </ol>
    <ol data-walk="Cache hit">
      <li data-show="browser>api">The browser asks for order 42 again.</li>
      <li data-show="api>cache cache">The cache has it, so the database isn't touched.</li>
      <li data-show="api>browser">The API answers in a few milliseconds.</li>
    </ol>
  </div>
  <figcaption>Reads go through the cache, and only a miss reaches the database. Dashed: called by Stripe, not by us.</figcaption>
</figure>
```

- **Parts** (`.dg-nodes`): one `<li>` each. `data-node` is its id (letters, digits and hyphens); `data-at="column,row"` places it on a grid counted from 1,1 at the top left. The `<b>` is the label drawn in the box (a word or three), the optional `<small>` a second, quieter line (the product or version), and everything after them is the detail the panel shows: a sentence or two, which may hold `<code>` and links. Keep the `<b>` and `<small>` as direct children of the `<li>`, and put no `id` in the detail (the panel copies it).
- **Kinds** (`data-kind`, optional): `store` draws a cylinder (a database, a bucket, a queue's storage), `external` a dashed box (something you don't run), `actor` a rounded pill (a person or a client). Leave it off for your own services.
- **Links** (`.dg-links`): `data-link="from>to"` draws an arrow from one part to another, and the text is its label. `data-dir="both"` puts a head at each end (a request and its reply), `data-dir="none"` draws a plain line. `data-style="dashed"` draws it dashed: say in the caption what dashed means (async, optional, called by someone else). A request and its reply are one link with `data-dir="both"`. When the two ways carry different things, like the charge we send and the webhook that comes back later, give the pair two links, one each way with its own label: they run side by side, each label on its own side. Two is the most a pair can have.
- **Groups** (`.dg-groups`, optional): `data-area="column,row column,row"` (top-left and bottom-right cells) draws a labeled dashed boundary around those cells: a network, an account, a trust zone, a machine. Add `data-group="name"` (same rules as a part's id, and not one of them) when something talks to the whole group rather than to a part inside it: a link or a walkthrough step can then name the group like a part, and its arrow stops at the group's frame. See [Linking to a group](#linking-to-a-group).
- **Walkthroughs** (`.dg-walks`, optional): one `<ol data-walk="Title">` per scenario, one `<li>` per step. `data-show` lists what the step lights up, separated by spaces: `a>b` is a hop from `a` to `b` (along their link, whichever way it was declared, and the moving dash runs from `a` to `b`; when the pair has two links, the one declared from `a` to `b`), and a lone `a` is a part or a named group. Add a walkthrough whenever the doc traces a path through the system ("what happens when…"); it replaces a static numbered diagram, not the prose around it.
- **Caption**: the claim the picture makes, plus what any dashed line or group means. The script uses it as the drawing's accessible name.

**Layout.** Lines are straight, from box to box. Put linked parts in neighbouring cells, across or diagonally, and keep a part out of the straight path between two others that are linked, or the line will run through it. Leave a cell empty rather than squeezing. Boxes are all one size, set by the longest label, so keep labels short and put the rest in `<small>` or the detail. A label on a level link has only the gap between its two boxes, about 12 characters, and two links between a level pair share that gap (one label above, one below). A link label may stick out past the outer columns (beside a line in the last column, say): the drawing widens to fit it.

### Linking to a group

When a client talks to a server as a whole (the server's parts are drawn inside it), name the group and link to it. The arrow runs straight to the nearest side of the frame when the part is level with it (beside it, or above or below it), and to near a corner when it's diagonal, so place the part level with the group.

```html
<ul class="dg-nodes">
  <li data-node="pub" data-at="2,1" data-kind="actor"><b>Publisher</b> <p>…</p></li>
  <li data-node="chan" data-at="2,2"><b>Channel</b> <p>…</p></li>
  <li data-node="del" data-at="3,2"><b>Delivery</b> <p>…</p></li>
</ul>
<ul class="dg-links">
  <li data-link="pub>valkey">PUBLISH</li>
  <li data-link="chan>del">fan out</li>
</ul>
<ul class="dg-groups">
  <li data-group="valkey" data-area="2,2 3,2">Valkey, port 6379</li>
</ul>
```

Here `pub` sits above the group's first column, so `PUBLISH` drops straight onto its top edge. Hovering Publisher lights the frame too, and a step can show `pub>valkey`. A link can't join a group to a part inside it (link the part itself), and the panel names a group without making it clickable.

## CSS

Uses the page's `--bg`, `--surface`, `--fg`, `--muted`, `--line`, `--line-strong`, `--accent` and `--accent-soft`.

```css
.dg{margin:24px 0}
.dg [hidden]{display:none !important}
.dg > figcaption{margin:8px 0 0; font-size:.9rem; color:var(--muted)}
.dg > .dg-links, .dg > .dg-groups{display:none} /* drawn in the picture */
.dg-nodes, .dg-walks ol{margin:8px 0; padding-left:1.3em}
.dg-nodes small{margin-left:.4em; color:var(--muted)}
.dg-nodes p, .dg-walks p{margin:2px 0 8px}
.dg-walks ol::before{content:attr(data-walk); display:block; margin:0 0 4px -1.3em; font-weight:650}
/* once drawn, the lists stay for screen readers and print */
@media screen{ .dg.is-live > .dg-nodes, .dg.is-live > .dg-walks{position:absolute; width:1px; height:1px; overflow:hidden; clip-path:inset(50%); white-space:nowrap} }
.dg-stage{--dg-halo:var(--surface); border:1px solid var(--line); border-radius:12px; background:var(--surface); overflow:hidden}
.dg-bar{display:flex; flex-wrap:wrap; align-items:center; gap:6px 10px; padding:10px 14px; border-bottom:1px solid var(--line); font-size:.85rem; color:var(--muted)}
.dg-bar button, .dg-conn button{font:inherit; cursor:pointer}
.dg-bar button{padding:4px 12px; white-space:nowrap; border-radius:999px; border:1px solid var(--line-strong); background:var(--bg); color:var(--fg)}
.dg-bar button[aria-pressed="true"]{background:var(--accent); border-color:var(--accent); color:var(--bg)}
.dg-bar button[aria-disabled="true"]{opacity:.45; cursor:default}
.dg-stepper{display:inline-flex; flex-wrap:wrap; align-items:center; gap:6px 8px; margin-left:auto}
.dg-count{min-width:3.5em; text-align:center; font-variant-numeric:tabular-nums}
.dg-tools{display:inline-flex; flex-wrap:wrap; gap:6px; margin-left:auto}
.dg-svg.dg-still, .dg-svg.dg-still *{transition:none !important; animation:none !important}
.dg-view{position:relative}
.dg-scroll{overflow-x:auto; padding:10px 0 6px} /* the top keeps the drawing's boxes clear of the enlarge button */
.dg-svg{display:block; width:100%; height:auto; margin:0 auto; max-width:calc(var(--dg-w) * 1.25); min-width:calc(var(--dg-w) * .75)} /* a little bigger on a wide page; narrow screens scroll sideways */
/* the enlarge button in the drawing's top right corner, and the enlarged view: the whole stage over the page */
.dg-zoom{position:absolute; top:6px; right:6px; z-index:1; display:grid; place-items:center; width:28px; height:28px; padding:0; border:1px solid var(--line); border-radius:8px; background:color-mix(in srgb, var(--surface) 85%, transparent); color:var(--muted); cursor:pointer}
.dg-zoom:hover{color:var(--accent); border-color:var(--accent)}
.dg-zoom:focus-visible{outline:2px solid var(--fg); outline-offset:2px}
.dg-zoom svg{width:16px; height:16px; fill:none; stroke:currentColor; stroke-width:2; stroke-linecap:round; stroke-linejoin:round}
html.dg-big-open{overflow:hidden}
.dg-stage.is-big{position:fixed; inset:0; z-index:1000; display:flex; flex-direction:column; border:0; border-radius:0}
.dg-stage.is-big:focus{outline:none}
.is-big .dg-view{flex:1; min-height:0}
.is-big .dg-scroll{position:absolute; inset:0; display:flex; padding:20px; overflow:auto}
.is-big .dg-svg{flex:none; width:100%; height:100%; margin:auto; max-width:calc(var(--dg-w) * 3); max-height:calc(var(--dg-h) * 3); min-height:calc(var(--dg-h) * .75)}
.is-big .dg-zoom{top:12px; right:20px}
.is-big .dg-panel{height:clamp(6em, 20vh, 10em); overflow:auto} /* a fixed height, so the drawing doesn't jump as the panel's text changes */
.dg-box{fill:var(--bg); stroke:var(--line-strong); stroke-width:1.5; transition:fill .15s, stroke .15s}
.dg-node{cursor:pointer; outline:none; transition:opacity .15s}
.dg-node.external .dg-box{stroke-dasharray:6 4}
.dg-label{font-size:14px; font-weight:650; fill:var(--fg)}
.dg-sub{font-size:12px; fill:var(--muted)}
.dg-node:hover .dg-box, .dg-node.lit .dg-box{stroke:var(--accent)}
.dg-node.on .dg-box{stroke:var(--accent); stroke-width:2.5; fill:var(--accent-soft)}
.dg-node:focus-visible .dg-box{stroke:var(--fg); stroke-width:3}
.dg-line{fill:none; stroke:var(--muted); stroke-width:1.5; transition:stroke .15s}
.dg-edge.dashed .dg-line{stroke-dasharray:6 5}
.dg-head{fill:var(--muted)}
.dg-edge, .dg-elabel{transition:opacity .15s}
.dg-elabel{font-size:12px; fill:var(--muted); paint-order:stroke; stroke:var(--dg-halo); stroke-width:5px; stroke-linejoin:round}
.dg-group rect{fill:color-mix(in srgb, var(--fg) 3%, transparent); stroke:var(--line-strong); stroke-dasharray:4 4}
.dg-group text{font-size:12px; font-weight:650; fill:var(--muted)}
.dg-group rect, .dg-group text{transition:stroke .15s, fill .15s}
.dg-group.lit rect{stroke:var(--accent)}
.dg-group.lit text{fill:var(--accent)}
.dg-edge.lit .dg-line{stroke:var(--accent); stroke-width:2.5}
.dg-edge.lit .dg-head{fill:var(--accent)}
.dg-elabel.lit{fill:var(--accent); font-weight:650}
.has-focus .dg-node:not(.lit), .has-focus .dg-edge:not(.lit), .has-focus .dg-elabel:not(.lit){opacity:.25}
.dg-edge.flow .dg-line{stroke-dasharray:8 6; animation:dg-flow .9s linear infinite}
.dg-edge.flow.rev .dg-line{animation-direction:reverse}
@keyframes dg-flow{to{stroke-dashoffset:-14}}
/* All steps: the step numbers on the route, and in the panel's list; a saved walkthrough's title */
.dg-mark rect{fill:var(--accent); stroke:var(--dg-halo); stroke-width:2}
.dg-mark text{font-size:11px; font-weight:700; fill:var(--bg)}
.dg-ptitle{font-size:15px; font-weight:650; fill:var(--fg)}
.dg-steps{margin:4px 0 0; padding:0; list-style:none}
.dg-steps li{display:flex; gap:10px; align-items:baseline; margin:0 0 6px}
.dg-steps li > div > p{margin:0}
.dg-stepno{flex:none; min-width:1.7em; padding:1px 6px; border:0; border-radius:999px; background:var(--accent); color:var(--bg); font:inherit; font-size:.78rem; font-weight:700; line-height:1.4; cursor:pointer}
.dg-stepno:focus-visible{outline:2px solid var(--fg); outline-offset:2px}
@media (prefers-reduced-motion:reduce){ .dg-edge.flow .dg-line{animation:none; stroke-dasharray:none} }
.dg-panel{min-height:5.5em; padding:12px 16px; border-top:1px solid var(--line)}
.dg-panel p{margin:0 0 6px}
.dg-panel-title{font-weight:650}
.dg-panel-sub{font-weight:400; color:var(--muted)}
.dg-hint{color:var(--muted)}
.dg-conn{display:flex; flex-wrap:wrap; gap:4px 16px; margin:8px 0 0; padding:0; list-style:none; font-size:.88rem; color:var(--muted)}
.dg-conn button{padding:0; border:0; background:none; color:var(--accent); text-decoration:underline; text-underline-offset:2px}
@media print{
  .dg{display:flex; flex-direction:column}
  .dg-stage{order:-2}
  .dg > figcaption{order:-1; margin:4px 0 8px} /* the caption right under the drawing, then the lists */
  .dg-bar, .dg-panel, .dg-zoom{display:none !important}
  .dg-stage{--dg-halo:var(--bg); border:0; background:none; break-inside:avoid; -webkit-print-color-adjust:exact; print-color-adjust:exact}
  .dg-scroll{overflow:visible}
  .dg-svg{min-width:0 !important}
}
```

## JS

Put it in a `<script data-doc>` near the end of `<body>`, after the nav and theme code and before a guide's fields script (which stays last). It draws every `figure.dg` on the page. A guide's **Download filled copy** saves the page with the drawing already in it, so the script removes an old drawing before making a new one.

```js
(function () {
  var NS = 'http://www.w3.org/2000/svg';
  var LABEL = 14, SUB = 12, LINE = 18, SUBLINE = 15, HGAP = 96, VGAP = 60, PAD = 32, LANE = 8;
  var meter = document.createElement('canvas').getContext('2d');

  function svg(name, attrs, parent) {
    var e = document.createElementNS(NS, name);
    Object.keys(attrs).forEach(function (k) { e.setAttribute(k, attrs[k]); });
    if (parent) parent.appendChild(e);
    return e;
  }
  function tag(name, cls, parent, text) {
    var e = document.createElement(name);
    if (cls) e.className = cls;
    if (text != null) e.textContent = text;
    if (parent) parent.appendChild(e);
    return e;
  }
  function button(cls, parent, text) { var b = tag('button', cls, parent, text); b.type = 'button'; return b; }
  function pt(x, y) { return Math.round(x * 10) / 10 + ',' + Math.round(y * 10) / 10; }
  function width(s, size, weight, family) { meter.font = weight + ' ' + size + 'px ' + family; return meter.measureText(s).width; }
  function wrap(s, max, size, weight, family) {
    var lines = [], line = '';
    s.split(/\s+/).forEach(function (w) {
      var t = line ? line + ' ' + w : w;
      if (line && width(t, size, weight, family) > max) { lines.push(line); line = w; } else line = t;
    });
    if (line) lines.push(line);
    return lines;
  }
  function copyOf(li, skip) { // a list item's content for the panel, minus its label elements
    var frag = document.createDocumentFragment();
    Array.prototype.forEach.call(li.childNodes, function (c) { if (skip.indexOf(c) < 0) frag.appendChild(c.cloneNode(true)); });
    return frag;
  }

  document.querySelectorAll('figure.dg').forEach(function (fig) {
    var old = fig.querySelector(':scope > .dg-stage');
    if (old) old.remove(); // a guide's filled copy saves the drawing: draw it afresh
    var family = getComputedStyle(fig).fontFamily;
    var nodes = {}, list = [], groups = {}, frames = [], links = [], pairs = {}, walks = [];
    function warn(s) { console.warn('Diagram ' + (fig.id || '') + ': ' + s); }

    fig.querySelectorAll(':scope > .dg-nodes > li[data-node]').forEach(function (li) {
      var at = (li.getAttribute('data-at') || '').split(',').map(Number);
      var b = li.querySelector(':scope > b, :scope > strong'), small = li.querySelector(':scope > small');
      var n = { id: li.getAttribute('data-node'), li: li, col: at[0] || 1, row: at[1] || 1, kind: li.getAttribute('data-kind') || '',
        label: (b ? b.textContent : li.getAttribute('data-node')).trim(), sub: small ? small.textContent.trim() : '', skip: [b, small], links: [] };
      nodes[n.id] = n;
      list.push(n);
    });
    if (!list.length) return;
    fig.querySelectorAll(':scope > .dg-groups > li[data-area]').forEach(function (li) {
      var p = li.getAttribute('data-area').trim().split(/\s+/).map(function (s) { return s.split(',').map(Number); });
      var g = { id: (li.getAttribute('data-group') || '').trim(), label: li.textContent.trim(), a: p[0], b: p[1] || p[0], group: true, links: [] };
      if (nodes[g.id]) warn('group "' + g.id + '" has the same name as a part, so links and steps reach the part');
      else if (g.id) groups[g.id] = g;
      frames.push(g);
    });
    function end(id) { id = (id || '').trim(); return nodes[id] || groups[id]; } // a link or a step names a part or a named group
    function span(e) { return e.group ? [Math.min(e.a[0], e.b[0]), Math.max(e.a[0], e.b[0]), Math.min(e.a[1], e.b[1]), Math.max(e.a[1], e.b[1])] : [e.col, e.col, e.row, e.row]; }
    fig.querySelectorAll(':scope > .dg-links > li[data-link]').forEach(function (li) {
      var ends = li.getAttribute('data-link').split('>'), a = end(ends[0]), b = end(ends[1]), name = '"' + li.getAttribute('data-link') + '"';
      if (!a || !b) { warn('link ' + name + ' names a part that is not listed'); return; }
      var sa = span(a), sb = span(b);
      if ((a.group || b.group) && sa[0] <= sb[1] && sb[0] <= sa[1] && sa[2] <= sb[3] && sb[2] <= sa[3]) { warn('link ' + name + ' joins a group to something inside it'); return; }
      var key = [a.id, b.id].sort().join(' '), pair = pairs[key] || (pairs[key] = []);
      if (pair.length === 2) { warn('link ' + name + ' is a third link between the same two ends'); return; }
      var l = { from: a, to: b, label: li.textContent.trim(), dir: li.getAttribute('data-dir') || 'one', dashed: li.getAttribute('data-style') === 'dashed', pair: pair };
      pair.push(l);
      links.push(l);
      a.links.push(l);
      b.links.push(l);
    });
    fig.querySelectorAll(':scope > .dg-walks > ol[data-walk]').forEach(function (ol) {
      if (ol.children.length) walks.push({ title: ol.getAttribute('data-walk'), steps: Array.prototype.slice.call(ol.children) });
    });

    // layout: every box is one size, set by the longest label, on a grid of columns and rows
    var longest = 0, textH = 0, cols = 1, rows = 1;
    list.forEach(function (n) { longest = Math.max(longest, width(n.label, LABEL, 650, family), n.sub ? width(n.sub, SUB, 400, family) : 0); });
    var boxW = Math.round(Math.min(200, Math.max(116, longest + 28)));
    list.forEach(function (n) {
      n.lines = wrap(n.label, boxW - 20, LABEL, 650, family);
      n.subLines = n.sub ? wrap(n.sub, boxW - 20, SUB, 400, family) : [];
      n.textH = n.lines.length * LINE + n.subLines.length * SUBLINE;
      textH = Math.max(textH, n.textH);
      cols = Math.max(cols, n.col);
      rows = Math.max(rows, n.row);
    });
    var boxH = Math.max(52, textH + 26);
    function left(col) { return PAD + (col - 1) * (boxW + HGAP); }
    function top(row) { return PAD + (row - 1) * (boxH + VGAP); }
    var X0 = 0, Y0 = 0, W = left(cols) + boxW + PAD, H = top(rows) + boxH + PAD; // the drawing's frame: grows to fit labels that run past it
    list.forEach(function (n) { n.x = left(n.col); n.y = top(n.row); n.cx = n.x + boxW / 2; n.cy = n.y + boxH / 2; n.w = boxW; n.hw = boxW / 2; n.hh = boxH / 2; n.gap = 4; });
    frames.forEach(function (g) {
      g.x = left(g.a[0]) - 16; g.y = top(g.a[1]) - 28; g.w = left(g.b[0]) + boxW + 16 - g.x; g.h = top(g.b[1]) + boxH + 14 - g.y;
      g.hw = g.w / 2; g.hh = g.h / 2; g.cx = g.x + g.hw; g.cy = g.y + g.hh; g.gap = 3;
    });

    var stage = tag('div', 'dg-stage');
    fig.insertBefore(stage, fig.firstElementChild);
    var state = { sel: null, hover: null, walk: null, step: 0, all: false }, stepper, prev, next, count, allBtn;
    var bar = tag('div', 'dg-bar', stage);
    if (walks.length) {
      tag('span', '', bar, 'Walk through:');
      walks.forEach(function (w) {
        w.btn = button('', bar, w.title);
        w.btn.setAttribute('aria-pressed', 'false');
        w.btn.addEventListener('click', function () { if (state.walk === w) stop(); else start(w); });
      });
      stepper = tag('span', 'dg-stepper', bar);
      stepper.hidden = true;
      prev = button('', stepper, '← Back');
      count = tag('span', 'dg-count', stepper);
      next = button('', stepper, 'Next →');
      allBtn = button('', stepper, 'All steps');
      prev.addEventListener('click', function () { go(-1); });
      next.addEventListener('click', function () { go(1); });
      allBtn.addEventListener('click', function () { state.all = !state.all; paint(); fill(); });
      button('', stepper, 'Done').addEventListener('click', function () { stop(); });
    }
    var tools = tag('span', 'dg-tools', bar); // export: the drawing as an image to paste or save
    var copyImg = button('', tools, 'Copy image'), savePng = button('', tools, 'Save PNG'), saveSvg = button('', tools, 'Save SVG');

    var cap = fig.querySelector(':scope > figcaption'), view = tag('div', 'dg-view', stage);
    var zoom = button('dg-zoom', view), zoomPath = svg('path', {}, svg('svg', { viewBox: '0 0 24 24', 'aria-hidden': 'true', focusable: 'false' }, zoom));
    var scroller = tag('div', 'dg-scroll', view);
    var root = svg('svg', { class: 'dg-svg', role: 'group', 'aria-label': cap ? cap.textContent.trim() : 'Diagram' }, scroller);
    var groupLayer = svg('g', {}, root), edgeLayer = svg('g', {}, root), nodeLayer = svg('g', {}, root), labelLayer = svg('g', {}, root);

    frames.forEach(function (g) {
      g.el = svg('g', { class: 'dg-group' }, groupLayer);
      svg('rect', { x: g.x, y: g.y, width: g.w, height: g.h, rx: 12 }, g.el);
      svg('text', { x: g.x + 12, y: g.y + 17 }, g.el).textContent = g.label;
    });

    function aim(e) { // where a line may start inside e: a part's centre, or anywhere well inside a group's frame
      var m = e.group ? Math.min(24, e.hw / 2, e.hh / 2) : 0, dx = e.group ? e.hw - m : 0, dy = e.group ? e.hh - m : 0;
      return [e.cx - dx, e.cx + dx, e.cy - dy, e.cy + dy];
    }
    function anchors(a, b) { // straight across where the two overlap (a part above a wide group), else centre to nearest point
      var A = aim(a), B = aim(b), p = [], q = [];
      [0, 2].forEach(function (i) {
        var lo = Math.max(A[i], B[i]), hi = Math.min(A[i + 1], B[i + 1]);
        if (lo <= hi) { p.push((lo + hi) / 2); q.push((lo + hi) / 2); }
        else { p.push(Math.min(Math.max((B[i] + B[i + 1]) / 2, A[i]), A[i + 1])); q.push(Math.min(Math.max((A[i] + A[i + 1]) / 2, B[i]), B[i + 1])); }
      });
      return [p, q];
    }
    function exit(e, at, ux, uy) { // where a line leaving point `at` inside e along (ux, uy) crosses e's border, plus a small gap
      var ox = at[0] - e.cx, oy = at[1] - e.cy;
      var t = Math.min(ux ? (e.hw + e.gap - ox * Math.sign(ux)) / Math.abs(ux) : Infinity, uy ? (e.hh + e.gap - oy * Math.sign(uy)) / Math.abs(uy) : Infinity);
      return [at[0] + ux * t, at[1] + uy * t];
    }
    function head(g, tip, ux, uy) {
      var bx = tip[0] - ux * 10, by = tip[1] - uy * 10;
      return svg('path', { class: 'dg-head', d: 'M' + pt(tip[0], tip[1]) + 'L' + pt(bx - uy * 5, by + ux * 5) + 'L' + pt(bx + uy * 5, by - ux * 5) + 'Z' }, g);
    }
    links.forEach(function (l) {
      var ends = anchors(l.from, l.to), P = ends[0], Q = ends[1], side = null;
      if (l.pair.length === 2) { // two links between the same ends run side by side, one lane each, LANE either side of the centre line
        var c = anchors(l.pair[0].from, l.pair[0].to), cx = c[1][0] - c[0][0], cy = c[1][1] - c[0][1], cd = Math.hypot(cx, cy) || 1, sgn = l === l.pair[0] ? -1 : 1;
        side = [-cy / cd * sgn, cx / cd * sgn];
        P = [P[0] + side[0] * LANE, P[1] + side[1] * LANE];
        Q = [Q[0] + side[0] * LANE, Q[1] + side[1] * LANE];
      }
      var dx = Q[0] - P[0], dy = Q[1] - P[1], d = Math.hypot(dx, dy) || 1, ux = dx / d, uy = dy / d;
      var p = exit(l.from, P, ux, uy), q = exit(l.to, Q, -ux, -uy);
      l.p = p; l.q = q; // where the line runs, for the step numbers of a whole route
      var s = l.dir === 'both' ? 6 : 0, e = l.dir === 'none' ? 0 : 6; // stop the line under its arrowheads
      l.g = svg('g', { class: 'dg-edge' + (l.dashed ? ' dashed' : '') }, edgeLayer);
      svg('path', { class: 'dg-line', d: 'M' + pt(p[0] + ux * s, p[1] + uy * s) + 'L' + pt(q[0] - ux * e, q[1] - uy * e) }, l.g);
      if (l.dir !== 'none') head(l.g, q, ux, uy);
      if (l.dir === 'both') head(l.g, p, -ux, -uy);
      if (l.label) { // above a level line, beside an upright one, on a slanted one: clear of the arrowheads
        var mx = (p[0] + q[0]) / 2, my = (p[1] + q[1]) / 2, level = Math.abs(uy) < 0.3, upright = Math.abs(ux) < 0.3, x = mx, y = my + 4, anchor = 'middle';
        if (!side) { x = upright ? mx + 9 : mx; y = level ? my - 8 : my + 4; anchor = upright ? 'start' : 'middle'; }
        else if (level) y = side[1] < 0 ? my - 8 : my + 16; // a lane's label sits on the lane's outer side, clear of the other lane
        else if (upright) { x = side[0] > 0 ? mx + 9 : mx - 9; anchor = side[0] > 0 ? 'start' : 'end'; }
        else { var off = Math.abs(side[0]) * (width(l.label, 12, 650, family) / 2 + 3) + Math.abs(side[1]) * 8 + 3; x = mx + side[0] * off; y = my + side[1] * off + 4; }
        l.text = svg('text', { class: 'dg-elabel', x: Math.round(x), y: Math.round(y), 'text-anchor': anchor }, labelLayer);
        l.text.textContent = l.label;
      }
    });

    // the frame: the grid plus any label that runs past it (beside a line in the outer column, say), measured as when lit
    function fit(x1, y1, x2, y2) {
      if (x1 < 3) X0 = Math.min(X0, Math.floor(x1 - 12));
      if (x2 > W - 3) W = Math.max(W, Math.ceil(x2 + 12));
      if (y1 < 3) Y0 = Math.min(Y0, Math.floor(y1 - 12));
      if (y2 > H - 3) H = Math.max(H, Math.ceil(y2 + 12));
    }
    links.forEach(function (l) {
      if (!l.text) return;
      var w = width(l.label, 12, 650, family), x = +l.text.getAttribute('x'), y = +l.text.getAttribute('y'), anchor = l.text.getAttribute('text-anchor');
      var x1 = anchor === 'start' ? x : anchor === 'end' ? x - w : x - w / 2;
      fit(x1, y - 12, x1 + w, y + 5);
    });
    frames.forEach(function (g) { fit(g.x + 12, g.y + 4, g.x + 12 + width(g.label, 12, 650, family), g.y + 22); });
    W -= X0; H -= Y0;
    root.setAttribute('viewBox', X0 + ' ' + Y0 + ' ' + W + ' ' + H);
    root.setAttribute('width', W);
    root.setAttribute('height', H);
    root.style.setProperty('--dg-w', W + 'px'); // the CSS sizes the drawing from these: up to 1.25x on the page, up to 3x enlarged
    root.style.setProperty('--dg-h', H + 'px');

    list.forEach(function (n) {
      n.g = svg('g', { class: 'dg-node' + (n.kind ? ' ' + n.kind : ''), tabindex: '0', role: 'button', 'aria-pressed': 'false',
        'aria-label': n.label + (n.sub ? ' (' + n.sub + ')' : '') }, nodeLayer);
      var x = n.x, y = n.y, rx = boxW / 2, ry = 8, h = boxH - 2 * ry;
      if (n.kind === 'store') { // a cylinder: body with its bottom curve and the back of the top, then the top's front curve
        svg('path', { class: 'dg-box', d: 'M' + pt(x, y + ry) + 'v' + h + 'a' + rx + ',' + ry + ' 0 0 0 ' + boxW + ',0v' + -h + 'a' + rx + ',' + ry + ' 0 0 0 ' + -boxW + ',0z' +
          'M' + pt(x, y + ry) + 'a' + rx + ',' + ry + ' 0 0 0 ' + boxW + ',0' }, n.g);
      } else {
        svg('rect', { class: 'dg-box', x: x, y: y, width: boxW, height: boxH, rx: n.kind === 'actor' ? boxH / 2 : 8 }, n.g);
      }
      var ty = n.cy - n.textH / 2 + (n.kind === 'store' ? ry / 2 : 0), t = svg('text', { 'text-anchor': 'middle' }, n.g);
      n.lines.forEach(function (s, i) { svg('tspan', { class: 'dg-label', x: n.cx, y: Math.round(ty + 13.5 + i * LINE) }, t).textContent = s; });
      n.subLines.forEach(function (s, i) { svg('tspan', { class: 'dg-sub', x: n.cx, y: Math.round(ty + n.lines.length * LINE + 11.5 + i * SUBLINE) }, t).textContent = s; });
    });

    var panel = tag('div', 'dg-panel', stage);
    panel.setAttribute('aria-live', 'polite');
    var hint = 'Select a part to see what it does and what it connects to' + (walks.length ? ', or walk through a scenario step by step.' : '.');

    function linkOf(a, b) { // the link declared from a to b, else the one from b to a
      var both = links.filter(function (l) { return (l.from === a && l.to === b) || (l.from === b && l.to === a); });
      return both.filter(function (l) { return l.from === a; })[0] || both[0];
    }
    function paint(still) { // still: for a saved image, nothing moving
      var litNodes = [], litEdges = [], flows = [], path = state.walk && state.all ? route(state.walk) : null;
      if (path) { litNodes = path.nodes; litEdges = path.edges; } // the whole route at once
      else if (state.walk) {
        (state.walk.steps[state.step].getAttribute('data-show') || '').split(/\s+/).forEach(function (tok) {
          var ends = tok.split('>'), a = end(ends[0]), b = end(ends[1]), l = a && b && linkOf(a, b);
          if (a) litNodes.push(a);
          if (b) litNodes.push(b);
          if (l) { litEdges.push(l); if (!still) flows.push({ l: l, rev: l.from !== a }); }
        });
      } else {
        var n = nodes[state.hover] || nodes[state.sel];
        if (n) {
          litNodes.push(n);
          n.links.forEach(function (l) { litEdges.push(l); litNodes.push(l.from === n ? l.to : l.from); });
        }
      }
      root.classList.toggle('has-focus', litNodes.length > 0);
      list.forEach(function (n) {
        var on = n.id === state.sel && !state.walk;
        n.g.classList.toggle('lit', litNodes.indexOf(n) >= 0);
        n.g.classList.toggle('on', on);
        n.g.setAttribute('aria-pressed', String(on));
      });
      frames.forEach(function (g) { g.el.classList.toggle('lit', litNodes.indexOf(g) >= 0); }); // a group a lit link ends on
      links.forEach(function (l) {
        var f = flows.filter(function (x) { return x.l === l; })[0], lit = litEdges.indexOf(l) >= 0;
        l.g.classList.toggle('lit', lit);
        l.g.classList.toggle('flow', !!f);
        l.g.classList.toggle('rev', !!f && f.rev);
        if (l.text) l.text.classList.toggle('lit', lit);
      });
      showRoute(path);
      if (still) return;
      if (state.walk) reveal(litNodes); else if (nodes[state.sel] && !state.hover) reveal([nodes[state.sel]]);
    }
    function reveal(ns) { // on a narrow screen, scroll the drawing sideways to the parts in play
      if (!ns.length || scroller.scrollWidth <= scroller.clientWidth) return;
      var k = root.getBoundingClientRect().width / W;
      var x1 = (Math.min.apply(null, ns.map(function (n) { return n.x; })) - X0) * k, x2 = (Math.max.apply(null, ns.map(function (n) { return n.x + n.w; })) - X0) * k;
      if (x1 < scroller.scrollLeft || x2 > scroller.scrollLeft + scroller.clientWidth) {
        scroller.scrollTo({ left: (x1 + x2 - scroller.clientWidth) / 2, behavior: matchMedia('(prefers-reduced-motion: reduce)').matches ? 'auto' : 'smooth' });
      }
    }
    function fill() {
      panel.textContent = '';
      var n = nodes[state.sel], w = state.walk;
      if (w) {
        var total = w.steps.length;
        if (state.all) { // every step, numbered as on the drawing; a number jumps to its step
          tag('p', 'dg-panel-title', panel, w.title + ': all ' + total + ' steps');
          var ol = tag('ol', 'dg-steps', panel);
          w.steps.forEach(function (s, i) {
            var li = tag('li', '', ol), b = button('dg-stepno', li, String(i + 1));
            b.setAttribute('aria-label', 'Go to step ' + (i + 1));
            b.addEventListener('click', function () { state.all = false; state.step = i; paint(); fill(); allBtn.focus({ preventScroll: true }); });
            tag('div', '', li).appendChild(copyOf(s, []));
          });
        } else {
          tag('p', 'dg-panel-title', panel, w.title + ': step ' + (state.step + 1) + ' of ' + total);
          tag('div', '', panel).appendChild(copyOf(w.steps[state.step], []));
        }
        count.textContent = state.all ? 'All ' + total : (state.step + 1) + ' / ' + total;
        prev.setAttribute('aria-disabled', String(state.all));
        next.setAttribute('aria-disabled', String(!state.all && state.step === total - 1));
        allBtn.setAttribute('aria-pressed', String(state.all));
      } else if (n) {
        var title = tag('p', 'dg-panel-title', panel, n.label);
        if (n.sub) tag('span', 'dg-panel-sub', title, ' · ' + n.sub);
        tag('div', '', panel).appendChild(copyOf(n.li, n.skip));
        if (n.links.length) {
          var ul = tag('ul', 'dg-conn', panel);
          n.links.forEach(function (l) {
            var other = l.from === n ? l.to : l.from;
            var li = tag('li', '', ul, (l.dir === 'both' ? '↔' : l.dir === 'none' ? '—' : l.from === n ? '→' : '←') + ' ');
            if (other.group) li.appendChild(document.createTextNode(other.label)); // a group: named, not selectable
            else button('', li, other.label).addEventListener('click', function () { select(other.id); other.g.focus({ preventScroll: true }); });
            if (l.label) li.appendChild(document.createTextNode(' · ' + l.label));
          });
        }
      } else {
        tag('p', 'dg-hint', panel, hint);
      }
    }
    function select(id) { if (state.walk) stop(true); state.sel = id; paint(); fill(); }
    function start(w) {
      state.walk = w; state.step = 0; state.sel = null; state.all = false;
      walks.forEach(function (x) { x.btn.setAttribute('aria-pressed', String(x === w)); });
      stepper.hidden = false;
      paint(); fill();
    }
    function stop(quiet) {
      var w = state.walk;
      if (!w) return;
      if (stepper.contains(document.activeElement)) w.btn.focus(); // Done is about to hide: keep focus in the bar
      state.walk = null;
      state.all = false;
      walks.forEach(function (x) { x.btn.setAttribute('aria-pressed', 'false'); });
      stepper.hidden = true;
      if (!quiet) { paint(); fill(); }
    }
    function go(d) { // the whole route comes before the first step: Back from step 1 shows it, Next from it goes to step 1
      var w = state.walk, s = state.step + d;
      if (!w) return;
      if (state.all) { if (d < 0) return; state.all = false; state.step = 0; }
      else if (s < 0) state.all = true;
      else if (s < w.steps.length) state.step = s;
      else return;
      paint(); fill();
    }

    list.forEach(function (n) {
      function toggle() { select(state.sel === n.id && !state.walk ? null : n.id); }
      n.g.addEventListener('click', toggle);
      n.g.addEventListener('keydown', function (e) { if (e.key === 'Enter' || e.key === ' ') { e.preventDefault(); toggle(); } });
      n.g.addEventListener('pointerenter', function () { state.hover = n.id; if (!state.walk) paint(); });
      n.g.addEventListener('focus', function () { if (n.g.matches(':focus-visible')) { state.hover = n.id; if (!state.walk) paint(); } });
      ['pointerleave', 'blur'].forEach(function (ev) { n.g.addEventListener(ev, function () { state.hover = null; if (!state.walk) paint(); }); });
    });
    root.addEventListener('click', function (e) { if (!e.target.closest('.dg-node') && state.sel && !state.walk) select(null); });
    fig.addEventListener('keydown', function (e) {
      if (e.key === 'Escape' && big) enlarge(false);
      else if (e.key === 'Escape' && (state.walk || state.sel)) { if (state.walk) stop(); else select(null); }
      else if (state.walk && (e.key === 'ArrowRight' || e.key === 'ArrowLeft')) { e.preventDefault(); go(e.key === 'ArrowRight' ? 1 : -1); }
    });
    window.addEventListener('beforeprint', function () { if (big) enlarge(false); stop(true); state.sel = null; state.hover = null; paint(); fill(); });

    // enlarge: the whole stage over the page, the drawing as big as the window allows (up to 3x); the button again or Esc brings it back
    var GROW = 'M14 4h6v6M20 4l-7 7M10 20H4v-6M4 20l7-7', SHRINK = 'M20 10h-6V4M14 10l7-7M4 14h6v6M10 14l-7 7', big = false;
    function enlarge(on) {
      big = on;
      stage.classList.toggle('is-big', on);
      document.documentElement.classList.toggle('dg-big-open', on);
      if (on) { // a dialog over the page; focusable, so a click on empty space keeps Esc and the arrow keys working
        stage.setAttribute('role', 'dialog');
        stage.setAttribute('aria-modal', 'true');
        stage.setAttribute('aria-label', root.getAttribute('aria-label'));
        stage.tabIndex = -1;
        zoom.focus({ preventScroll: true }); // Safari doesn't focus a clicked button: without this, Esc wouldn't reach the diagram
      } else {
        if (document.activeElement === stage) zoom.focus({ preventScroll: true });
        ['role', 'aria-modal', 'aria-label', 'tabindex'].forEach(function (a) { stage.removeAttribute(a); });
      }
      zoomPath.setAttribute('d', on ? SHRINK : GROW);
      zoom.setAttribute('aria-label', on ? 'Back to normal size' : 'Enlarge diagram');
      zoom.title = on ? 'Back to normal size (Esc)' : 'Enlarge diagram';
    }
    zoom.addEventListener('click', function () { enlarge(!big); });
    stage.addEventListener('keydown', function (e) { // Tab cycles inside the enlarged view
      if (!big || e.key !== 'Tab') return;
      var f = Array.prototype.filter.call(stage.querySelectorAll('button, a[href], [tabindex="0"]'), function (el) { return el.getClientRects().length; });
      var i = f.indexOf(document.activeElement);
      if (e.shiftKey ? i <= 0 : i === f.length - 1) { e.preventDefault(); f[e.shiftKey ? f.length - 1 : 0].focus(); }
    });
    enlarge(false);

    // a walkthrough's whole route: every part and hop it lights, numbered in step order, a reply arrowed the way it goes
    function route(w) {
      var ns = [], es = [], marks = [];
      w.steps.forEach(function (li, i) {
        var toks = (li.getAttribute('data-show') || '').split(/\s+/), hops = toks.filter(function (t) { return t.indexOf('>') > 0; }).length;
        toks.forEach(function (tok) {
          var ends = tok.split('>'), a = end(ends[0]), b = end(ends[1]), l = a && b && linkOf(a, b);
          [a, b].forEach(function (e) { if (e && ns.indexOf(e) < 0) ns.push(e); });
          if (a && !ends[1] && !hops) { // a step that only lights a part: its number on the part
            var pm = marks.filter(function (x) { return x.e === a; })[0];
            if (pm) pm.n.push(i + 1); else marks.push({ e: a, n: [i + 1] });
          }
          if (!l) return;
          if (es.indexOf(l) < 0) es.push(l);
          var m = marks.filter(function (x) { return x.l === l && x.from === a; })[0];
          if (!m) marks.push(m = { l: l, from: a, n: [] });
          if (m.n.indexOf(i + 1) < 0) m.n.push(i + 1);
        });
      });
      marks.forEach(function (m) { m.both = !!m.l && marks.some(function (x) { return x.l === m.l && x !== m; }); }); // steps go both ways along it
      return { nodes: ns, edges: es, marks: marks };
    }
    function badge(s, x, y) {
      var w = Math.max(18, width(s, 11, 700, family) + 10), g = svg('g', { class: 'dg-mark' }, labelLayer);
      svg('rect', { x: Math.round(x - w / 2), y: Math.round(y - 9), width: Math.round(w), height: 18, rx: 9 }, g);
      svg('text', { x: Math.round(x), y: Math.round(y + 4), 'text-anchor': 'middle' }, g).textContent = s;
      return g;
    }
    function mark(m) { // a step number on its hop, a little way from the end the step starts at, or on a part's top right corner
      if (m.e) return badge(m.n.join(' · '), m.e.cx + m.e.hw - 2, m.e.cy - m.e.hh + 2);
      var a = m.from === m.l.from ? m.l.p : m.l.q, b = a === m.l.p ? m.l.q : m.l.p, len = Math.hypot(b[0] - a[0], b[1] - a[1]) || 1;
      var d = Math.min(Math.max(20, len * 0.25), m.both ? len / 2 - 12 : len / 2);
      return badge(m.n.join(' · '), a[0] + (b[0] - a[0]) / len * d, a[1] + (b[1] - a[1]) / len * d);
    }
    function hit(a, b) { return a.x - 1 < b.x + b.width && b.x - 1 < a.x + a.width && a.y - 1 < b.y + b.height && b.y - 1 < a.y + a.height; }
    function nudge(l, badges, moved) { // move a hop's label away from its line until it clears the step numbers on it
      if (!l.text || !badges.length) return;
      var lx = +l.text.getAttribute('x'), ly = +l.text.getAttribute('y'), b = l.text.getBBox();
      var nx = b.x + b.width / 2 - (l.p[0] + l.q[0]) / 2, ny = b.y + b.height / 2 - (l.p[1] + l.q[1]) / 2, d = Math.hypot(nx, ny);
      if (d < 3) { nx = l.q[1] - l.p[1]; ny = l.p[0] - l.q[0]; if (ny > 0) { nx = -nx; ny = -ny; } d = Math.hypot(nx, ny) || 1; } // a label on its line: move it up
      for (var k = 1; k <= 8 && badges.some(function (g) { return hit(l.text.getBBox(), g.getBBox()); }); k++) {
        if (k === 1) moved.push([l.text, lx, ly]);
        l.text.setAttribute('x', Math.round(lx + nx / d * 3 * k));
        l.text.setAttribute('y', Math.round(ly + ny / d * 3 * k));
      }
    }
    var shown = { els: [], moved: [] };
    function showRoute(path) { // draw the numbers (and reply arrowheads) of the whole route, or take them away
      shown.els.forEach(function (e) { e.remove(); });
      shown.moved.forEach(function (r) { r[0].setAttribute('x', r[1]); r[0].setAttribute('y', r[2]); });
      shown = { els: [], moved: [] };
      if (!path) return;
      var badges = [];
      path.marks.forEach(function (m) {
        var g = mark(m);
        g.hop = m.l;
        badges.push(g);
        shown.els.push(g);
        if (!m.l) return;
        var back = m.from !== m.l.from, tip = back ? m.l.p : m.l.q, from = back ? m.l.q : m.l.p, len = Math.hypot(tip[0] - from[0], tip[1] - from[1]) || 1;
        if (back ? m.l.dir !== 'both' : m.l.dir === 'none') shown.els.push(head(m.l.g, tip, (tip[0] - from[0]) / len, (tip[1] - from[1]) / len));
      });
      path.edges.forEach(function (l) { nudge(l, badges.filter(function (g) { return g.hop === l; }), shown.moved); });
    }

    // export: a standalone copy of the drawing as the reader sees it, held still, with the page's current colours written into it:
    // plain, a selected part lit, a walkthrough's step, or its whole route numbered; a walkthrough's title goes in a strip on top
    function slug(s) { return s.toLowerCase().replace(/[^a-z0-9]+/g, '-').replace(/^-+|-+$/g, ''); }
    function fileName(ext) {
      var w = state.walk, s = w ? w.title + (state.all ? ' all steps' : ' step ' + (state.step + 1)) : nodes[state.sel] ? nodes[state.sel].label : '';
      return file + (s ? '-' + slug(s) : '') + ext;
    }
    function snapshot() {
      var hover = state.hover, w = state.walk, top = w ? 34 : 0, title = null;
      root.classList.add('dg-still'); // no transitions, so the colours read back are the final ones
      state.hover = null;
      paint(true);
      if (w) {
        title = svg('text', { class: 'dg-ptitle', x: X0 + 16, y: Y0 - 10 }, root);
        title.textContent = w.title + (state.all ? '' : ': step ' + (state.step + 1) + ' of ' + w.steps.length);
      }
      var clone = root.cloneNode(true), live = root.querySelectorAll('*'), copies = clone.querySelectorAll('*');
      var PROPS = ['fill', 'stroke', 'stroke-width', 'stroke-dasharray', 'stroke-linejoin', 'paint-order', 'opacity', 'font-family', 'font-size', 'font-weight'];
      Array.prototype.forEach.call(live, function (el, i) {
        var cs = getComputedStyle(el), c = copies[i];
        ['class', 'tabindex', 'role', 'aria-pressed', 'aria-label'].forEach(function (a) { c.removeAttribute(a); });
        c.setAttribute('style', PROPS.map(function (p) { return p + ':' + cs.getPropertyValue(p); }).join(';'));
      });
      var bg = getComputedStyle(stage).backgroundColor;
      if (title) title.remove();
      state.hover = hover;
      paint();
      getComputedStyle(root).opacity; // settle the restored state before transitions come back, so nothing fades
      root.classList.remove('dg-still');
      ['class', 'style', 'role', 'aria-label'].forEach(function (a) { clone.removeAttribute(a); });
      clone.setAttribute('xmlns', NS);
      clone.setAttribute('viewBox', X0 + ' ' + (Y0 - top) + ' ' + W + ' ' + (H + top));
      clone.setAttribute('width', W * 2); // the PNG's size; being a vector, it stays sharp at any size
      clone.setAttribute('height', (H + top) * 2);
      var css = document.createElementNS(NS, 'style'); // opened on its own in a browser: centred and fitted to the window, on its own colour
      css.textContent = 'svg:root{position:fixed; inset:0; margin:auto; max-width:100%; max-height:100%; background:' + bg + '}';
      clone.insertBefore(css, clone.firstChild);
      var back = document.createElementNS(NS, 'rect');
      back.setAttribute('x', X0); back.setAttribute('y', Y0 - top); back.setAttribute('width', W); back.setAttribute('height', H + top); back.setAttribute('fill', bg);
      clone.insertBefore(back, clone.firstChild);
      if (cap) { var t = document.createElementNS(NS, 'title'); t.textContent = cap.textContent.trim() + (w ? ' (' + w.title + ')' : ''); clone.insertBefore(t, clone.firstChild); }
      return { text: '<?xml version="1.0" encoding="UTF-8"?>\n' + new XMLSerializer().serializeToString(clone), w: W * 2, h: (H + top) * 2 };
    }
    function toPng() { // drawn at twice the size, so it stays sharp when pasted
      return new Promise(function (ok, fail) {
        var s = snapshot(), img = new Image(), url = URL.createObjectURL(new Blob([s.text], { type: 'image/svg+xml' }));
        img.onload = function () {
          var c = document.createElement('canvas');
          c.width = s.w; c.height = s.h;
          c.getContext('2d').drawImage(img, 0, 0, c.width, c.height);
          URL.revokeObjectURL(url);
          c.toBlob(function (b) { if (b) ok(b); else fail(); }, 'image/png');
        };
        img.onerror = function () { URL.revokeObjectURL(url); fail(); };
        img.src = url;
      });
    }
    var inArtifact = !!(window.claude && typeof window.claude.use === 'function'), file = fig.id || 'diagram';
    function saveAs(name, data) {
      if (inArtifact) { // the artifact frame blocks <a download>; the downloads capability asks the viewer to confirm
        return window.claude.use('downloads').then(function (dl) { if (!dl) throw { code: 'unavailable' }; return dl.save({ filename: name, data: data }); });
      }
      var a = document.createElement('a');
      a.href = URL.createObjectURL(data);
      a.download = name;
      document.body.appendChild(a);
      a.click();
      a.remove();
      setTimeout(function () { URL.revokeObjectURL(a.href); }, 1000);
      return Promise.resolve();
    }
    function flash(btn, text) {
      if (!btn.restLabel) btn.restLabel = btn.textContent;
      btn.textContent = text;
      clearTimeout(btn.flashTimer);
      btn.flashTimer = setTimeout(function () { btn.textContent = btn.restLabel; }, 2200);
    }
    function failed(btn) {
      return function (e) { flash(btn, e && e.code === 'declined' ? 'Cancelled' : e && e.code === 'rate_limited' ? 'Busy: try again' : 'Not available here'); };
    }
    savePng.addEventListener('click', function () { var name = fileName('.png'); toPng().then(function (b) { return saveAs(name, b); }).then(function () { if (inArtifact) flash(savePng, 'Saved'); }, failed(savePng)); });
    saveSvg.addEventListener('click', function () { saveAs(fileName('.svg'), new Blob([snapshot().text], { type: 'image/svg+xml' })).then(function () { if (inArtifact) flash(saveSvg, 'Saved'); }, failed(saveSvg)); });
    copyImg.hidden = !(window.ClipboardItem && navigator.clipboard && navigator.clipboard.write);
    copyImg.addEventListener('click', function () {
      navigator.clipboard.write([new ClipboardItem({ 'image/png': toPng() })]).then(function () { flash(copyImg, 'Copied'); }, function () { flash(copyImg, 'Copy failed: use Save PNG'); });
    });
    if (inArtifact) window.claude.use('downloads').then(function (dl) { if (!dl) savePng.hidden = saveSvg.hidden = true; }); // capability not declared

    paint(); fill();
    fig.classList.add('is-live');
  });
})();
```

## Notes

- **A static diagram only when asked.** If the user wants a plain picture, hand-draw an inline `<svg>` in a `<figure>` with a `<figcaption>`, `role="img"` and an `aria-label`, themed with the same CSS variables. Never an image file or a screenshot, and never Mermaid or DOT source: nothing renders it offline.
- **Markdown version.** Draw a small ASCII sketch of the same boxes and arrows in a fenced block, then the parts as a list (**label** (small): detail) and each walkthrough as a numbered list under its title.
- **One figure, one claim.** A second scenario on the same parts is a second walkthrough, not a second diagram; a different set of parts is a second diagram.
- **Check it** in the browser: hover and tab across the parts (each lights its links and neighbours); click one (the panel shows its detail and connections, and a connection's name moves to that part); press Esc; play each walkthrough to its end and back with the buttons and the arrow keys (the dash runs the way the step says); open All steps: every hop of the route lit and numbered in order, a reply arrowed the way it goes, no number on top of a label, the panel listing the steps, and a number there jumping to its step. Switch theme and accent: boxes, lines and labels follow. At a narrow width the drawing scrolls sideways inside its frame instead of widening the page, and the enlarge button covers no box. Press the enlarge button: the diagram fills the window over everything else on the page (the jump-to-section menu included), hover, click and the walkthroughs work in it, Tab stays inside it, and the button or Esc brings it back with the page scrolled where it was. Copy image and paste it somewhere; Save PNG and Save SVG and open both: the whole drawing, in the colours on screen, nothing faded with nothing selected, and the page itself unchanged afterwards (a selected part is still selected); saved during a walkthrough, the image shows that step or the whole route, still, with the walkthrough's title above it; the SVG opened in a browser sits centred and fitted in the window. Print preview shows the drawing with nothing faded, then the parts and steps as lists. No line runs through a box it doesn't connect to, and no label sits on a box or is cut off at the drawing's edge. Two links between a pair run side by side, their labels apart; a link to a group stops at its frame, and the frame lights with it. The console shows no "Diagram" warnings.
