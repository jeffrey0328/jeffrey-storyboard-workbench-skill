# Using the storyboard workbench

| When | Read |
|------|------|
| Opening or explaining the page | § Layout |
| Playing, jumping, auditioning sound | § Controls |
| Collecting the user's opinions | § Notes |
| Several edits, a new edit | § Edits |
| User asks for something the page lacks | § Not yet |

## Layout

The page does not scroll as a whole.

- **Top bar:** the title, a dropdown listing the edits, and a switch "follow playback".
- **Timeline** (fixed under the top bar), five tracks: picture (one block per shot, picture-in-picture shots in a second colour), cards (on-screen text cards), sound (a circle per sound effect), cuts (red marks where a pause was shortened or a take was removed), subtitles. A white line marks the current time.
- **Left column** (fixed): the video player and a small panel to audition each kind of sound.
- **Right column:** the only part that scrolls. One horizontal card per shot: frame stills, then screen content, subtitle, sound buttons, intent, and a notes box.

## Controls

- Click anywhere on the timeline to jump the video there. Click a shot block to jump to that shot.
- Click a circle on the sound track, or a sound button on a card, to hear that sound. The audition level is raised; in the final video the sounds sit below the voice.
- Click a frame still on a card to jump the video to that moment.
- Hover a red cut mark to read what was cut and why; click it to jump just before it.
- While the video plays the card of the current shot is highlighted. The list scrolls only when that card is not fully visible. Untick "follow playback" to scroll freely.

## Notes

Each shot card has a notes box. Text is saved automatically in the browser being used, so it stays on that machine and browser only. The "copy all notes" button at the end of the list puts every shot's note on the clipboard as one text, one line per shot, for the user to paste into the conversation. When the user pastes it, treat each line as that shot's feedback.

## Edits

One workbench holds many edits; each is a folder under the workbench's `edits/` folder, and the dropdown lists the registered ones. To add one, follow the format in that folder's own readme: a data file, the rendered video, and the frame stills, then register it in the list file. Footage and frames stay local and are not committed.

## Not yet

Today the page shows an edit and takes notes. Changing cards, timing or sounds inside the page, live preview, rendering from the page, sign-in, and sign-in-based sharing are planned stages in the workbench's roadmap file; say so instead of promising them, and make such changes in the edit's data file or the video pipeline.
