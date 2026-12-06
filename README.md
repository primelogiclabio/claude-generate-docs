# generate-docs

A skill that generates **project documentation** and **research
documentation**, such as architecture overviews, stack and tool comparisons,
decision docs and research write-ups, plus step-by-step **guides** (how-tos,
setup steps, runbooks). You pick the formats — HTML, Markdown, PDF, a Claude
artifact, or any mix; if you don't say, Claude asks, defaulting to HTML +
Markdown. The files share one name:

- **`topic.html`**: self-contained, with inline CSS and JS and no network
  calls, so it opens offline by double-clicking. It follows your system's
  light/dark setting, with a toggle that cycles System, Light and Dark,
  swatches for picking the accent colour (remembered per doc), sections
  that open with a tinted banner and parts in the accent colour, and
  a section menu that highlights the section you're reading: a left pane on
  wide screens, a drop-down from a top bar on narrow ones. The doc's title
  heads the menu and takes you back to the top. Sections with
  several parts get nested links to each part. In a long doc the parts
  fold away outside the section you're reading, and a chevron beside each
  section that has parts shows that it does and opens them without moving
  the page.

  Commands that differ by shell come as **PowerShell**, **Command Prompt**
  and **bash** tabs. Pick one and every command on the page switches, and
  the pick is remembered; a step Command Prompt can't do shows the
  PowerShell version with a note.

  Tables light up the row and column under the pointer, with their
  header cells in the accent colour, so you can follow one option down a
  comparison; click or tap a cell to pin it. A table wider than a phone
  scrolls sideways inside its own box instead of widening the page.

  Diagrams are **interactive** unless you ask for a static one. Hover or
  click a part to light up what it talks to and read what it does, click
  its connections to move around, and play a walkthrough ("Cache miss",
  "A node fails") one hop at a time, with a moving dash showing which
  way each step goes, or see its **whole route** at once, each hop
  numbered in order. They follow the theme and accent, scroll sideways
  on a phone, and print as the drawing plus a list of the parts and
  steps. A button in the drawing's corner **enlarges** it to fill the
  window, with the walkthroughs still working; the button again or Esc
  brings it back. **Copy image**, **Save PNG** and **Save SVG** give you
  a copy of what you see (the plain drawing, one step, or a whole route
  with its title) to paste or share; the SVG stays sharp at any size and
  opens centred in a browser, like the PNG. Two parts can have a link
  each way (a send and a webhook back), a link can end on a whole group
  (a server and the parts inside it), and a long label at the edge
  widens the drawing instead of being cut off.

  Guides can have **fill-in fields** for values only you know, such as a
  version, port or host name. You type each value once, in the step that
  first needs it, and every command and paste-ready block that uses it updates.
  Every code block has a Copy button, which sends you to the right field if a
  value is missing or in the wrong format. A choice field (Docker or an
  installed package, say) shows only the matching steps. Values are remembered in your
  browser's local storage (not in the file, so they don't travel with it)
  unless you turn that off, and Reset clears them. Once you enter a value
  (or copy a command that uses it) it locks, so a later step can't change
  what earlier steps used; its Edit button unlocks it and says which steps
  use it. Passwords and keys are
  never fields.

  To pass your values to someone with their own copy of the guide (the
  same file, or the same artifact link), use **Export values**: it saves a
  small values file. They press **Import values** and choose, drop or
  paste it, and their fields fill in and are remembered in their browser,
  with an Undo. **Copy values** gives plain `name=value` pairs to paste
  into a ticket or chat, and Import accepts that too.

  To share the result itself, **Save as PDF** gives your values and chosen
  commands ready to print or attach, and **Download filled copy** makes a
  new HTML file with your values built in.

  The last line of every doc is a small stamp, such as "Generated on
  2026-12-05 with generate-docs 0.6.2", so you can tell later which
  version of the skill made it. The HTML also carries it in a `generator`
  meta tag.
- **`topic.md`**: the same content in plain Markdown, for git, a wiki or a
  chat paste, ending with the same stamp.
- **`topic.pdf`**: a print of the HTML, without the menu and buttons, for
  attaching or printing. Made with headless Edge or Chrome.
- **Claude artifact**: the same HTML published as a private claude.ai page,
  so you can share a link instead of a file (share it from the artifact's
  page on claude.ai). Theme, menu, diagrams, fields, import and copy
  buttons all work there; Save as PDF is hidden, because artifacts can't
  print, and Export values and Download filled copy ask you to confirm the
  save. Each viewer's values stay in their own browser, so export and
  import is how two people viewing one link share them. Needs the claude.ai
  artifacts connector in the session.

The skill tells Claude to:

- gather and check the real facts first, for example by reading a tool's
  LICENSE file before calling it free;
- use real tables, interactive diagrams and "what happens when…" walkthroughs;
- always end with a **References** section, including official links and any
  known lookalike domains;
- open the result in a browser before handing it over.

The full instructions are in [`SKILL.md`](SKILL.md).

## When it runs

Claude picks it up when you ask to document, write up or explain something,
or to create project documentation, research documentation, or an overview,
comparison or decision doc for a technical topic. "Write this up",
"document this" or "create an overview of X" is enough; you don't need to name
a format. It's aimed at architecture explainers, build-vs-buy comparisons and
cross-project research, not quick answers in chat.

To call it directly, type `/generate-docs` and choose it from the list, then
add the topic. When it's installed as a plugin, its full name is
`/generate-docs:generate-docs`.

## Where it saves

- **Project documentation** (about one project) goes in that project's
  `docs/` folder, which is created if needed.
- **Research documentation** (cross-project research, tool comparisons,
  build-vs-buy studies) goes in a documentation folder you name. If you
  haven't named one, Claude asks.

## Where it works

| Where | Works? | How to get it there |
| --- | --- | --- |
| Claude Code CLI, desktop Code tab, VS Code | ✔ full skill | Install from the marketplace on this computer (path 1), or sync it from your claude.ai account |
| claude.ai web, desktop Chat, Cowork, mobile | ✔ HTML and Markdown, but the browser check and saving to `docs/` are skipped; the files come back as downloads. PDF only if the sandbox has a Chromium browser | On your claude.ai account (path 2): add the `primelogiclabio/claude-tools` marketplace under **Customize › Plugins**, upload the folder as a zip, or keep it as an account skill |
| Claude Code cloud sessions (claude.ai/code) | ✔ only if it's on your claude.ai account | Path 2 |

Outside Claude Code, skills need a Pro, Max, Team or Enterprise plan, with
**Code execution and file creation** turned on in **Settings › Capabilities**.

The **Claude artifact** format is offered only in sessions that have the
claude.ai artifacts connector (its `publish_files` / `publish_version`
tools). Without it, the format question leaves that choice out.

## Install

One line installs it, in either of two places:

- **Inside a Claude Code session** (CLI or desktop Code tab, 2.1.275+), type:
  ```
  /plugin install generate-docs --marketplace primelogiclabio/claude-tools
  ```
- **From a terminal** (PowerShell, bash; CLI 2.1.292+), run:
  ```
  claude plugin install generate-docs --marketplace primelogiclabio/claude-tools
  ```

Both add the `claude-tools` marketplace first if you haven't added it yet.

The step-by-step instructions for both paths are in the
[repo README](https://github.com/primelogiclabio/claude-tools#installing). Notes specific to this skill:

- **It brings skill-buddy with it.** The plugin lists
  [skill-buddy](https://github.com/primelogiclabio/claude-skill-buddy) as a
  dependency, so installing it in Claude Code installs that mod too: a pixel
  character in a row above the prompt while the skill is running. To keep the
  skill and not see the character, turn skill-buddy's `show` option off
  (`claude plugin configure skill-buddy@claude-tools`). Used as a plain skill
  or from your claude.ai account, nothing extra is installed.
- **As a plain skill, without the plugin wrapper.** Link the folder into your
  skills directory. Put your clone's path in place of `C:\src\claude-generate-docs`:

  ```powershell
  New-Item -ItemType Junction -Path "$HOME\.claude\skills\generate-docs" -Target "C:\src\claude-generate-docs"
  ```

  Remove the link only with `cmd /c rmdir "$HOME\.claude\skills\generate-docs"`.
  Never use `Remove-Item -Recurse` on a junction.
- **Avoid loading it twice.** If this skill is already saved to your claude.ai
  account under **Customize › Skills**, it already reaches Chat, Cowork and
  mobile, and it syncs into signed-in Claude Code sessions as `generate-docs`.
  Installing the plugin as well adds a second copy, `generate-docs:generate-docs`,
  and the two then compete to answer the same requests. Keep one.
- **Renamed from `reference-doc`.** Earlier copies used that name. Remove any
  old one so it doesn't compete with this one:
  - an old `~/.claude/skills/reference-doc` junction: remove it with
    `cmd /c rmdir`;
  - an old `reference-doc@claude-tools` install: run
    `claude plugin uninstall reference-doc@claude-tools`;
  - an old `reference-doc` account skill: turn it off.
- **It needs a browser.** It has no runtime dependencies, but its check step
  expects one: the desktop app's built-in browser pane, or Claude in Chrome.
  Checking an artifact also needs you signed in to claude.ai in that browser.
- **PDF needs Edge or Chrome** on the computer, which Claude runs headless to
  print the HTML. Edge comes with Windows. Without either, Claude says so and
  gives you the HTML to print yourself.

## Developing

From this folder:

```sh
claude plugin validate .
```

It's a skill with no code, so there are no tests. To try a change, ask for a
write-up in a new session. To try the HTML snippets in an artifact, publish a
test page built from them, open it signed in to claude.ai, then delete it.

When a change reaches users, bump `version` in `.claude-plugin/plugin.json`:
the marketplace moves its pin to a new commit only when the version changes,
and it's the version every doc stamps in its footer.
If the `description` changes, update the marketplace entry in `claude-tools`
to match.

## Files

```
generate-docs/
├── .claude-plugin/plugin.json   lets this folder install as a plugin
├── SKILL.md                     the skill: frontmatter + instructions
├── guide-fields.md              starting code for fill-in fields, read only when a doc has them
├── diagrams.md                  starting code for interactive diagrams, read only when a doc has one
└── README.md                    this file
```
