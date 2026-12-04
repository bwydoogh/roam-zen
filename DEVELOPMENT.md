# Development

Roam Zen is a Roam Depot-ready extension. The public `README.md` is written for
Roam Depot users; this file contains local development, test, and release notes.

## Files

- `extension.js`: the whole runtime. No build step — this is the shipped artifact.
- `tools/test-logic.mjs`: browser-free checks for the editor parser and the alias
  finder.
- `tools/purge-cdn.mjs`: purges jsDelivr's cache for the `@main` URL Roam loads.
- `dev-server.mjs`: dependency-free local server with CORS headers.

There is no bundler and there are no dependencies. Roam Depot publishes only
`extension.js` and `extension.css` from a repo, so everything lives in one file
rather than in sibling modules that would resolve locally and 404 in production.

## Commands

```sh
npm run check       # syntax check + logic checks
npm run test        # logic checks only
npm run dev         # serve extension.js on http://localhost:8787 with CORS
npm run deploy-dev  # git push + purge jsDelivr's cache for @main
git diff --check    # required pre-commit whitespace check
```

`npm run check` is the gate. It does not touch the DOM: the rendered-view CSS,
the decorations (TODO labels, alias tails, callout labels), and the editor
mirror all require verification in Roam.

## Local test in Roam

### Preferred: load from GitHub through jsDelivr

In Roam Depot development mode choose `Load extension from URL`:

```text
https://cdn.jsdelivr.net/gh/bwydoogh/roam-zen@main/extension.js
```

The loop per change:

```sh
npm run check
git commit -am "..."
npm run deploy-dev
```

Then `View → Reload` in Roam (⌘R). Roam caches an already-imported module for
the session, so a reload is always needed; `View → Force Reload` bypasses
Electron's HTTP cache. A pinned commit can be tested with `@COMMIT_SHA` instead
of `@main`; that URL never needs purging.

### Alternatives

The folder picker (Roam asks again after every app reload), or `npm run dev` and
`Load extension from URL` with `http://localhost:8787/extension.js`.

### Testing without your own graph

Roam's public help graph (`https://roamresearch.com/#/app/help`) accepts edits
locally without saving them, and has blocks for every markup type Roam Zen
handles: callouts on the `Callouts` page, quotes, aliases and TODOs elsewhere.
Use `roamAlphaAPI.data.q` to find a block and `ui.mainWindow.openBlock` to open
its parent.

## Manual test checklist

The parser and the alias finder are covered by `npm run test`. Everything below
is browser-only and must be walked through every release, with a monospace and a
proportional font. For each item, click into the block and back out: the text
must not move.

1. **Markers.** `**bold**`, `__italic__`, `^^highlight^^`, `~~strike~~` and
   `` `code` `` show their markers dimmed without focus.
2. **Page refs.** `[[page]]` keeps its brackets, dimmed. `#[[two words]]` shows
   as `[[#two words]]` with dimmed brackets, and the text after it doesn't
   move. A one-word `#[[tag]]` still jumps.
3. **TODO and DONE.** The checkbox sits where `{{` is, followed by a dimmed
   `[[TODO]]`; ticking it switches the label to DONE. In a proportional font the
   checkbox shrinks to fit `{{` and its tick still fits. The older `{{TODO}}`
   and `{{DONE}}` show the word without brackets; a block mixing both forms
   pairs each label with its own form, and a click after either lands on the
   character clicked.
4. **Aliases.** `[text](url)`, `[text]([[Page]])` and `[text](((uid)))` show their
   full source dimmed. A block with an image `![](url)` next to an alias still
   pairs the right destination with each link.
5. **Attributes.** `Name:: value` shows a dimmed second colon.
6. **Quotes.** `> text` keeps its box, the box stays clear of the bullet, and the
   first character sits where it does in the editor. In `> one` / `> two` /
   `> three` (one block, several lines) every line's text keeps its place; only
   the first line shows a dimmed `>`. A quote whose later lines don't all start
   with `> ` keeps Roam's own layout there. (A click on a later line can put
   the caret two characters early per line above it: Roam's own bug.)
7. **Callouts.** `[[>]] [[!TIP]] Title` plus a body line: the icon sits where
   `[[>]]` is, the title and body don't move. Try a foldable `[[!TIP]]-` and an
   unknown type.
8. **Editor.** While editing, bold, highlight, strikethrough, code, links,
   aliases, attribute names, quotes and callouts are styled with fully visible markers,
   and the caret stays on its character while typing, also after autocomplete
   (`[[`, `((`) and hotkeys (⌘B, ⌘I).
9. **Caret on click.** Click a word after the checkbox of a TODO and a DONE,
   after bold text, after a page ref, after an alias with a long URL, in a
   callout's title and on a later line of a wrapped block: the caret lands on the
   character you clicked.
10. **Width check.** In a proportional font (Roam's default Inter), bold in the
    editor and the rendered view is drawn with an outline, `body` has
    `roam-zen--neutralBold`, bold doesn't shift, and italic stays upright in
    the editor. In a monospace font with a same-width bold, `body` loses
    `roam-zen--neutralBold` and both views show real bold. Turning
    **Width-neutral bold** off brings back the real bold everywhere.
11. **Block refs.** A `((ref))` to a block with bold, a TODO or a callout shows
    no extra markers inside the reference.
12. **Settings.** Turn each of the four groups off and on without reloading; its
    effect disappears and comes back. Change **Marker opacity**: unfocused
    blocks follow it, and on **Hidden** their markers leave blank space while
    TODO and DONE stay dimmed. The editor shows every marker in full whatever
    the setting.
13. **Themes.** Light and dark Roam themes: markers, quote and callout boxes are
    readable, in the rendered view and in the editor.
14. **Right sidebar and linked references.** Repeat items 1, 3 and 8 there.
15. **Reload.** Reload the extension in developer mode (`ctrl-d ctrl-r`) twice:
    there is one `#roam-zen-style` and one `#roam-zen-portal`, and no doubled
    TODO or callout labels.
16. **Teardown.** Disable the extension: no `#roam-zen-style` or
    `#roam-zen-portal`, no `roam-zen` classes on `body`, no
    `.roam-zen-mirror-host`, `.roam-zen-todo` or `.roam-zen-callout` elements, no
    `data-roam-zen-tail` or `data-roam-zen-quote` attributes, no
    `--roam-zen-quote-indent` inline properties, and Roam's own rendering is
    back.

## Release checklist

1. `npm run check`.
2. `git diff --check`.
3. Walk the manual test checklist in Roam Depot development mode.
4. Test via `Load extension from URL` against a fixed jsDelivr commit URL.
5. Update `CHANGELOG.md`.
6. Commit and push the final release state.
7. Use the final commit hash in the Roam Depot metadata file.

Roam Depot metadata:

```json
{
  "name": "Roam Zen",
  "short_description": "Keeps the text of a block from jumping when you click into it.",
  "author": "Benny Wydooghe",
  "tags": ["editing", "markdown", "formatting"],
  "source_url": "https://github.com/bwydoogh/roam-zen",
  "source_repo": "https://github.com/bwydoogh/roam-zen.git",
  "source_commit": "FINAL_COMMIT_SHA",
  "stripe_account": "acct_1TzsHJQdGIF0T8Wk"
}
```

Submit that metadata as `extensions/bwydoogh/roam-zen.json` in a pull request to
`Roam-Research/roam-depot`.
