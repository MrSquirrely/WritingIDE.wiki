# The Editor

## IntelliSense for your world

Type a prefix and a dot to list story elements:

| Type | Lists |
|---|---|
| `person.` `character.` `char.` | Characters |
| `place.` `location.` `loc.` | Places |
| `item.` `object.` | Items |
| `faction.` `group.` `org.` | Factions |
| `event.` | Events |

Pick one and the prefix is replaced by the name. **Ctrl+Space** lists everything. Typing the start of a known name offers to complete it; switch that off with **Tools > Auto-complete Names While Typing**.

## Names in the text

- Every mention of a story element is coloured by its kind.
- **Hover** a name for its summary and attributes.
- **F12** or **Ctrl+Click** opens the element. **Shift+F12** finds every mention. **F2** renames it.
- **Name lenses** above the first mention of each name show its mention count, how many chapters it is in, and when it was last seen. Click a part to act on it. Toggle them with **View > Name Lenses**.

## Quick fixes (Ctrl+.)

Put the caret on a squiggle and press **Ctrl+.** (or right-click). You get:

- The fixes for the problem ("the the" becomes "the").
- **Add to dictionary** for a word the spelling rule does not know.
- **Suppress rule** to switch a rule off for this project.
- **Create story element from this word** for a capitalised word.

## Bold and italic

**Ctrl+B** and **Ctrl+I** format the selection, or the word at the caret. Press again to remove it. Chapters stay plain text: formatting is stored as `**bold**` and `*italic*`, drawn as real bold and italic with faded markers, and understood by every export. **Clear Formatting** (Edit > Format) removes both.

## Fonts

Pick the editor font and size on the toolbar, or open **Tools > Fonts** for a preview. **Add font files** there copies `.ttf`, `.otf` or `.ttc` files into WritingIDE without installing them in Windows; they work in the editor and are embedded in PDF and EPUB exports.

## Distraction-free writing

**F11** (View menu) goes full screen with only the chapter, in a centred column of larger text. The line you are typing stays in the middle of the screen, and a faint word count sits in the corner. **Esc** or **F11** returns.

## The second pane

**Window > Split: Open in Second Pane** (or right-click a chapter or story element in Solution Explorer) shows a document beside the one you are writing. A chapter opened there is a second editor on the same text, so you can read chapter 3 while writing chapter 12. Story elements, the bible, Writing Progress and plugin windows can go there too.

## Bookmarks

| Keys | Does |
|---|---|
| Ctrl+K, Ctrl+K | Toggle a bookmark on the current line |
| Ctrl+K, Ctrl+N / Ctrl+K, Ctrl+P | Next / previous bookmark |
| Ctrl+K, Ctrl+L | Clear the chapter's bookmarks |

You can also click the gutter at the far left. **View > Bookmarks** lists them all.

## Tasks

Write `TODO: check the date`, `FIXME`, `XXX` or `[TK]` ("to come") in the text. They are highlighted, and **View > Task List** collects them from the whole manuscript.

## The Outline

The **Outline** tab next to Properties lists the current chapter's scenes, bookmarks, tasks, comments and plot-thread passages in order. Click one to go there.

## Find and replace

- **Ctrl+F** searches the chapter.
- **Edit > Find in Files** (Ctrl+Shift+F) and **Replace in Files** (Ctrl+Shift+H) search the whole project, the current book or the current chapter, with Match case, Match whole word and regular expressions (`$1` works in replacements).
- **Find All** lists every match in Find Results; double-click a row to jump to it. **Replace All** asks first, and Ctrl+Z undoes it in open chapters.
