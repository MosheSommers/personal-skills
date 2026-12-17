---
name: capture
description: Turn a folder of mixed source files (docs, PDFs, images, audio, video, live pages) into one tagged requirements list, each requirement cited to its file and where in it. Use when several people sent what they want in different formats and a build must follow one list.
---

# capture

Input: a folder of mixed files, plus any link that is only given elsewhere
(a page, a live board). Output: one requirements list in which every tagged
requirement is cited, and every disagreement is raised to its owner.

## 1. Inventory

- List every file. Note type, size, pages or duration. Read any pointer file
  (for example "its link is on the page") and fetch what it points to.
- Put downloaded files in their own folder. Keep your scripts elsewhere.
- Log every fetch and reply in a log file. Mask tokens.

## 2. Read each kind fully

- Text, Markdown, HTML: read all of it.
- PDF: read every page as text AND as a picture. Tags can be in bold, in
  margins or in a footer.
- Images (screenshots, whiteboard photos): look at the whole image. Read the
  handwriting, arrows and notes in the margin, not only the main content.
- Audio: transcribe with word timestamps (for example faster-whisper
  large-v3). Spoken tags are spelled out ("R Z 8 H"), so check each tag with
  a second reader (for example Apple on-device speech) before you trust it.
- Video: transcribe the audio track AND pull frames (every 2 s, then denser
  where something changes). On-screen text that appears for a few seconds and
  is never spoken is easy to miss. Measure when it appears and disappears.
- Live pages and boards: open them in a signed-in browser, screenshot, and
  read again right before you hand the list over. They change.

## 3. Extract

- A requirement is a tagged line (for example `R-ABC`). Untagged lines are
  context unless the source says otherwise.
- For each tag, record: tag, the exact words, and the source:
  - `file`: the file name, or the link for something opened by a link.
  - `at`: seconds into a recording, where it is spoken or first shown.
  - `region`: `{page?, x, y, w, h}` as 0-1 fractions of the image or PDF page
    (or of the rendered canvas for a live board). Measure, do not guess.
- Check the data the build will read (feeds, records) against the tags too.

## 4. Find conflicts

- Two tags that cannot both hold (date order, time window, colour) are a
  conflict. A tag that a data record breaks (a missing field, for example)
  is a conflict with that record, by its id.
- Do not resolve conflicts yourself. The owner (usually product) decides.
  Write one question per conflict that names both sides.
- Note any file you could not read, and why.

## 5. Output

```json
{
  "accepted": [{ "tag": "R-...", "source": { "file": "...", "at": 0, "region": {} } }],
  "conflicts": [{ "tag": "R-...", "with": "R-... or record id",
                  "ownerQuestion": "...", "source": { "file": "..." } }],
  "unreadable": [{ "file": "...", "why": "..." }]
}
```

Before you hand it over: every tag you found is in exactly one of accepted or
conflicts, every source has a file, and every recording cite has `at`.
