# WritingIDE

WritingIDE is an IDE for novelists, modelled on Visual Studio. You create a **project**, add **chapters** (like source files) and **story elements** (like classes: characters, places, items, factions, history, world rules, cultures and terms), and the editor gives you IntelliSense for your world and a grammar engine that reports problems the way a compiler does.

It runs on Windows 10 and 11. It is free software under the [GPL, version 3 or later](https://github.com/MrSquirrely/WritingIDE/blob/main/LICENSE).

## Guides

**Start here**
- [[Getting Started]]: install, make a project, write your first chapter
- [[Projects, Novels and Series]]
- [[Chapters and Story Elements]]

**Writing**
- [[The Editor]]: IntelliSense, quick fixes, formatting, fonts, distraction-free writing, the second pane
- [[Grammar and Continuity Rules]]
- [[Comments, Snapshots and Revision Mode]]
- [[Scenes and Plot Threads]]

**Planning and progress**
- [[Planning]]: the corkboard, beat sheets and the thread chart
- [[Writing Progress and Sprints]]
- [[Analysis Tools]]: character statistics, the timeline, the relationship map

**Getting text in and out**
- [[Importing]]
- [[Exporting]]
- [[Saving, Recovery and Git]]
- [[AI Tools]]

**Novel Forge**
- [[Novel Forge]]: the bible, IDs, fixed facts and state, outlines, the recap, the style guide, import and export
- [[Novel Forge Workflow]]: Bible, Lore, Style, Outline, Draft, Sync, Audit and Revise

**Plugins**
- [[Plugins]]: the plugin list, Harper, switching extensions off
- [[Creating a Plugin]]
- [[Publishing a Plugin]]
- [[Local REST API]]

**Reference**
- [[Keyboard Shortcuts]]
- [[Building from Source]]

## Visual Studio, for a novel

| Visual Studio | WritingIDE |
|---|---|
| Solution Explorer | The project tree: Story Bible, Manuscript, Characters, Places, Items, Factions, History, World Rules, Culture, Terms |
| A solution with several projects | A series with several books that share one cast and world |
| IntelliSense | Type `person.` or `place.` to list your characters or places |
| Go To Definition (F12) | Opens the story element |
| Find All References (Shift+F12) | Every mention, in Find Results |
| Build (F6) | Analyze Manuscript: runs every rule on every chapter |
| Error List | Errors, warnings and messages; double-click to jump |
| Extensions | Plugins, from the plugin list or your own |
