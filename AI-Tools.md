# AI Tools

The **AI** menu works with free AI services, or one running on your own PC.

## Set up a provider

Open **AI > AI Settings** and pick one:

| Provider | Cost | Notes |
|---|---|---|
| Google Gemini | Free tier ([get a key](https://aistudio.google.com/apikey)) | Very large context: whole books fit. The default |
| Groq | Free tier ([get a key](https://console.groq.com/keys)) | Very fast; smaller context, so work chapter by chapter |
| OpenRouter | Free models ([get a key](https://openrouter.ai/keys)) | One key, many models |
| Ollama | Free, on your PC ([download](https://ollama.com/download)) | Private: nothing leaves your computer. No key. Run `ollama pull llama3.2` first |
| Other | | Any OpenAI-compatible server (LM Studio, llama.cpp) |

Paste the key and choose a model.

## What it can do

- **Ask About Your Book:** a chat that has read the story bible, the story elements and the manuscript. "When did Rowan last see the lighthouse?" "Which threads are still open?"
- **Summarize Chapter:** writes the chapter's synopsis. You confirm before it replaces one.
- **Beta Read Chapter** and **Check Continuity with AI:** the AI's notes go in the comment margin, attached to the passages they are about. Resolve or delete them as you go.
- **Rewrite Selection:** select text, then right-click > **AI** (or AI > Rewrite Selection): Tighten, Make More Vivid, Simplify, Fix Grammar, or your own instruction. The suggestion opens beside the original; edit it, then Replace. Ctrl+Z undoes it.
- **Send to AI** in the Import dialog: see [[Importing]].
- **The Workflow steps** (Bible, Lore, Style, Outline, Draft, Sync, Audit, Revise) can each use the AI. They send only what the chapter needs, not the whole book, and you approve what comes back before it is saved: see [[Novel Forge Workflow]].

## Privacy

- API keys are stored encrypted for your Windows account, never in plain text and never in the project.
- Before WritingIDE sends manuscript text to an online provider for the first time, it asks.
- Free tiers may use what you send to improve their models. Check each provider's terms, or use Ollama to keep everything on your PC.

## Working with an AI chat instead

**File > Export > For an AI chat** makes one file with everything an AI needs about your book, and copies it to the clipboard. Paste it into any AI chat.
