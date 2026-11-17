# Plugins

Plugins (also called extensions) add rules, export formats, commands and whole windows to WritingIDE. Everything about them is in **Tools > Extensions and API**.

## Install a plugin from the plugin list

1. Open **Tools > Extensions and API** and go to the **Plugin list** tab.
2. Read about a plugin (**Read about it** opens its discussion page) and press **Install**.
3. Confirm. WritingIDE downloads the plugin and checks it against the checksum in the list.
4. **Restart WritingIDE.** Plugins are loaded at start-up, so installs, updates and removals take effect then.

The plugin then appears in the **Extensions** menu. **Update** appears in the list when a newer version is listed; **Remove** takes a plugin out (its settings are kept).

A plugin is a program: it runs with the same rights as WritingIDE and can read and change your files. The list only shows plugins whose download a WritingIDE maintainer approved, and WritingIDE installs exactly that file. Even so, install only what you trust.

### Plugins in the list

| Plugin | What it adds |
|---|---|
| Ambient Soundscapes | Looping background sound that can follow the place a chapter is set in |
| Map Maker | A map of your world with a pin for each place, travel times, and a rule for journeys that do not fit the map |
| Gamification | Experience, levels and achievements |
| Genre Rule Packs | Rules and manuscript checks for romance, mystery, fantasy, science fiction and thrillers |

Their guides are in the [WritingIDE-Plugins](https://github.com/MrSquirrely/WritingIDE-Plugins) repository.

## Use a plugin

- A plugin's **windows and commands** are in the **Extensions** menu. A window opens as a tab; **Window > Split: Open in Second Pane** puts it beside your chapter.
- Its **rules** report in the Error List like built-in ones. Switch one off in **Tools > Options > Grammar Rules**.
- Its **export formats** are in **File > Export**.
- Some add commands to the chapter's **right-click menu**.

## Switch a plugin off

**Installed extensions** tab: every installed plugin has a switch. Off takes effect after a restart (its rules stop at once).

## Install a plugin by hand

Put the plugin's DLLs in their own folder under `%LocalAppData%\WritingIDE\Extensions\` (the **Open Extensions Folder** button opens it) and restart WritingIDE.

## Harper

Harper is an open-source grammar checker from Automattic that runs on your computer; your text never leaves it. On the **Harper grammar checker** tab:

- **Download and install latest** fetches the official build and checks it against its published checksum. Or point WritingIDE at your own `harper-ls.exe`.
- Switch it on. Its findings appear in the Error List under the rule ID `HARPER`, with quick fixes in Ctrl+.
- Story element names and dictionary words are never reported as misspelled.

## Make your own

See [[Creating a Plugin]] and [[Publishing a Plugin]].
