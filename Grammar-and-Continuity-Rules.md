# Grammar and Continuity Rules

WritingIDE checks your text as you type and underlines problems. The **Error List** at the bottom collects them, like a compiler's.

## Check the manuscript

- Open chapters are checked as you type.
- **F6** (Analyze > Analyze Manuscript) checks every chapter and writes a log to Output.
- In the Error List, filter by errors, warnings and messages, and choose **Entire Manuscript** or the current chapter. Double-click a row to jump to it.

## Fix a problem

Put the caret on the squiggle and press **Ctrl+.**. See [[The Editor]] for what the menu offers.

## Switch a rule off

- **Ctrl+.** on one of its findings, then **Suppress rule in this project**.
- **Tools > Options > Grammar Rules** lists every rule with a switch. Rules are switched per project.

## The project dictionary

Words the spelling rule should accept. Add one with **Ctrl+.** > **Add to dictionary**, or edit the list in **Tools > Options**. Story element names are always accepted.

## The rules

| ID | Rule | Severity |
|---|---|---|
| NW1001 | Spelling | Error |
| NW1002 | Repeated word ("the the") | Error |
| NW1003 | a / an by sound ("an hour", "a unicorn") | Warning |
| NW1004 | Subject-verb agreement ("they was") | Warning |
| NW1005 | Sentence capitalization, lowercase "i" | Warning |
| NW1006 | Commonly confused words (could of, its/it's, your/you're) | Warning |
| NW2001 | Punctuation spacing | Warning |
| NW2002 | Unbalanced quotes and brackets | Warning |
| NW3001 | Passive voice | Message |
| NW3002 | Weak intensifiers ("very tired" becomes "exhausted") | Message |
| NW3003 | Long sentences (over 40 words) | Message |
| NW3004 | Clichés | Message |
| NW3005 | Redundant phrases ("nodded his head") | Message |
| NW3006 | Adverbs in dialogue tags ("she said quietly") | Message |

### Continuity rules

These compare the text with your story elements. They need the attributes described in [[Chapters and Story Elements]].

| ID | Catches |
|---|---|
| NW4001 | A story element in the wrong case ("elena") |
| NW4002 | A misspelled name ("Rowen" for "Rowan"), with the fix |
| NW4003 | Eye or hair colour that contradicts the character's attributes |
| NW4004 | An age next to a name that contradicts the Age attribute |
| NW4005 | A pronoun that contradicts the Pronouns attribute |
| NW4006 | A character who acts after the chapter in their Died attribute |
| NW4007 | An item called someone else's when its Owner says otherwise |
| NW4008 | An age that does not fit the Born year and the chapter's story date |
| NW4009 | A relationship in the text that contradicts the ones you defined |

## More rules

- **Harper**, an open-source grammar checker, can run alongside the built-in rules. See [[Plugins]].
- Plugins add rules of their own, such as the Genre Rule Packs and Map Maker's travel-time rule. To write one, see [[Creating a Plugin]].
