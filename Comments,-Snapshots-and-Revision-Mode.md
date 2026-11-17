# Comments, Snapshots and Revision Mode

## Comments and margin notes

1. Select some text.
2. Press **Ctrl+Alt+M** (or right-click > **Add Comment**).
3. Type the note on the card that appears in the margin.

The commented text is shaded and the card sits level with its line. Cards can be **resolved** (the tick) or deleted. Comments follow their text as you edit. **Edit > List All Comments** puts every open comment in Find Results. **View > Comments** hides or shows the margin.

AI tools also write their notes as comments: see [[AI Tools]].

## Snapshots

A snapshot is a saved copy of one chapter, for before a big revision.

- **Take one:** **Ctrl+Alt+S**, or **Take snapshot** in the chapter's Properties. Give it a name if you like.
- **Compare:** shows a word-by-word diff of the snapshot against the current text, changed paragraphs only.
- **Restore:** puts the snapshot's text back. The current text is snapshotted first, and Ctrl+Z undoes the restore.

Snapshots are stored under `Snapshots/` in the project folder.

## Revision mode (track changes)

1. In the chapter's Properties, under **Revision mode**, choose **Start tracking changes**. To track against an older version instead, press the track-changes button on a snapshot.
2. Edit. Inserted text is shaded green; deleted text stays visible, struck through in red, without being part of the chapter.
3. Right-click a change to **Accept** it (it stays and stops being shown) or **Reject** it (the old text comes back).

**Accept all**, **Reject all** and **Next** are in Properties. Tracking survives restarts: the baseline is kept in `Revisions/` in the project folder.

## Which to use

| You want to | Use |
|---|---|
| Leave yourself a note on a passage | A comment |
| Keep a copy before rewriting a chapter | A snapshot |
| See exactly what you changed, and undo parts of it | Revision mode |
| Keep the whole project's history | Git: see [[Saving, Recovery and Git]] |
