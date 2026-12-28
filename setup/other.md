# Set up your assistant in another AI tool

Layer: **Setup, layers 1–2 (light)** · Status: **Beta** · Version 1.1 · December 2026 · Part of [Toolkit for Hospitality](../README.md)

This light version sets up the first two layers of the harness: instructions and knowledge. The full five-layer setup exists for Claude ([claude.md](claude.md)); this page will be completed later. What each layer means is explained in [harness.md](../harness.md).

**For the AI:** do everything you can yourself. When a step needs the user's hands, say what the layer is, why it matters, what to click, and how to check it worked. Interface names change often: if the user cannot find an option, help them look for "instructions", "project", "custom", "agent" or "memory" in the tool's settings.

---

## Layer 1: Instructions

Save the job description as a document on your computer. Paste it at the start of each new conversation.

**Check:** in a new conversation, ask *"Who do you work for, and what will you never do?"* The answer must match the job description.

## Layer 2: Knowledge

Files: foundation.md, sources.md, my-sources.md, and the user's own materials (templates, past reports, glossary). Save them as documents too, and attach or paste them at the start of each new conversation.

**Check:** ask *"What is RevPAR, and where would you look up the VAT rate on hotel rooms?"* The answer must use foundation.md and name an official source.

---

## Not covered yet

| Layer | What to do for now |
| --- | --- |
| 3. Methods | Skills are a Claude format. Here, add the skill files as ordinary files: brand-ppt-template (SKILL.md, brand-brief.md, examples/hotel-demo.md) and security-check (SKILL.md, saved as security-check.md). The assistant can read and follow them, but will not load them on its own: name the skill in your request, for example "use brand-ppt-template" or "Run my security watch". |
| 4. Tools | Use the tool's own web search and file features if your company allows them. The rules in the job description (section 9) still apply: the assistant asks before anything that writes, sends or deletes. |
| 5. Runtime | Check the tool's memory settings yourself. After each task, paste the assistant's one-line correction into the instructions. |

Before you start: follow your company's AI policy and do not upload confidential, personal or guest data to a tool your company has not approved.
