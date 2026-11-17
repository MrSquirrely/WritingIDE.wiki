# Analysis Tools

The **Analyze** menu has pages that read the whole manuscript. Each opens as a tab and refreshes when you come back to it.

## Character and POV Statistics

For each character: mentions, the chapters they appear in, their point-of-view chapters, lines of dialogue and words spoken, and their first and last appearance. Below that:

- a **presence heat map** (character by chapter), darker where a character is mentioned more
- each point of view's **share of the manuscript**

A chapter's point of view is what you set in its Properties. Left empty, it is detected: first person when the narration is full of "I", "me" and "my", otherwise the character named most outside dialogue.

Use it to spot a character who vanishes for ten chapters, or a point of view that has taken over the book.

## Timeline

Chapters in reading order as cards, each with its story date (edited in place), point of view, words and synopsis.

- **Story dates** such as "Day 3", "Year 2, Day 14", "12 May 1204" or "1204" are put in order. A chapter set earlier than the one before it is flagged as a possible flashback.
- **Events** sit under the chapter that first mentions them, or the one named in their `Chapter` attribute. Events that are not placed yet are listed at the top.
- Each **character** has a lane of dots wherever they appear.

## Relationship Map

Characters (and, if you tick them, factions, places and the rest) as nodes.

- Relationships you defined on an element's page ("sister of") are solid labelled lines.
- Elements that share paragraphs are joined by dashed lines. Choose how many shared paragraphs it takes; 0 shows only the relationships you defined.
- Drag nodes to arrange them; the layout is saved with the project. Hover a node to highlight its links, double-click to open it.

## Plot Threads and the Thread Chart

See [[Scenes and Plot Threads]] and [[Planning]].

## Analyze Manuscript

**F6** runs every rule on every chapter: see [[Grammar and Continuity Rules]].
