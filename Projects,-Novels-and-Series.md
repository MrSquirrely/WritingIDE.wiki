# Projects, Novels and Series

## What a project is

A project is a folder:

```
MyNovel/
  MyNovel.novproj      metadata, story elements, dictionary, settings (JSON)
  Manuscript/          one plain-text file per chapter
  Snapshots/           chapter snapshots, when you take any
  Revisions/           revision-mode baselines
```

Because it is plain text and JSON, a project works well with Git, backup tools and any other editor.

## Create a novel

**File > New Project** (Ctrl+Shift+N), then pick a template:

- **Novel**: one book.
- **Book Series**: several books that share characters, places, lore and one Series Bible.
- **Sample Novel**: "The Lighthouse Keeper", which shows every feature.

To open a project, use **File > Open Project** (Ctrl+Shift+O), the Start Page's recent list, or double-click a `.novproj` file.

## Create a series

A series is like a Visual Studio solution with several projects: it holds several **books**, each with its own chapters, and every book shares the same cast, world and bible.

- Start one with **File > New Project > Book Series**.
- Turn a novel into a series with **Project > Convert to Series**. Every existing chapter goes into the first book.
- Add a book with **Project > Add Book**, or by right-clicking the series in Solution Explorer.
- Move a chapter to another book from its right-click menu, from the **Book** box in its Properties, or by dragging its card on the [[corkboard|Planning]].

## The Story Bible

**Project > Story Bible** opens the bible: free-form text for the premise, tone, themes, world rules and the plot plan. In a series it is the Series Bible, shared by every book.

A chapter that is only a plan can be moved into the bible: right-click it in Solution Explorer and choose **Move to Story Bible**.

## Project properties

**Project > Properties** holds the project's name, author, genre and target word count, the project dictionary (words the spelling rule should accept) and which grammar rules are switched on. The genre also decides which packs the Genre Rule Packs plugin turns on.

## Sharing a project safely

A project file can only point its chapters at `.txt` or `.md` files inside the project folder. A project from someone else that points elsewhere opens with a warning, and those chapters get new files inside the project when you save, so a project can never read or overwrite files outside its own folder.
