---
name: jeffrey-storyboard-workbench-skill
description: Use when the user opens, reads or works in the storyboard workbench page for a video edit (分镜工作台, 分镜表, 剪辑工作台): viewing the shot timeline and cards, auditioning sound effects, following playback, leaving per-shot notes, switching between edits, or adding another edit to the workbench.
---

# Storyboard workbench: how to use it

How to operate the storyboard workbench page. It covers using the page only; building or changing the page belongs to the workbench project.

## First use: local configuration

The page lives on the user's machine. Its folder is `WORKBENCH_PATH` in the git-ignored `local.md` (template: `local.example.md`). If `local.md` is missing or still holds the placeholder, ask the user for the folder, then save it.

## Route

| Intent | Read |
|--------|------|
| Open the page, tell the user what each part does, answer how to do something in it | [usage](references/usage.md) |
| Put a new edit into the workbench, or switch between edits | [usage](references/usage.md) § Edits |
| Collect the user's per-shot opinions from the notes box | [usage](references/usage.md) § Notes |
| Cases | [examples/case-index.md](examples/case-index.md) |

## Always-on

- Open the page by its `index.html` in the browser; no server or install is needed.
- Name every page element by what the user sees (timeline, shot card, sound button), never by file or code name.
- Report what the page cannot do yet plainly; it only shows and takes notes today.

## Layers

| Layer | Path |
|-------|------|
| 1 Index | this file |
| 2 Content | `references/` |
| 3 Cases | `examples/` |
