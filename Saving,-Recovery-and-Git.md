# Saving, Recovery and Git

## Saving

**Ctrl+S** saves the project: the `.novproj` file and every chapter's text file.

**Tools > Autosave to Disk** saves automatically every 1, 2, 5 or 10 minutes, if you want that.

## Crash recovery

Crash recovery is always on. While there are unsaved changes, WritingIDE snapshots the whole project every 30 seconds, and also when something goes wrong or Windows shuts down. The snapshots live in `%LocalAppData%\WritingIDE\Recovery`, never in your project folder.

The next time you open the project, WritingIDE offers to recover the unsaved work. Review it and save to keep it.

## Git

Git keeps the whole history of your project, and lets you back it up to GitHub or work from two computers. WritingIDE uses the Git for Windows command line; install [Git for Windows](https://git-scm.com/download/win) first.

Open the **Git Changes** tab at the bottom, or click the branch name in the status bar.

### Set up

1. **Create Git Repository** for a project that is not in one yet.
2. To back up online, create an empty repository on GitHub (private, for an unpublished novel), choose **Add remote** and paste its address.

### Day to day

1. Write.
2. Type a message in the commit box ("Rewrote the harbour scene") and press **Commit All**. Committing saves first.
3. **Commit All and Push** also uploads. **Push** and **Pull** are there on their own too.

### See what changed

- Changed files are listed by chapter name. Double-click one for a **word diff** against the last commit, which is far easier to read for prose than a line diff.
- The recent **history** is below. Double-click a commit to see its message, the chapters it changed and a word diff of each.

Git Credential Manager handles signing in when you push or pull.

### Snapshots or Git?

Chapter snapshots ([[Comments, Snapshots and Revision Mode]]) are quick copies of one chapter. Git covers the whole project and lives outside it too. Many writers use both.
