# The harness: what turns an AI into your assistant

Layer: **Index** · Version 1.1 · December 2026 · Part of [Toolkit for Hospitality](README.md)

**An AI assistant = a language model + a harness.** The model is the engine. The harness is everything around it that keeps it working for you, in your hotel, by your rules. This toolkit gives you the harness as files, and its setup guides walk you through installing it.

---

## The five layers

| Layer | What it is | In this toolkit | In Claude | Who sets it up |
| --- | --- | --- | --- | --- |
| **1. Instructions** | Who the assistant is, who it works for, its rules, and where to find things | assistant.md + your onboarding profile | Project instructions | The AI writes it; you paste it |
| **2. Knowledge** | The facts it works from, and which sources it may trust | foundation.md, sources.md, my-sources.md, your own files | Project knowledge | The AI prepares the files; you upload them |
| **3. Methods** | Step-by-step ways to do recurring tasks | skills (brand-ppt-template, security-check) | Customize > Skills | The AI packages the skill; you upload it |
| **4. Tools** | What it can use: the web, file creation, your apps | Listed in assistant.md, section 9 | Web search, file creation, connectors | You switch them on; the AI tells you which |
| **5. Runtime** | Memory, permissions, and how it keeps improving | setup/claude.md, layer 5 | Project memory, tool permissions | The platform runs it; you check the settings |

## Three things that make the difference

1. **A file is not part of the harness until an instruction says when to use it.** Uploading foundation.md does little on its own. The routing table in assistant.md (section 8) tells the assistant which file to read for which task, and which one wins when they disagree.
2. **Security rules belong in the instructions.** A knowledge file is read when a task needs it; a rule in the job description applies to every message. That is why the security rules sit in assistant.md §5, while the hotel's own procedures for outages and breaches sit in foundation.md. What the toolkit does and does not do on security: [SECURITY.md](SECURITY.md).
3. **Platforms differ.** Skills are Claude's format. In other tools, the same file is read as a plain document and is never loaded on its own. Instructions and knowledge work everywhere; the other layers depend on the tool.

## What each tool supports in this toolkit

| Tool | Setup guide | Layers covered |
| --- | --- | --- |
| Claude | [setup/claude.md](setup/claude.md) | All five |
| ChatGPT | [setup/chatgpt.md](setup/chatgpt.md) | 1–2 (light, to be completed) |
| Gemini | [setup/gemini.md](setup/gemini.md) | 1–2 (light, to be completed) |
| Microsoft Copilot | [setup/copilot.md](setup/copilot.md) | 1–2 (light, to be completed) |
| Other, or no projects | [setup/other.md](setup/other.md) | 1–2 (light) |

---

## Index of every file

Every file starts with a line giving its layer and version, so you (and your AI) can tell at once what it is and whether your copy is current.

| File | Layer | What it is | Who reads it, and when |
| --- | --- | --- | --- |
| [START-HERE.md](START-HERE.md) | Setup | The entry point: your AI reads it and sets itself up | The AI, once at setup |
| [harness.md](harness.md) | Index | This page: the five layers and the map of files | You and the AI, whenever you need the map |
| [setup/claude.md](setup/claude.md) | Setup | Guided five-layer setup in Claude | The AI with you, at setup and at each update |
| [setup/chatgpt.md](setup/chatgpt.md), [gemini.md](setup/gemini.md), [copilot.md](setup/copilot.md), [other.md](setup/other.md) | Setup | Light setup for other tools | The AI with you, at setup |
| [00-onboarding/README.md](00-onboarding/README.md) | Instructions | The onboarding interview on its own | You, if you want to onboard any AI without the full setup |
| [general-assistant/assistant.md](general-assistant/assistant.md) | Instructions | The job description template, with the routing table (section 8) and tools (section 9) | The AI, merged with your profile into the project instructions |
| [general-assistant/foundation.md](general-assistant/foundation.md) | Knowledge | Hotel rules every department shares | The AI, before every hotel task |
| [general-assistant/sources.md](general-assistant/sources.md) | Knowledge | Which sources the assistant may use, and how to cite them | The AI, whenever it uses a fact from outside |
| my-sources.md (yours, created at setup) | Knowledge | The sources you trust | The AI, together with sources.md |
| [general-assistant/skills/brand-ppt-template/](general-assistant/skills/brand-ppt-template/SKILL.md) | Methods | Skill: a reusable presentation template in your brand (SKILL.md, brand-brief.md, examples/hotel-demo.md) | The AI, when you ask for a template, a branded deck or a recurring report |
| [general-assistant/skills/security-check/](general-assistant/skills/security-check/SKILL.md) | Methods | Skill: mode A checks a skill or file before you install it; mode B is the monthly security watch | The AI, before you install anything from someone else, and once a month |
| [general-assistant/README.md](general-assistant/README.md) | — | Short guide to the General Assistant folder | You |
| [departments/README.md](departments/README.md) | — | Plan for department assistants | You |
| [README.md](README.md) | — | What the toolkit is, and how to start | You, on your first visit |
| [SECURITY.md](SECURITY.md) | — | What the toolkit does and does not do on security, who to contact, how to report a problem | You, before you start, and if something goes wrong |
| [CHANGELOG.md](CHANGELOG.md) | — | What changed in each release, and what to update | You and the AI, at each update |
