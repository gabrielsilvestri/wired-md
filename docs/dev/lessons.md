# lessons

histórico inteiro em ARQUIVO/2026/licoes/Projetos pessoais/wired-md/docs/dev/lessons.md

Traps of the code itself live in `CLAUDE.md` (Traps, Packaging). This file keeps the rules that change how the next piece gets built.

## Product decisions

- Before copying a pattern from another app, look at the visual reference and test it against the real flow ("open every file in the folder"). Sliding panes were adopted from their looks and died on first contact.
- Take a feature from what this product is for, never from a competitor's list. The README carries an antifeatures list next to the roadmap.
- Orientation wins over minimalism: a breadcrumb shows where on disk the folder lives and tells folder segments from the file name at a glance.
- A parser default is a decision: check what the owner of the editor actually writes (`$` is money here) before accepting it.
- When a program becomes a choice (codex, gemini, any command), audit every step only the old one understood.
- A promise in the README is verified on the thing it promises: the watcher had been checked for the tree, and an open note still kept the old text.

## Tests

- No fixed sleep: poll the condition with a ceiling (`until()` in the driver, two animation frames for rAF driven UI). A fixed sleep goes red in a loaded machine and green alone.
- Assert the superset (what must be there) and derive positions from the rendered list. The user's folder has files the check does not know.
- Never assert that something is empty or absent as a placeholder: the next feature breaks it. Assert what the section holds.
- A check names the document it wants in front, and closes every note it opened. `forget()` closes one pane per key, and a leftover puts a deleted folder back at the tree root.
- "Nothing happened" needs a counter exposed by the app: unchanged text cannot tell "no reload" from "reloaded with the same text".
- A test that writes a file on every run dirties the working tree: screenshots stay opt in behind `WIRED_SHOTS=1`, and a fixture check writes the original bytes back.
- Contrast right after a theme switch can catch a color mid transition: read until two consecutive measurements agree. `getComputedStyle` returns a `color-mix()` as `color(srgb r g b)`, not `rgb()`.
- The contrast gate measures theme tokens, not what a vendor element computes: check the computed color of the element, and photograph the same note in several themes side by side.

## State and async

- Closing a tab that is not on screen never changes which tab is on screen.
- A mark on a tab ("dirty because the file went away") needs the way back defined for every exit. Remember the text when the mark went on and compare against it.
- A periodic writer chains its passes, and whoever needs it settled waits on the chain. Stop the writer before closing, and restart it if the close is cancelled.
- A plain `git status` writes `.git/index.lock`: read only git calls run with `GIT_OPTIONAL_LOCKS=0`.
- Chromium rewrites the argv it hands to `second-instance`: only a single `--switch=value` token survives, which is why the CLI payload is one base64 blob.

## Style

- Vditor writes inline `padding` on its own elements. `!important` is only for beating an inline style; anywhere else it is cargo cult.
- Tuning theme inks to a target ratio by moving only lightness keeps the saturation (cream became mustard): look at every new palette in a screenshot.

## Release

- Build the installer with the tree quiet, never in the background of other work: asar packing reads sizes and contents at different moments. Then smoke the build before trusting it.
