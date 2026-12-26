# Chapters and Story Elements

## Chapters

**Add a chapter** with **Project > Add Chapter**, the **Chapter** button on the toolbar, or **Ctrl+Shift+A** (Add New Item).

Each chapter has **Properties** (the panel on the right):

| Property | What it is for |
|---|---|
| Title | The chapter's name in the tree, exports and the corkboard |
| Status | Outline, Draft, Revised or Final |
| Point of view | A character, or first person. Left empty, WritingIDE detects it |
| Story date | "Day 3", "Year 2, Day 14", "12 May 1204". The Timeline orders chapters by it |
| Synopsis | What happens. Shown on the corkboard and the Timeline |

**Reorder chapters** by right-clicking one in Solution Explorer (**Move Up**, **Move Down**), or by dragging cards on the [[corkboard|Planning]].

**Split a chapter:** put the caret where the new chapter should begin and choose **Project > Split Chapter at Caret**. **Merge with Next Chapter** joins two. Comments, bookmarks and plot markers move with their text.

## Story elements

A story element is anything in your world with a name:

| Kind | Examples |
|---|---|
| Character | People, and anything that acts |
| Place | Towns, buildings, countries |
| Item | Objects that matter: a compass, a sword, a clue |
| Faction | Groups: guilds, families, armies |
| History | Things that happened: a storm, a war. Added with **Add Event** |
| World Rule | How the world works: a magic system and its cost, a law |
| Culture | Customs, festivals, beliefs |
| Term | Words of the world: ranks, slang, glossary entries |

Projects from before version 1.2 may also have **Lore** entries. They still work; **Project > Reclassify Lore Entries** turns each into one of the kinds above (see [[Novel Forge]]).

### Create one

- **Project > Add Character** (or Place, Item, Faction, Event, World Rule, Culture, Term), or the toolbar buttons.
- In the text: put the caret on a capitalised word, press **Ctrl+.** and choose **Create story element from this word**.
- By importing: see [[Importing]].

### What an element holds

Open an element (double-click it in the tree, or press **F12** on its name in a chapter) to edit:

- **Name** and **aliases**: other names the text uses for it ("Elena", "Marsh" for "Elena Marsh").
- **ID**: a permanent ID such as `CHR-elena-marsh`, made from the name when you add the element. It does not change when you rename.
- **Summary**: one line, shown when you hover the name in a chapter.
- **Fixed facts** (attributes): key and value pairs such as `Age: 41`, `Eyes: grey`, `Role: Protagonist`. Several rules read them (see below). **Add the standard fields** adds the usual ones for the kind.
- **Current state**: what is true right now (location, condition, what they know), each with the chapter it is true as of. See [[Novel Forge]].
- **Relationships**: links to other elements with a label, such as "sister of" or "rival of".
- **Notes**: anything else.
- **Links from this entry** and **Mentioned in**: the IDs its fields name, and where the bible, outlines and recap name it.
- **Appearances**: the chapters that mention it.

### Attributes the rules understand

| Attribute | Used by |
|---|---|
| `Age`, `Born` | Ages in the text are checked against them |
| `Eyes`, `Hair` | Eye and hair colour next to the character's name |
| `Pronouns` | "Wren tossed his hair" when Wren is she/her |
| `Died` (`Died: Chapter 12`) | A character who acts after that chapter |
| `Owner` (on an item) | "Wren's compass" when it belongs to someone else |
| `Chapter` (on an event) | Where the Timeline places the event |
| `Role` | Read by the Genre Rule Packs plugin (Love interest, Culprit) |
| `Soundscape` (on a place) | Read by the Ambient Soundscapes plugin |

### Rename

Press **F2** on a name (or right-click > **Rename**). WritingIDE renames the element and, if you want, every mention in the manuscript.

### Find where something appears

**Shift+F12** on a name lists every mention in Find Results. Above the first mention of each name in a chapter, a **name lens** shows how often it appears and when it was last seen (**View > Name Lenses**).
