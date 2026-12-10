---
name: oases-export
description: Export from Oases - download one file, several elements, or a whole Oasis as a zip. Use when the user says export, download, back up, "get my files out", "send me everything in this Oasis", or wants a copy of their content outside Oases. Not for reading content in the conversation (use oases-recall).
---

# Export

Oases prepares the files and returns a download link. The link works for one hour.

## Workflow

1. **Clarify the scope.** One element, a selection, or a whole Oasis with its sub-Oases. Find the ids with `search`, `list_my_oases` or `get_oasis`.
2. **Call `export`** with `oasisId` or `elementIds`.
3. **Still preparing.** If `status` is `preparing`, tell the user, then call `export` again with only the `exportId` until it is `ready`. Do not start a second export: an account can prepare three at a time.
4. **Hand over.** Give every link in `downloads` with its file name and size, and say when they expire.
5. **Report what was left out.** List `skipped` with the reason.

## What is in a zip

| Element | Becomes |
|---|---|
| Photo, video, PDF, Word, Excel, PowerPoint | The original file |
| Note, list | A `.md` file |
| Link, YouTube, Instagram, page, place | A `.url` file that opens in the browser |
| Sub-Oasis | A folder |

`OASES.md` at the root lists every element with its title, type, file name, caption, date and author.

## Rules

- One photo, video, PDF or document needs no zip: anyone who can read it gets a direct link.
- Anything else goes through a zip, even a single note or link. To read a note, use `get_element` instead.
- Images inside a note are copied into an `_images` folder next to the note, and the note points to them. Images and files hosted outside Oases stay as links or are skipped.
- A zip is for admins of the Oasis. If the tool refuses, say that only an admin can export it; do not work around it by exporting elements one by one.
- Above 1 GB the export comes as several zips. Give all the links, in order.
- The link gives access to the files to anyone who has it, for one hour. Tell the user before they forward it.
- Export is free and has no effect on the Oasis: nothing is moved or deleted.

## Never

- Never claim a download succeeded: you hand over a link, the user downloads.
- Never paste the content of the files in the conversation instead of the link, unless asked.
