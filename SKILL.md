---
name: jeffrey-storyboard-workbench-skill
description: Use when the user opens, reads or works in the storyboard workbench page for a video edit (分镜工作台, 分镜表, 剪辑工作台): viewing the shot timeline and cards, auditioning sound effects, following playback, leaving per-shot notes, switching between edits, or adding another edit to the workbench.
---

# Storyboard workbench

Use the storyboard workbench page. Building or changing the page itself belongs to the workbench project.

## First use: local configuration

The page lives on the user's machine. Find its folder in `WORKBENCH_PATH` in the git-ignored `local.md`; `local.example.md` is the template. If `local.md` is missing or still contains the placeholder, ask the user for the folder and save it.

## Route

| Intent | Read |
|--------|------|
| Open or explain the page, its controls, or its current limitations | [usage](references/usage.md) |
| Put a new edit into the workbench, or switch between edits | [usage](references/usage.md) § Edits |
| Collect the user's per-shot opinions from the notes box | [usage](references/usage.md) § Notes |
| Cases | [examples/case-index.md](examples/case-index.md) |

## Always-on

- Open the page's `index.html` in a browser; it needs no server or installation.
- Refer to page elements by the names the user sees, such as timeline, shot card, and sound button.
- State the page's current limits plainly: today it shows an edit and takes notes.

When editing a tracked file or cited heading, read [the association record](references/cross-reference.md) first and update it if its references change.

For app-specific instructions, read `<agent>-spec.md` in this folder on the current agent's base branch if it exists.

## Layers

| Layer | Path |
|-------|------|
| 1 Index | this file |
| 2 Content | `references/` |
| 3 Cases | `examples/` |
