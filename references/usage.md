# Using the storyboard workbench

| When | Read |
|------|------|
| Opening or explaining the page | § Layout |
| Playing, jumping, auditioning sound | § Controls |
| Collecting the user's opinions | § Notes |
| Several edits, a new edit | § Edits |
| User asks for something the page lacks | § Not yet |

## Layout

Use the visible layout to explain the page. The page itself does not scroll as a whole:

- **Top bar:** the title, an edit-selection dropdown, and the "follow playback" switch.
- **Timeline:** fixed below the top bar, with five tracks: picture (one block per shot, with picture-in-picture shots in a second colour), cards (on-screen text cards), sound (one circle per effect), cuts (red marks for shortened pauses or removed takes), and subtitles. A white line marks the current time.
- **Left column:** fixed in place; contains the video player and a small panel for auditioning each kind of sound.
- **Right column:** the only scrolling area. Each shot has a horizontal card containing frame stills, screen content, subtitle, sound buttons, intent, and a notes box, in that order.

## Controls

Use these controls to navigate or audition:

- Click the timeline to jump to that time, or click a shot block to jump to that shot.
- Click a sound-track circle or a card's sound button to hear the effect. Audition volume is raised; in the final video, sounds sit below the voice.
- Click a card's frame still to jump to that moment.
- Hover over a red cut mark to see what was cut and why; click it to jump just before the cut.
- During playback, the current shot's card is highlighted. The list scrolls only if that card is not fully visible. Untick "follow playback" to scroll freely.

## Notes

Collect feedback from the notes box on each shot card. The browser saves text automatically on that machine and in that browser only. The "copy all notes" button at the end of the list copies all shot notes as one text, with one line per shot, for the user to paste into the conversation. Treat each pasted line as feedback for its shot.

## Edits

One workbench can hold many edits. Each edit has a folder under `edits/`, and the dropdown lists registered edits for switching.

To add an edit, follow the format in that folder's own readme: provide a data file, the rendered video, and frame stills, then register the edit in the list file. Keep footage and frames local rather than committing them.

## Not yet

Today the page shows an edit and takes notes. The workbench's roadmap lists changing cards, timing or sounds inside the page, live preview, rendering from the page, sign-in, and sign-in-based sharing as planned stages. Describe them as planned, and make changes through the edit's data file or the video pipeline.
