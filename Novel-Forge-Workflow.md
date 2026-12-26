# Novel Forge Workflow

The **Workflow** menu holds the Novel Forge cycle: bible, outline, draft, sync, audit, revise. Start with [[Novel Forge]] for what the parts are.

Every step can be done by hand. Where a step offers the AI, it uses the provider from [[AI Tools]], and you read and approve what comes back before anything is saved.

## The steps

Each step changes only its own part of the project.

| Step | What it does | What it changes |
|---|---|---|
| **Bible: Guided Setup** | Lists what the bible does not say yet and takes your answers. A blank answer stays a gap for next time. The AI can suggest answers for you to edit | The bible |
| **Lore: Add or Update an Entry** | Opens one entry with its standard fields. Type a new name to add it, or an existing name to update it. The AI can draft the fields from a line or two; you tick which to keep | That entry |
| **Style: Create, Import or Switch** | Starts an empty guide, drafts one from your chapters with the AI, imports a `style-guide.md` file or `style-guide` folder, or switches to a shared guide and leaves it where it is | The style guide |
| **Outline: Plan This Chapter** | Makes the outline and fills its empty header fields from how the last chapter ends, the open threads and the arc beats aimed at this chapter. **Plan the Scenes with AI** proposes a whole beat sheet beside the current one | The outline |
| **Draft: Write the Scenes** | Lists the outlined scenes and how much of each is written. **Lay out the scenes** adds an empty pair of scene markers per scene to write between. The AI can draft the selected scene for you to edit. A tick box marks the chapter drafted | The chapter, and the outline's status |
| **Sync: Record This Chapter** | Records what happened in a finished chapter (see below) | Recap, current state, open threads, arc status, stub entries for new names |
| **Audit: Check This Chapter** | Reports problems and opens the report (see below) | The audit report |
| **Revise: Rewrite the Selection** | Rewrites the selected passage, by hand or to your instruction with the AI. Also on the editor's right-click **AI** menu | That passage |

The Outline, Draft, Sync and Audit steps work on the chapter in front: its text, its outline or its audit.

## Sync

Sync works from the prose as it was written, not from the outline.

1. **Record what happened.** Fill in the chapter's recap, its timeline row, what is now true of each entry, relationships that shifted, the world, what happened to each thread, arc beats reached, new names and flags for later chapters. Or choose **Read the chapter with AI** and check what it filled in.
2. **Review the changes.** Every change is one row showing what is there now and what it becomes. Untick what you do not want.
3. **Save and mark synced.** Nothing is saved before this.

Sync never edits a fixed fact. If the chapter gives a character a different age, role or appearance than the entry says, that is shown as a conflict at the top of the review and written to the Output window. Correct the prose, or edit the entry yourself if the bible is wrong.

Names the chapter uses more than once that the bible does not have are listed under **New names** as a starting point. Delete the rows that are not names; each row left becomes a stub entry to fill in later.

To mark a chapter synced without recording anything, open Sync and save with nothing ticked. There is no command to unmark a chapter.

## Order

- Sync warns when an earlier chapter with prose is not synced yet, when later chapters are synced already, and when the chapter was synced before.
- When you sync an old chapter late, a state value stamped with a later chapter is listed but not ticked, so newer state is kept unless you choose otherwise.
- Outline and Draft warn when the chapter before has prose that is not synced, because the recap and state they plan from would be out of date. Adding a chapter says the same, once the project uses outlines or sync.

## Audit

The built-in checks need no AI. They look at:

- scene markers that are unclosed, unopened or belong to another chapter
- outlined scenes with no prose, and scenes the outline does not plan
- people the outline has present in a scene who are never named in it
- the chapter's length against the outline's target
- IDs in the outline that point at nothing
- earlier chapters that are not synced

**Add findings from AI** adds continuity, point of view, voice and style findings. Double-click a finding to go to its place in the chapter. An audit changes nothing but its report: fix what it finds yourself, or with Revise.

## What the AI is sent

Only what the chapter needs:

- the entries the chapter names, with their fixed facts and current state, and the world's rules
- the recap up to that chapter, and how the chapter before ends
- the open threads and the arc beats aimed at the chapter
- the core of the style guide: its numbered rules and the Do / Don't sheet

The whole bible and the rest of the manuscript are not sent. Sync is sent the chapter's prose and not its outline. The Style step sends the opening of up to three chapters and nothing from the bible.

## Nothing is lost

- Before the Style step replaces the style guide, before an AI outline replaces an outline, and before an audit replaces a report, the old one is written to the project's `Backups` folder as a Markdown file.
- Before Revise replaces a passage, and before an AI draft replaces a scene that already has prose, the chapter is saved as a [[snapshot|Comments, Snapshots and Revision Mode]].
- If the copy cannot be saved, nothing is replaced. A project that has never been saved has nowhere to keep copies, so save it first.
