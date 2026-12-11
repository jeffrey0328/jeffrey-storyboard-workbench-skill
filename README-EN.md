# jeffrey-storyboard-workbench-skill

[中文](README.md)

Teaches an agent how to use the storyboard workbench page: opening it, reading the timeline and shot cards, auditioning sound effects, collecting the user's notes per shot, and adding edits to the workbench. It covers usage only, not building the page itself.

## Install

Install through the current agent by sending it this prompt:

```
Install the skill "jeffrey-storyboard-workbench-skill" into the agent app you are currently running in.
Repo: https://github.com/jeffrey0328/jeffrey-storyboard-workbench-skill.git
Steps:
1. First read and follow this agent app's current skill spec (install directory, frontmatter, how skills are attached, project pointers, human-page requirements). Do not edit files until that spec is read. Do not apply another agent product's paths or fields from memory.
2. Following that spec, clone this repo into this agent app's default skills path, using the folder name "jeffrey-storyboard-workbench-skill".
3. Then change only the parts of this skill that must bind to the current agent, following that spec. Do not read through the process prose in references/ or examples/.
```

After installing, copy `local.example.md` to `local.md` and fill in the folder that holds the storyboard workbench.

## Features

- Explains each part of the page: the five timeline tracks on top, the video and sound audition panel on the left, the horizontal shot cards on the right.
- Tells the user how to jump, how to audition a sound and how to make the cards follow playback.
- Collects the user's opinion per shot: reads the page's notes boxes or the notes the user pastes with "copy all notes".
- Explains how to keep several edits in the workbench and switch between them.
- States plainly what the page cannot do yet.

## How to use

Loaded automatically by description: when the user mentions the storyboard workbench, a storyboard table, or wants to look at, change or annotate a video edit's storyboard, the agent loads it; no `@` is needed.

| You say | What happens |
|---------|--------------|
| "Open the storyboard workbench" | The agent opens the page from your configured folder and walks you through it |
| "What is this red mark?" / "How do I audition a sound?" | The agent explains from how the page actually looks |
| "My notes are in the page" | The agent reads the notes you pasted and treats each line as feedback for that shot |
| "Add another edit" | The agent creates an edit folder in the workbench's format and registers it |

## Common changes

| What to change | Say to the agent |
|----------------|------------------|
| The page gained a feature and the guide must follow | "The workbench gained X; add how to use it to the skill" |
| The workbench moved | "The workbench moved to a new folder; update the local configuration" |
| More trigger phrases | "Also load the workbench skill when I say X" |
