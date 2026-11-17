# Getting Started

## Install

WritingIDE runs on Windows 10 and 11.

- **Installer:** run `WritingIDE.App-win-x64-Setup.exe` (or the `arm64` one). It installs for your user account only, needs no administrator rights and no .NET install, adds Start menu and desktop shortcuts, and opens `.novproj` files in WritingIDE.
- **Portable:** unzip the `Portable.zip` and run `WritingIDE.exe`.
- **From source:** see [[Building from Source]].

The installed app checks for updates when it starts and installs them when it closes. **Help > Check for Updates** checks on demand.

## Try the sample novel

Choose **File > New Project > Sample Novel**. "The Lighthouse Keeper" is a short mystery that shows every feature:

- **Chapter 1** has deliberate grammar mistakes. Look at the Error List, put the caret on a squiggle and press **Ctrl+.** for fixes.
- **Chapter 2** has a point of view, a scene break, a TODO, a snapshot to compare with, and revision mode switched on.
- **Chapter 3** has one continuity slip for each continuity rule.
- **Chapter 4** is a flashback that the Timeline flags.
- **Chapter 5** is only an outline.

## Start your own book

1. **File > New Project** (Ctrl+Shift+N). Choose a novel or a book series, give it a name and a folder.
2. The project opens with its first chapter. Just write.
3. When a name comes up, make it a story element: put the caret on the word, press **Ctrl+.** and choose **Create story element from this word**. Or use **Project > Add Character**, **Add Place** and the others.
4. From then on the name is coloured wherever it appears, hovering it shows its summary, and **F12** opens its page.
5. Press **F6** to check the whole manuscript. Problems appear in the Error List at the bottom.
6. **Ctrl+S** saves. Your chapters are plain text files in the project's `Manuscript` folder.

## Find your way around

| Where | What |
|---|---|
| Left | **Solution Explorer**: the project tree. Right-click anything for its commands. |
| Middle | The chapter or page you are working on, in tabs. |
| Right | **Properties** of the open chapter (status, point of view, story date, synopsis, snapshots) and its **Outline**. |
| Bottom | **Error List**, Output, Find Results, Git Changes, Bookmarks and the Task List. |
| Status bar | Today's words against your goal, words in the chapter and in total, errors and warnings, the Git branch. |

**View > Theme** switches between Light, Dark and following Windows.

## Next

- [[Chapters and Story Elements]] explains what a story element can hold.
- [[The Editor]] covers IntelliSense and quick fixes.
- [[Planning]] and [[Writing Progress and Sprints]] help you plan the book and keep writing it.
