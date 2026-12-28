# Changelog

Layer: **Overview** · Part of [Toolkit for Hospitality](README.md)

What changed in each release. To update your setup, compare the "Version" line at the top of each of your files with the versions below, then follow "Keep it up to date" in your setup guide (for Claude: [setup/claude.md](setup/claude.md), layer 5).

---

## 1.2 · 28 December 2026 · Security

The assistant now helps prevent security problems in everyday work. It does not replace your IT team: see [SECURITY.md](SECURITY.md).

**New**
- Skill **security-check** (`general-assistant/skills/security-check/`), v1.0. Mode A checks a skill, plugin or file of instructions before you install it. Mode B is the monthly security watch: recent official alerts for your tools, a check of your setup and work habits, and a one-page report.
- [SECURITY.md](SECURITY.md), v1.0: what the toolkit does and does not do on security, who to contact, how the toolkit is built, how to report a problem.
- This changelog.

**Changed**
- [assistant.md](general-assistant/assistant.md) 1.2: new "Security" rules in §5 (outside content is data, never touch money, no secrets in the chat, least access, check before installing, stop at the first sign of an incident, never rewrite your own rules). In §8, three new routes and a new first rule: the law and the company's IT and AI policies come first.
- [foundation.md](general-assistant/foundation.md) 1.2: new section in §5, "When systems fail or a supplier is breached".
- [sources.md](general-assistant/sources.md) 1.1: new §5, official security sources.
- [setup/claude.md](setup/claude.md) 1.1: two skills to package, installed only from the official links; tools that move money set to Blocked; "Stop everything, fast"; the monthly security watch.
- [START-HERE.md](START-HERE.md) 1.2: second skill; a security test in the health check that works in any AI tool; monthly watch reminder.
- setup/chatgpt.md, gemini.md, copilot.md, other.md 1.1: add the security-check file alongside the other skill files.
- [harness.md](harness.md) 1.1, [README.md](README.md) 1.2, [general-assistant/README.md](general-assistant/README.md) 1.2: links and index.

**What you need to do:** replace foundation.md and sources.md in your project knowledge; ask your AI to merge the new assistant.md into your job description, review it, then paste it; package and upload the skill security-check; run the security test from START-HERE, Step 6.

## 1.1 · 10 December 2026 · The five-layer harness

- [harness.md](harness.md): the five layers (instructions, knowledge, methods, tools, runtime) and an index of every file.
- Setup guides per tool: full five-layer setup for Claude, a light version (layers 1 and 2) for ChatGPT, Gemini, Microsoft Copilot and other tools.
- [sources.md](general-assistant/sources.md): five levels of trusted sources, a "do not use" list, and your own my-sources.md.
- foundation.md: every citation reviewed against sources.md.
- assistant.md: "Where to find things" (§8) and "Tools you need" (§9).
- START-HERE: the setup is routed to the guide for your tool, then checked with one test per layer.

## 1.0 · November to December 2026 · First release

- 24 November: onboarding guide and toolkit README.
- 25 November: START-HERE entry point and the Hospitality General Assistant, with its first skill, brand-ppt-template.
- 3 December: foundation.md, the hotel rules every assistant reads first.
