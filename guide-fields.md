# Fill-in fields: starting point

Read this when a doc gets fill-in fields (see "Guides and fill-in fields" in [SKILL.md](SKILL.md) for when and why). It's a tested starting point: copy the pieces, adapt the colors to the page's own variables, keep the behavior.

## Markup

The values bar goes once, in the header: the remember/reset control, export and import for passing values between copies of the doc, and three ways to share the filled-in result. The import panel goes right after it.

```html
<div class="values-bar">
  <label><input type="checkbox" id="values-remember" checked> Remember my values on this device</label>
  <button type="button" id="values-reset">Reset values</button>
  <button type="button" id="values-export">Export values</button>
  <button type="button" id="values-import" aria-expanded="false" aria-controls="values-import-panel">Import values</button>
  <button type="button" id="values-copy">Copy values</button>
  <button type="button" id="values-download">Download filled copy</button>
  <button type="button" id="values-pdf">Save as PDF</button>
</div>
<div class="values-import" id="values-import-panel" hidden>
  <p>Load values someone shared from this doc: choose or drop their values file, or paste what they sent you (the file's text, or a <b>Copy values</b> list) and press Import. Each value you import replaces yours; fields it leaves out keep what you have.</p>
  <input type="file" id="values-import-file" accept=".json,.txt,application/json,text/plain" aria-label="Values file">
  <textarea id="values-import-text" rows="4" spellcheck="false" autocomplete="off" placeholder="…or paste the values here" aria-label="Values to import"></textarea>
  <div class="values-import-actions">
    <button type="button" id="values-import-apply">Import</button>
    <button type="button" id="values-import-undo" hidden>Undo import</button>
    <button type="button" id="values-import-close">Close</button>
    <span id="values-import-msg" role="status"></span>
  </div>
</div>
```

- **Export values** saves a small file (`<name>-values.json`) holding the values filled in so far, keyed by field. Send it to a colleague who has their own copy of the doc (the same file, or the same artifact link).
- **Import values** opens the panel: the colleague chooses or drops that file, or pastes its text or a **Copy values** list, and the values fill their fields. Each imported value replaces theirs, fields the import leaves out keep their value, and **Undo import** puts back what they had. Once imported, the values are remembered in their browser like any they typed (unless they've turned remembering off). A choice is matched by its option's value or text; a value meant for a field this doc doesn't have, or an option it doesn't offer, is skipped and counted in the message.
- **Copy values** copies the values as `name=value` pairs, one per line, keyed by each field's `data-field` name (a choice gives its option's value), under a `# ` line with the doc's title: ready for a ticket, chat, email or a `.env`-style file, and it imports too. An empty field gives `name=` with nothing after it. Each code and output block keeps its own Copy button for pasting commands.
- **Download filled copy** saves a new `.html` file (`<name>-filled.html`) with the values built in as the fields' defaults. Whoever opens it sees the values, can still edit them, and Reset returns to them. It keeps its own storage, so it never mixes with the original's saved values.
- **Save as PDF** opens the browser's print dialog (choose "Save as PDF" as the printer). The print shows the reader's values in every command, only the variants they chose, and a table of their values; inputs, nav and buttons are hidden.

The same page works as a published Claude artifact, where the frame refuses printing and direct downloads: the script hides **Save as PDF** there, and **Export values** and **Download filled copy** go through the artifact's `downloads` capability (the viewer confirms each save). Declare that capability when publishing (see SKILL.md); if it's missing, those two buttons hide themselves and **Copy values** plus **Import values** still pass values along. Choosing, dropping and pasting a file all work inside an artifact, so Import needs no capability.

**Values lock once they're entered**, so a guide can be followed with confidence: a value that earlier steps used can't change by accident later on. A field locks when the reader leaves it with a good value (or picks a choice), when a value is imported, and when a Copy button copies a block that uses it (along with the choice that picked that block). A locked value stays in its box, bold and in the accent colour like its uses in the commands, with "· locked" after its label, and clicking its token later in the guide brings the reader to it without opening it. Its **Edit** button unlocks it and says which steps use the value, so the reader knows what to redo; leaving the field locks it again. A field that has a good value but isn't locked yet shows a **Lock** button. **Reset values** unlocks everything, Import leaves locked values alone (and says how many it kept), Undo import restores the locks as they were, and a **Download filled copy** opens with the same values locked. The script adds the buttons; the field markup needs nothing extra.

A print-only table of the values goes right after the header, one row per field, with a token in each value cell (a choice field's token shows the chosen option's text, and its row has class `choice`):

```html
<table class="print-only values-table">
  <caption>Values used in this copy</caption>
  <tr><th scope="row">Valkey version</th><td><span class="fv" data-field="valkey-version"></span></td></tr>
  <tr class="choice"><th scope="row">How you run Valkey</th><td><span class="fv" data-field="install"></span></td></tr>
</table>
```

A text field goes inline, in the step where its value is first needed. `data-field` is the value's name; it's also what an empty token shows (`<valkey-version>`) and what the Markdown file uses as the placeholder. The hint is shown only when the entry doesn't match `pattern`.

```html
<div class="field">
  <label for="f-valkey-version">Valkey version</label>
  <input id="f-valkey-version" data-field="valkey-version" placeholder="8.1.1" pattern="\d+\.\d+\.\d+"
         autocomplete="off" spellcheck="false" aria-describedby="f-valkey-version-hint">
  <p class="field-hint" id="f-valkey-version-hint" hidden>Use the full version, like 8.1.1.</p>
</div>
```

A choice field sits before the first step it affects. Mark the likeliest option `selected`; Reset returns to it. It's for an option the reader picks (install method, package manager, cloud provider), never for their shell: commands that differ by shell use shell tabs (see SKILL.md).

```html
<div class="field">
  <label for="f-install">How you run Valkey</label>
  <select id="f-install" data-field="install" autocomplete="off">
    <option value="docker" selected>Docker</option>
    <option value="package">Installed package</option>
  </select>
</div>
```

Every later use of a value is a token, in prose or inside code:

```html
<pre><code>docker run -d --name valkey -p <span class="fv" data-field="valkey-port"></span>:6379 valkey/valkey:<span class="fv" data-field="valkey-version"></span></code></pre>
```

A block that only applies to some choices gets `data-when="field=value"` (several values: `data-when="install=package,source"`) and a `data-label` naming the variant. Put it on a block element: a `<pre>`, `<p>`, `<div>` or `<li>`. On screen only the chosen variant shows; a blank print (nothing filled in, such as the PDF the skill generates) shows every variant under its label.

```html
<pre data-when="install=docker" data-label="Docker"><code>docker restart valkey</code></pre>
<pre data-when="install=package" data-label="Installed package"><code>sudo systemctl restart valkey</code></pre>
```

An output block assembles values into paste-ready text:

```html
<figure class="output">
  <figcaption>Send to the team</figcaption>
  <pre><code>Host: <span class="fv" data-field="host"></span>
Valkey <span class="fv" data-field="valkey-version"></span> on port <span class="fv" data-field="valkey-port"></span></code></pre>
</figure>
```

Every `<pre>` inside `<main>` gets a Copy button from the script; don't add buttons by hand.

## CSS

Uses `--warn` and `--warn-soft` for missing or malformed values and `--accent-soft` for the field background; define them in both themes if the page doesn't have them.

```css
[hidden]{display:none !important}
.values-bar{display:flex; flex-wrap:wrap; align-items:center; gap:8px 16px; margin:14px 0 0; font-size:.85rem; color:var(--muted)}
.values-bar label{display:inline-flex; align-items:center; gap:6px; cursor:pointer}
.values-bar button{font:inherit; padding:3px 12px; border-radius:999px; border:1px solid var(--line-strong); background:var(--surface); color:var(--fg); cursor:pointer}
.values-bar button[aria-expanded="true"]{border-color:var(--accent); color:var(--accent)}
.values-import{max-width:72ch; margin:12px 0 0; padding:12px 14px; border:1px solid var(--line-strong); border-radius:10px; background:var(--surface); font-size:.88rem}
.values-import.drop{border-color:var(--accent); box-shadow:0 0 0 3px var(--accent-soft)}
.values-import p{margin:0 0 10px; color:var(--muted)}
.values-import input[type="file"]{font:inherit; max-width:100%; color:var(--muted)}
.values-import textarea{display:block; box-sizing:border-box; width:100%; margin:10px 0; padding:8px 10px; font-family:var(--f-mono); font-size:.85rem; border:1px solid var(--line-strong); border-radius:6px; background:var(--bg); color:var(--fg); resize:vertical}
.values-import button, .values-import input[type="file"]::file-selector-button{font:inherit; padding:3px 12px; margin-right:8px; border-radius:999px; border:1px solid var(--line-strong); background:var(--bg); color:var(--fg); cursor:pointer}
.values-import-actions{display:flex; flex-wrap:wrap; align-items:center; gap:8px 0}
#values-import-msg{color:var(--fg)}
.field{display:flex; flex-wrap:wrap; align-items:center; gap:6px 12px; max-width:72ch; margin:12px 0 16px; padding:10px 14px; border-radius:10px; background:var(--accent-soft); transition:box-shadow .2s}
.field label{font-weight:650; min-width:16ch} /* lines the inputs up when labels differ in length */
.field input, .field select{font:inherit; font-family:var(--f-mono); font-size:.9rem; flex:1 1 16ch; min-width:0; max-width:36ch; padding:5px 10px; border:1px solid var(--line-strong); border-radius:6px; background:var(--surface); color:var(--fg)}
.field input[aria-invalid="true"]{border-color:var(--warn)}
.field-hint{flex-basis:100%; margin:0; font-size:.85rem; color:var(--warn)}
.field.attention{box-shadow:0 0 0 3px var(--accent)}
.lock-btn{font:inherit; font-size:.8rem; padding:3px 12px; border-radius:999px; border:1px solid var(--line-strong); background:var(--surface); color:var(--fg); cursor:pointer}
/* a locked value keeps its box, bold and in the accent colour like its uses in the commands, but can't be typed into */
.field.locked input, .field.locked select{border-color:var(--accent); background:var(--surface); color:var(--accent); -webkit-text-fill-color:var(--accent); font-weight:700; opacity:1; cursor:default; appearance:none}
.field.locked label::after{content:" · locked"; font-weight:400; font-size:.85rem; color:var(--muted)}
.lock-note{flex-basis:100%; margin:0; font-size:.85rem; color:var(--muted)}
.fv{font-family:var(--f-mono); color:var(--accent); background:var(--accent-soft); border-radius:3px; padding:0 2px; cursor:pointer}
.fv.empty, .fv.invalid{color:var(--warn); background:var(--warn-soft)}
.fv.invalid{text-decoration:underline wavy}
.code{position:relative}
.code pre{padding-right:96px}
.copy-btn{position:absolute; top:8px; right:8px; max-width:calc(100% - 16px); font:inherit; font-size:.78rem; padding:3px 10px; border-radius:999px; border:1px solid var(--line-strong); background:var(--surface); color:var(--fg); cursor:pointer}
@media (max-width:640px){ .code pre{padding-right:16px; padding-top:44px} } /* phones: the button sits above the first line instead of covering it */
.output{margin:16px 0 20px}
.output figcaption{margin:0 0 6px; font-weight:650; color:var(--fg)}
.values-table caption{text-align:left; font-weight:650; margin:0 0 6px}
@media screen{ .print-only{display:none !important} }
@media print{
  .values-bar, .values-import, .field, .copy-btn{display:none !important}
  .code pre{padding:12px 16px}
  .fv{background:none; padding:0; color:inherit}
  html:not(.filled) .values-table tr.choice{display:none} /* a blank print shows every variant, so no choice to report */
  .fv.empty{color:inherit; font-style:italic}
  /* blank print (nothing filled in): every variant, each under its label */
  html:not(.filled) [data-when]{display:block !important}
  html:not(.filled) li[data-when]{display:list-item !important}
  html:not(.filled) [data-when][data-label]::before{content:attr(data-label); display:block; margin:0 0 4px; font-weight:650; font-size:.85rem}
}
```

This goes alongside the page's general `@media print` block from SKILL.md (which hides the nav and theme button).

## JS

Values are saved in the browser's `localStorage`, never written into the HTML file: they stay on that browser on that device, and someone you send the file or the artifact link to sees empty fields (that's what **Export values** / **Import values** and **Download filled copy** are for). Set `NAME` to the doc's file name without extension: it's the storage key, the downloaded files' name, and the `doc` an exported values file names. Chrome and Edge give every `file://` page the same storage, so without a unique key two guides would share values.

**Make this the last `<script>` in `<body>`**, after the nav and theme-button code: its first line records the page's HTML for **Download filled copy**, and only what the browser has read so far gets recorded, so a script placed after it would be missing from the copy. (What the nav and theme scripts have already changed by then, the current-section mark, the theme button's label and the pressed accent swatch, is recomputed when the copy opens.)

**Mark every one of the doc's own `<script>` tags `data-doc`** (`<script data-doc>`), including the theme script in `<head>`. The filled copy keeps only marked scripts, because a Claude artifact frame injects its own runtime scripts, with session data, into the page; an unmarked doc script would be dropped from the copy.

```js
(function () {
  var SOURCE = '<!DOCTYPE html>\n' + document.documentElement.outerHTML; // first line of the last script: every script is read, none of this one's changes made yet
  var NAME = 'valkey-postgres-guide';
  var filledStamp = document.documentElement.getAttribute('data-filled'); // set in downloaded filled copies
  var STORE = NAME + (filledStamp ? '-filled-' + filledStamp : '');      // each filled copy keeps its own storage
  var inArtifact = !!(window.claude && typeof window.claude.use === 'function'); // published as a Claude artifact
  var fields = {}, touched = {};
  document.querySelectorAll('input[data-field], select[data-field]').forEach(function (el) { fields[el.getAttribute('data-field')] = el; });
  var remember = document.getElementById('values-remember');
  var reset = document.getElementById('values-reset');

  function load(key) { try { return localStorage.getItem(STORE + '-' + key); } catch (e) { return null; } }
  function store(key, val) {
    try { if (val === null) localStorage.removeItem(STORE + '-' + key); else localStorage.setItem(STORE + '-' + key, val); } catch (e) {}
  }
  function value(name) { return fields[name] ? fields[name].value.trim() : ''; }
  function shown(name) { // what a token displays: a choice field shows its option's text
    var el = fields[name];
    return el && el.tagName === 'SELECT' ? el.options[el.selectedIndex].text : value(name);
  }
  function valid(name) { return !fields[name] || !fields[name].validity.patternMismatch; }
  function label(name) {
    var l = fields[name] && document.querySelector('label[for="' + fields[name].id + '"]');
    return l ? l.textContent.trim() : name;
  }

  // locking: a value locks once it's entered, imported, or used in a copied command, so a later step can't change
  // what earlier steps already used; Edit unlocks it and says which steps use it
  var locked = {};
  function setLock(name, on) {
    var el = fields[name], box = el.closest('.field'), btn = box && box.querySelector('.lock-btn');
    locked[name] = !!on;
    if (el.tagName === 'SELECT') el.disabled = !!on; else el.readOnly = !!on;
    if (box) box.classList.toggle('locked', !!on);
    if (btn) {
      btn.textContent = on ? 'Edit' : 'Lock';
      btn.setAttribute('aria-label', (on ? 'Unlock ' : 'Lock ') + label(name));
    }
    var note = document.getElementById(el.id + '-lock-note');
    if (note && on) note.hidden = true;
  }
  function usedIn(name) { // the headings of the steps whose blocks use this value
    var heads = Array.prototype.slice.call(document.querySelectorAll('main h2, main h3')), seen = [];
    document.querySelectorAll('main .fv[data-field="' + CSS.escape(name) + '"]').forEach(function (t) {
      var h = heads.filter(function (x) { return x.compareDocumentPosition(t) & Node.DOCUMENT_POSITION_FOLLOWING; }).pop();
      if (h && seen.indexOf(h.textContent.trim()) < 0) seen.push(h.textContent.trim());
    });
    return 'Changing this changes ' + (seen.length ? 'what these steps use: ' + seen.join(', ') : 'every block that uses it') + '. Redo any you have already run.';
  }
  Object.keys(fields).forEach(function (name) {
    var el = fields[name], box = el.closest('.field');
    if (!box) return;
    var btn = document.createElement('button'), note = document.createElement('p');
    btn.type = 'button';
    btn.className = 'lock-btn';
    note.className = 'lock-note';
    note.id = el.id + '-lock-note';
    note.hidden = true;
    el.parentNode.insertBefore(btn, el.nextSibling);
    box.appendChild(note);
    btn.addEventListener('mousedown', function (e) { e.preventDefault(); }); // keep focus in the field, so leaving it doesn't lock it first
    btn.addEventListener('click', function () {
      if (locked[name]) {
        setLock(name, false);
        note.textContent = usedIn(name);
        note.hidden = false;
        el.focus();
      } else if (value(name) && valid(name)) {
        setLock(name, true);
      }
      render(); save();
    });
  });

  // wrap every code block with a Copy button; data-when/data-label on the <pre> move to the wrapper so the button hides with it
  document.querySelectorAll('main pre').forEach(function (pre) {
    var wrap = document.createElement('div');
    wrap.className = 'code';
    ['data-when', 'data-label'].forEach(function (a) {
      if (pre.hasAttribute(a)) { wrap.setAttribute(a, pre.getAttribute(a)); pre.removeAttribute(a); }
    });
    pre.parentNode.insertBefore(wrap, pre);
    wrap.appendChild(pre);
    var btn = document.createElement('button');
    btn.type = 'button';
    btn.className = 'copy-btn';
    btn.textContent = 'Copy';
    wrap.appendChild(btn);
    btn.addEventListener('click', function () {
      var bad = Array.prototype.map.call(pre.querySelectorAll('.fv'), function (t) { return t.getAttribute('data-field'); })
        .filter(function (n) { return !value(n) || !valid(n); })[0];
      if (bad) { touched[bad] = true; render(); flash(btn, 'Fill in ' + label(bad) + ' first'); goTo(bad); return; }
      copyText(pre.textContent.replace(/\n$/, '')).then(function () {
        flash(btn, 'Copied');
        // the reader is about to run this: lock the values it uses, and the choice that picked this variant
        var when = wrap.getAttribute('data-when'), used = Array.prototype.map.call(pre.querySelectorAll('.fv'), function (t) { return t.getAttribute('data-field'); });
        if (when) used.push(when.split('=')[0]);
        used.forEach(function (n) { if (fields[n]) setLock(n, true); });
        render(); save();
      }, function () { flash(btn, 'Copy failed: select the text'); });
    });
  });

  function render() {
    document.querySelectorAll('.fv').forEach(function (t) {
      var name = t.getAttribute('data-field'), v = value(name);
      t.textContent = v ? shown(name) : '<' + name + '>';
      t.classList.toggle('empty', !v);
      t.classList.toggle('invalid', !!v && !valid(name));
    });
    document.querySelectorAll('[data-when]').forEach(function (el) {
      var rule = el.getAttribute('data-when').split('=');
      el.hidden = rule[1].split(',').indexOf(value(rule[0])) === -1;
    });
    Object.keys(fields).forEach(function (name) {
      var bad = touched[name] && !!value(name) && !valid(name);
      var hint = document.getElementById(fields[name].id + '-hint');
      fields[name].setAttribute('aria-invalid', String(bad));
      if (hint) hint.hidden = !bad;
      var lockBtn = fields[name].closest('.field') && fields[name].closest('.field').querySelector('.lock-btn');
      if (lockBtn) lockBtn.hidden = !locked[name] && !(value(name) && valid(name)); // nothing to lock until there's a good value
    });
  }
  function save() {
    if (!remember.checked) return;
    var vals = {};
    Object.keys(fields).forEach(function (name) { vals[name] = fields[name].value; });
    store('values', JSON.stringify(vals));
    store('locks', JSON.stringify(Object.keys(fields).filter(function (name) { return locked[name]; })));
  }
  function goTo(name) {
    var el = fields[name];
    if (!el) return;
    var box = el.closest('.field') || el, lockBtn = box.querySelector && box.querySelector('.lock-btn');
    el.scrollIntoView({ block: 'center' });
    (locked[name] && lockBtn ? lockBtn : el).focus({ preventScroll: true }); // a locked choice can't take focus: its Edit button does
    box.classList.add('attention');
    setTimeout(function () { box.classList.remove('attention'); }, 1600);
  }
  function flash(btn, text) {
    if (!btn.restLabel) btn.restLabel = btn.textContent;
    btn.textContent = text;
    clearTimeout(btn.flashTimer);
    btn.flashTimer = setTimeout(function () { btn.textContent = btn.restLabel; }, 2200);
  }
  function valuesText() { // one name=value line per field (a choice gives its option's value), under the doc's title as a # comment
    return ['# ' + document.title].concat(Object.keys(fields).map(function (name) { return name + '=' + value(name); })).join('\n');
  }
  function downloadFilled() {
    // the untouched page, with the current values written in as the fields' defaults
    var doc = new DOMParser().parseFromString(SOURCE, 'text/html');
    Object.keys(fields).forEach(function (name) {
      var el = doc.getElementById(fields[name].id);
      if (el.tagName === 'SELECT') Array.prototype.forEach.call(el.options, function (o) { o.toggleAttribute('selected', o.value === fields[name].value); });
      else el.setAttribute('value', fields[name].value);
      el.toggleAttribute('data-locked', !!locked[name]); // the copy opens with the same values locked
    });
    // keep only the doc's own scripts: an artifact frame injects its runtime (with session data) into <head>
    doc.querySelectorAll('script:not([data-doc])').forEach(function (s) { s.remove(); });
    doc.documentElement.removeAttribute('data-theme');
    doc.documentElement.setAttribute('data-filled', String(Date.now()));
    return saveFile(NAME + '-filled.html', '<!DOCTYPE html>\n' + doc.documentElement.outerHTML, 'text/html');
  }
  function saveFile(file, data, type) {
    if (inArtifact) { // the artifact frame blocks <a download>; the downloads capability asks the viewer to confirm
      return window.claude.use('downloads').then(function (dl) {
        if (!dl) throw { code: 'unavailable' };
        return dl.save({ filename: file, data: data });
      });
    }
    var a = document.createElement('a');
    a.href = URL.createObjectURL(new Blob([data], { type: type }));
    a.download = file;
    document.body.appendChild(a);
    a.click();
    a.remove();
    setTimeout(function () { URL.revokeObjectURL(a.href); }, 1000);
    return Promise.resolve();
  }
  function onSaved(btn) { return function () { if (inArtifact) flash(btn, 'Saved'); }; }
  function onNotSaved(btn) {
    return function (e) {
      if (e && e.code === 'declined') flash(btn, 'Cancelled');
      else if (e && e.code === 'rate_limited') flash(btn, 'Busy: try again');
      else flash(btn, 'Download not available here');
    };
  }

  // export and import: a values file (or a Copy values list) carries the values to someone else's copy of the doc
  var FORMAT = 'generate-docs/values';
  function exportText() {
    var vals = {};
    Object.keys(fields).forEach(function (name) { if (value(name)) vals[name] = value(name); });
    return JSON.stringify({ format: FORMAT, version: 1, doc: NAME, title: document.title, exported: new Date().toISOString(), values: vals }, null, 2) + '\n';
  }
  function parseValues(text) { // → { values: { field: text }, from: the other doc's title when the file came from a different doc }
    var data = null, out = {};
    try { data = JSON.parse(text); } catch (e) {}
    if (data && typeof data === 'object') {
      var vals = data.values && typeof data.values === 'object' ? data.values : data;
      Object.keys(vals).forEach(function (k) { if (typeof vals[k] === 'string' || typeof vals[k] === 'number') out[k] = String(vals[k]); });
      return { values: out, from: data.format === FORMAT && data.doc && data.doc !== NAME ? String(data.title || data.doc) : '' };
    }
    // a Copy values list: name=value lines; a field's label works in place of its name, and "Label: value" too
    var keys = [];
    Object.keys(fields).forEach(function (name) { keys.push([name.toLowerCase(), name], [label(name).toLowerCase(), name]); });
    text.split(/\r?\n/).forEach(function (line) {
      line = line.trim();
      var low = line.toLowerCase(), best = null;
      keys.forEach(function (k) {
        var sep = low.indexOf(k[0]) === 0 && low.slice(k[0].length).match(/^\s*[=:]/); // the longest key wins
        if (sep && (!best || k[0].length > best.len)) best = { name: k[1], len: k[0].length, at: k[0].length + sep[0].length };
      });
      if (best) out[best.name] = line.slice(best.at);
    });
    return { values: out, from: '' };
  }
  var lastImport = null; // the values and locks before the last import, for Undo
  function importValues(text) {
    var parsed = parseValues(text.slice(0, 200000)), took = 0, skipped = 0, kept = 0, before = {};
    Object.keys(fields).forEach(function (name) { before[name] = { value: fields[name].value, locked: !!locked[name] }; });
    Object.keys(parsed.values).forEach(function (name) {
      var el = fields[name], v = parsed.values[name].trim();
      if (!v || v === '(not filled in)') return;
      if (!el || v.length > 2000) { skipped++; return; }
      if (el.tagName === 'SELECT') {
        var opt = Array.prototype.filter.call(el.options, function (o) { return o.value === v || o.text.trim().toLowerCase() === v.toLowerCase(); })[0];
        if (!opt) { skipped++; return; }
        v = opt.value;
      }
      if (locked[name]) { if (el.value !== v) kept++; return; } // a locked value stays: steps may already use it
      el.value = v; // always the field's value, never markup: tokens show it with textContent
      touched[name] = true;
      if (valid(name)) setLock(name, true); // imported counts as entered
      took++;
    });
    if (took) { lastImport = before; render(); save(); }
    return { took: took, skipped: skipped, kept: kept, from: parsed.from };
  }
  function copyText(text) {
    // the clipboard API can be refused (a Claude artifact frame refuses it); fall back to the older copy command
    if (navigator.clipboard && window.isSecureContext) return navigator.clipboard.writeText(text).catch(function () { return legacyCopy(text); });
    return legacyCopy(text);
  }
  function legacyCopy(text) {
    return new Promise(function (ok, fail) {
      var ta = document.createElement('textarea');
      ta.value = text;
      ta.setAttribute('readonly', '');
      ta.style.position = 'fixed';
      ta.style.opacity = '0';
      document.body.appendChild(ta);
      ta.select();
      var done = false;
      try { done = document.execCommand('copy'); } catch (e) {}
      document.body.removeChild(ta);
      if (done) ok(); else fail();
    });
  }

  Object.keys(fields).forEach(function (name) {
    fields[name].addEventListener('input', function () { render(); save(); });
    fields[name].addEventListener('change', function () { // the reader has entered it: lock it, if it's a good value
      touched[name] = true;
      if (value(name) && valid(name)) setLock(name, true);
      render(); save();
    });
  });
  document.addEventListener('click', function (e) {
    var t = e.target.closest('.fv');
    if (t) goTo(t.getAttribute('data-field'));
  });
  remember.addEventListener('change', function () {
    store('remember', remember.checked ? 'on' : 'off');
    if (remember.checked) save(); else { store('values', null); store('locks', null); }
  });
  reset.addEventListener('click', function () {
    // back to the page's defaults: empty in the original, the built-in values in a filled copy
    Object.keys(fields).forEach(function (name) {
      var el = fields[name];
      if (el.tagName === 'SELECT') {
        var def = Array.prototype.filter.call(el.options, function (o) { return o.defaultSelected; })[0] || el.options[0];
        el.value = def.value;
      } else {
        el.value = el.defaultValue;
      }
      setLock(name, el.hasAttribute('data-locked')); // unlocked, or as a filled copy came
    });
    touched = {};
    store('values', null);
    store('locks', null);
    lastImport = null; // nothing left to undo
    undoBtn.hidden = true;
    render();
  });

  var printFilled = false, pdfBtn = document.getElementById('values-pdf'), dlBtn = document.getElementById('values-download');
  var exportBtn = document.getElementById('values-export');
  pdfBtn.addEventListener('click', function () { printFilled = true; window.print(); });
  if (inArtifact) {
    pdfBtn.hidden = true; // the artifact frame ignores window.print
    window.claude.use('downloads').then(function (dl) { if (!dl) dlBtn.hidden = exportBtn.hidden = true; }); // capability not declared or not available here
  }
  // a print with values shows only the chosen variants; a blank one (Ctrl+P on an empty guide, headless PDF) shows them all
  window.addEventListener('beforeprint', function () {
    var any = Object.keys(fields).some(function (n) { return fields[n].tagName !== 'SELECT' && value(n); });
    document.documentElement.classList.toggle('filled', printFilled || any);
    printFilled = false;
  });
  dlBtn.addEventListener('click', function () { downloadFilled().then(onSaved(dlBtn), onNotSaved(dlBtn)); });
  exportBtn.addEventListener('click', function () { saveFile(NAME + '-values.json', exportText(), 'application/json').then(onSaved(exportBtn), onNotSaved(exportBtn)); });
  var copyBtn = document.getElementById('values-copy');
  copyBtn.addEventListener('click', function () {
    copyText(valuesText()).then(function () { flash(copyBtn, 'Copied'); }, function () { flash(copyBtn, 'Copy failed'); });
  });

  var importBtn = document.getElementById('values-import'), importPanel = document.getElementById('values-import-panel');
  var importFile = document.getElementById('values-import-file'), importText = document.getElementById('values-import-text');
  var importMsg = document.getElementById('values-import-msg'), undoBtn = document.getElementById('values-import-undo');
  function openImport(open) {
    importPanel.hidden = !open;
    importBtn.setAttribute('aria-expanded', String(open));
    if (open) importText.focus(); else importBtn.focus();
  }
  function report(r) {
    var msg = r.took ? 'Imported ' + r.took + (r.took === 1 ? ' value' : ' values') + (r.from ? ' from “' + r.from + '”' : '') + '.'
      : r.kept ? 'Nothing imported.' : 'Nothing imported: none of these values fit this doc’s fields.';
    if (r.took && r.skipped) msg += ' ' + r.skipped + (r.skipped === 1 ? ' value doesn’t' : ' values don’t') + ' fit a field here.';
    if (r.kept) msg += ' ' + r.kept + (r.kept === 1 ? ' locked value was' : ' locked values were') + ' kept: press Edit on a field to change it.';
    if (r.took && !remember.checked) msg += ' Remembering is off, so they last until you close the page.';
    importMsg.textContent = msg;
    if (r.took) { undoBtn.hidden = false; importText.value = ''; }
  }
  function readFile(file) {
    if (!file) return;
    if (file.size > 1000000) { importMsg.textContent = 'That file is too big to be a values file.'; return; }
    file.text().then(function (t) { report(importValues(t)); }, function () { importMsg.textContent = 'Couldn’t read that file.'; });
  }
  importBtn.addEventListener('click', function () { openImport(importPanel.hidden); });
  document.getElementById('values-import-close').addEventListener('click', function () { openImport(false); });
  importPanel.addEventListener('keydown', function (e) { if (e.key === 'Escape') openImport(false); });
  document.getElementById('values-import-apply').addEventListener('click', function () {
    if (!importText.value.trim()) { importMsg.textContent = 'Paste the values first, or choose a file.'; importText.focus(); return; }
    report(importValues(importText.value));
  });
  importFile.addEventListener('change', function () { readFile(importFile.files[0]); importFile.value = ''; });
  importPanel.addEventListener('dragover', function (e) { e.preventDefault(); importPanel.classList.add('drop'); });
  importPanel.addEventListener('dragleave', function () { importPanel.classList.remove('drop'); });
  importPanel.addEventListener('drop', function (e) { e.preventDefault(); importPanel.classList.remove('drop'); readFile(e.dataTransfer.files[0]); });
  undoBtn.addEventListener('click', function () {
    if (!lastImport) return;
    Object.keys(lastImport).forEach(function (name) { fields[name].value = lastImport[name].value; setLock(name, lastImport[name].locked); });
    lastImport = null;
    render(); save();
    document.getElementById('values-import-apply').focus();
    undoBtn.hidden = true;
    importMsg.textContent = 'Import undone: your earlier values are back.';
  });

  Object.keys(fields).forEach(function (name) { if (value(name)) touched[name] = true; }); // built-in values in a filled copy

  remember.checked = load('remember') !== 'off';
  if (remember.checked) {
    var saved = {};
    try { saved = JSON.parse(load('values') || '{}'); } catch (e) {}
    Object.keys(saved).forEach(function (name) {
      var el = fields[name];
      if (!el || (el.tagName === 'SELECT' && !Array.prototype.some.call(el.options, function (o) { return o.value === saved[name]; }))) return;
      el.value = saved[name];
      if (saved[name]) touched[name] = true;
    });
  }
  // locks: as saved, else as the page came (a filled copy carries the sender's locks)
  var savedLocks = null;
  if (remember.checked) { try { savedLocks = JSON.parse(load('locks')); } catch (e) {} }
  Object.keys(fields).forEach(function (name) {
    var on = Array.isArray(savedLocks) ? savedLocks.indexOf(name) >= 0 : fields[name].hasAttribute('data-locked');
    setLock(name, on && !!value(name));
  });
  render();
})();
```

## Notes

- **One input per value.** Two inputs with the same `data-field` would fight; later uses are always tokens.
- **Don't put a field inside a `data-when` block** unless the value is only used in that variant; otherwise clicking a token can't reach a hidden field.
- **`pattern` matches the whole entry** (the browser anchors it) and modern browsers compile it with the `v` flag, so escape `-` inside a character class (`[A-Z0-9\-]`). Check each pattern against its own placeholder example.
- **The filled copy and the values file never contain secrets**, because fields never hold them (see SKILL.md). They do contain everything else the reader typed, such as host names, as does the PDF.
- **Imported values are only ever field values.** The script sets them with `.value` and the tokens show them with `textContent`, so a values file can't add markup or script to the page. Keep it that way if you adapt the code.
- **A values file is keyed by `data-field`**, so renaming a field in a later version of the doc means older files skip that value (the message counts it). A **Copy values** list is matched by field name, or by label; `Label: value` lines from docs made before 0.5.1 still import.
- **`autocomplete="off"`** on every field stops the browser restoring values on reload by itself, which would defeat the remember switch.
- **The script needs `main` to wrap the doc body** (as the page layout already does) so the copy buttons stay off the nav and header.
