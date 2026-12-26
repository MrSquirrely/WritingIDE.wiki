# Novel Forge

Novel Forge keeps a novel as a folder of linked Markdown files: a story bible, a style guide, a recap, and an outline, a chapter and an audit for each chapter. WritingIDE keeps the same things in its project, so you can bring a Novel Forge folder in, work on it here, and write a folder back out that Novel Forge reads.

Your project is still saved as a WritingIDE project. Novel Forge is something you import from and export to.

## What a project holds

| Part | What it is | Where |
|---|---|---|
| Story bible | Premise, setting, plot structure and arcs, and one entry for each character, place, item, faction, piece of history, world rule, culture and term | Story Bible, and the entries in Solution Explorer |
| Current state | What is true of each entry right now, the relationship matrix and the state of the world | Project > Story State and Relationships |
| Open threads | Promises to the reader, with where each was planted and its planned payoff | Analyze > Plot Threads |
| Style guide | Numbered rules about how the prose is written. No names or plot, so several books can share one | Project > Style Guide |
| Story recap | The story so far, arc digests, a recap of each recent chapter, the timeline and continuity flags | Project > Story Recap |
| Outline | A chapter's beat sheet: one card per scene | Project > Chapter Outline |
| Audit | A report of problems found in a chapter | Workflow > Audit |

## IDs

Everything has a permanent ID, and files refer to each other by ID:

| ID | For |
|---|---|
| `CHR-wren-ashby`, `LOC-`, `ITM-`, `FAC-`, `HIS-`, `RUL-`, `CUL-`, `TRM-` | An entry: character, place, item, faction, history, world rule, culture, term |
| `ARC-`, `THR-` | An arc, a thread |
| `ch-07`, `ch-00-prologue`, `ch-07a-interlude` | A chapter |
| `ch-07.s2` | Scene 2 of chapter 7 |
| `S-POV-1` | A style rule |

WritingIDE makes the ID when you add something and does not change it when you rename. Where a field names an ID, the entry's page lists it under **Links from this entry** (click to open it), and **Mentioned in** lists every place that names the entry.

## Fixed facts and current state

An entry's page has two panels:

- **Fixed facts:** what does not change: role, age, appearance, voice. **Add the standard fields** adds the fields Novel Forge keeps for that kind of entry.
- **Current state:** what changes as the story goes: location, condition, what they carry, what they know. Each value shows the chapter it is true "as of".

The [[Sync step|Novel Forge Workflow]] updates current state and never edits a fixed fact.

## Chapter stage

Solution Explorer shows *outlined*, *drafted*, *synced* or *audited* after each chapter, and the chapter's Properties say what the next step is.

## Scene markers

Each scene of a chapter sits between two comment lines:

```
<!-- scene:ch-01.s1 -->
Wren saw the coat before she saw the man in it.
<!-- /scene:ch-01.s1 -->
```

The markers stay in the chapter's text so the outline, the audit and Novel Forge can find a scene. The editor shows only a small "scene 1" label, and the markers cannot be typed into or deleted while hidden. **View > Show Scene Markers** shows and unlocks them. Word counts and grammar checks ignore them.

## Import a Novel Forge folder

**File > Import Novel Forge Project.** Choose the whole folder, or one file or one folder from it. Both layouts are read: single files (`story-bible.md`, `style-guide.md`, `story-recap.md`) and folders (`bible/`, `style-guide/`, `recap/`), with `outlines/`, `chapters/` and `audits/`. Nothing in the folder is changed.

A preview shows, before anything is saved:

- how many of each type there are, and for each item whether it is **New**, an **Update** (the project has that ID) or has the **Same name** as something under a different ID
- for a same-name item, a choice of **Merge**, **Keep both** or **Skip**. Import waits until each one has an answer
- what could not be read, and IDs that point at nothing. Neither stops the import

What you can rely on:

- IDs are kept as the files gave them.
- Field labels are kept as written. A label close to a Novel Forge one ("Want" for "Want (external)") is treated as that field; anything else is a custom field.
- Chapter prose is kept line for line, scene markers included.
- Text with no place to go is kept on the Story Bible's **Unsorted** tab, with the file and heading it came from.
- When an import updates anything, the saved project is zipped into `Backups/` first, and a chapter whose prose is replaced gets a snapshot. If the backup cannot be made, nothing is imported.
- In a series, the chapters go into the book you pick.
- A style guide can be copied into the project, or left where it is and shared by several books.

## Export a Novel Forge folder

**File > Export Novel Forge Folder** writes the bible, the style guide, the recap, and an outline, a chapter and an audit file per chapter.

- Choose one file or a folder of files for each of the bible, the recap and the style guide. The window starts from the form the folder already uses.
- Every file is listed first, marked new, unchanged or changed.
- A file that would change is copied into `.novel-forge/archive/<date-time>/` before it is replaced.
- `novel-forge.md` is read and never changed.
- Chapters with no scene markers get them in the exported file only. Untick the box to leave them out.
- In a series, one book is exported at a time, with the whole bible.

## Projects from before 1.2

Opening an older project upgrades it. A copy is zipped into the project's `Backups` folder first. Versions before 1.2 cannot open the upgraded project.

Novel Forge has no single "Lore" type, so after the upgrade WritingIDE offers **Project > Reclassify Lore Entries**: choose whether each Lore entry is a world rule, culture, term, piece of history or item. An entry left as Lore still works and is exported as a term.

Next: [[Novel Forge Workflow]].
