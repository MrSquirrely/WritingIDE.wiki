# Scenes and Plot Threads

## Scenes

A line with only `* * *`, `***`, `#`, `~~~` or `---` is a scene break.

- Insert one with **Ctrl+Shift+Enter** (Edit > Insert Scene Break).
- Give the scene a label by writing it after the break: `*** At the gate`.
- Scene breaks are dimmed in the editor and listed in the **Outline** with each scene's word count and detected point of view.
- Exports write them as `#` (manuscript format) or `* * *` (book layout).

## Plot threads

A plot thread is a promise to the reader, such as "The compass points to where Tobias died". You mark the passages that set it up, develop it and pay it off, and WritingIDE tells you when a promise is broken.

### Start a thread

- **Project > New Plot Thread**, or
- select a passage, right-click > **Mark for Plot Thread** > **New thread**.

### Mark passages

1. Select the passage (or put the caret in the sentence).
2. Right-click > **Mark for Plot Thread** > the thread > **Setup**, **Development** or **Payoff**.

Marked passages get a purple dashed underline and a card in the margin.

### Check your threads

**Analyze > Plot Threads** lists every thread with its status (open, resolved or abandoned) and its passages in reading order. It warns about:

- a setup that is never paid off
- a payoff with nothing set up
- a payoff that comes before its setup
- a thread marked resolved without a payoff
- an abandoned thread with passages left in the text

**Analyze > Thread Chart** shows every thread against every chapter, so you can see one going quiet. See [[Planning]].
