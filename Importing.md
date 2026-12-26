# Importing

**File > Import** (Ctrl+Shift+I, or the Import button on the toolbar and Start Page) brings in a story bible, a manuscript or notes, with an AI's help if you want it.


A novel kept the Novel Forge way (a folder with `story-bible.md`, `chapters/`, `outlines/` and so on) has its own command, **File > Import Novel Forge Project**: see [[Novel Forge]].
## Import a manuscript directly

A Markdown manuscript imports with no AI involved:

- one `# Title` over `## Chapter` headings becomes one book with its chapters
- several `#` headings become several books
- text with no headings is split at lines like `Chapter 3` and `Prologue`

Open the Import dialog, go to the second tab, and open the `.txt` or `.md` file (or paste the text).

## Import with an AI's help

The dialog has two steps.

### 1. Ask an AI

Pick what the AI should do:

| Choice | For |
|---|---|
| Convert a story bible we made in the chat | A world bible written earlier in an AI conversation. Characters, places, factions, history and lore become story elements; the premise and plot plan go into the Story Bible; planned chapters become Outline chapters |
| Convert a manuscript the AI wrote in the chat | Every chapter word for word, plus the characters and places in it |
| Convert my own draft or notes | Your own material |
| Develop a story idea | Starting from a premise |
| Combine a whole series | Several manuscripts and bibles that belong to one series. Add the files (.txt, .md or .docx) or leave them in your AI chat |

WritingIDE builds a prompt that explains the import format and lists the books and story elements already in your project, so the AI reuses their names. Paste the prompt into the same AI chat (ChatGPT, Claude, Gemini or any other).

Long material does not fit in one reply, so the AI stops with `=== CONTINUE ===`. Import each part, reply "continue" in the chat, and import the next: importing again merges into what is there.

With an AI provider set up ([[AI Tools]]), **Send to AI** sends the prompt for you and collects the parts. It needs the material in the prompt (added files or pasted text), because the provider has not seen your chat.

### 2. Paste the reply and preview

Paste the AI's answer. A live preview shows each book, chapter and story element and whether it is **New**, an **Update** to an existing one, or a **Skip**, plus any warnings. Choose what happens to items that already exist (update, skip, or add as new) and, in a series, which book gets chapters that name none.

## The format

It is plain text, so you can write it by hand:

```
=== CHARACTER: Elena Marsh ===
Aliases: Elena, Marsh
Summary: Keeper of the Greyhaven light.
Role: Protagonist
Age: 41
Notes:
Lost her brother in the Great Storm.

=== CHAPTER: Chapter 1 - The Light ===
Synopsis: Elena finds a strange compass.
Status: Draft
---
The wind had been rising since noon...
```

Block types are `NOVEL` or `SERIES` (with a `Notes:` field for the bible), `BOOK`, `CHAPTER`, `CHARACTER`, `PLACE`, `ITEM`, `FACTION`, `EVENT`, `LORE` and `CONTINUE`. Synonyms such as `LOCATION`, `ORGANIZATION` or `MAGIC` work too. Any other `Key: value` line becomes an attribute.
