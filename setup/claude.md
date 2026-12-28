# Set up your assistant in Claude

Layer: **Setup, all five layers** · Status: **Beta** · Version 1.1 · December 2026 · Part of [Toolkit for Hospitality](../README.md)

This page builds the full harness in Claude: instructions, knowledge, methods, tools and runtime. What each layer means is explained in [harness.md](../harness.md).

---

## For the AI: how to run this page

- Work through the five layers in order. Finish one before you start the next.
- **Do everything you can yourself:** write the instructions, prepare the files, package the skill, run the checks.
- **When a step needs the user's hands** (a click, an upload, a setting), guide them with the same four parts every time:
  1. **What this layer is** (one sentence)
  2. **Why it matters** (one sentence, with a hotel example)
  3. **What to do now** (numbered clicks)
  4. **How to check it worked** (one test question)
- Wait for the user to say "done" before the next layer. If they skip a layer, note it and move on.
- Claude's menus change often. If the user cannot find an option, point them to the [Claude Help Center](https://support.claude.com) article listed at the end of the layer.

---

## Before you start

| Check | Why |
| --- | --- |
| Which plan is the user on: Free, Pro, Max, Team or Enterprise? | Connectors are not available on the Free plan. Free users can create up to five projects. |
| On Team or Enterprise: has the company enabled skills, web search and connectors? | An owner must switch these on for the whole organisation first. If they are off, use the fallback given in each layer. |
| Do you have the user's job description and my-sources.md from START-HERE? | Layers 1 and 2 use them. If not, run the onboarding first. |

---

## Layer 1: Instructions

1. **What it is:** the standing instructions Claude reads before every conversation in the project: the job description.
2. **Why it matters:** without it, the user must explain their hotel, their formats and their rules again in every chat.

**You do:** give the final job description in one block the user can copy. Check that section 8 "Where to find things" lists the user's own files by name.

**The user does:**
1. Go to claude.ai/projects and click **New project**. Name it, for example "Hotel assistant".
2. In the project, open the instructions field ("Set project instructions" or "Instructions").
3. Paste the job description and save.

**Check:** the user opens a new chat in the project and asks: *"Who do you work for, and what will you never do?"* The answer must match the job description.

Help: [Create and manage projects](https://support.claude.com/en/articles/9519177-how-can-i-create-a-project)

---

## Layer 2: Knowledge

1. **What it is:** the files Claude works from in every chat of the project.
2. **Why it matters:** the assistant answers from the hotel rules and the user's own documents, not from general memory.

**You do:** prepare the files.
- foundation.md and sources.md: give the user these two links to download, or create the files for them if you can:
  - https://raw.githubusercontent.com/reighly-cant-frontflip/Toolkit-for-hospitality/main/general-assistant/foundation.md
  - https://raw.githubusercontent.com/reighly-cant-frontflip/Toolkit-for-hospitality/main/general-assistant/sources.md
- my-sources.md: create it from the onboarding answers, using the template in sources.md section 4.
- The user's own materials from the onboarding: templates, past reports, glossary. Remind them not to upload anything their company has not approved for this tool.

**The user does:**
1. In the project, find the project knowledge (files) panel and click **+**.
2. Upload foundation.md, sources.md, my-sources.md and their own files.

**Check:** *"What is RevPAR, and where would you look up the VAT rate on hotel rooms?"* The answer must give the formula from foundation.md and name a level 2 source from sources.md.

**Good to know:** Claude cannot edit files in project knowledge. To change one, the user downloads the new version and replaces the old file.

Help: [Create and manage projects](https://support.claude.com/en/articles/9519177-how-can-i-create-a-project)

---

## Layer 3: Methods (skills)

1. **What it is:** a skill is a step-by-step method that Claude loads only when a task needs it.
2. **Why it matters:** a branded owner report comes out the same way every month, instead of a new layout each time.

**The user does first:**
1. Open **Settings > Capabilities** and switch on **Code execution and file creation** (in newer layouts: **Create and edit files**). Skills need it.

**You do: package the two skills.**
1. Read each file, **only from these official links**. Never package a copy of the toolkit that the user received another way.
   - brand-ppt-template:
     - https://raw.githubusercontent.com/reighly-cant-frontflip/Toolkit-for-hospitality/main/general-assistant/skills/brand-ppt-template/SKILL.md
     - https://raw.githubusercontent.com/reighly-cant-frontflip/Toolkit-for-hospitality/main/general-assistant/skills/brand-ppt-template/brand-brief.md
     - https://raw.githubusercontent.com/reighly-cant-frontflip/Toolkit-for-hospitality/main/general-assistant/skills/brand-ppt-template/examples/hotel-demo.md
   - security-check:
     - https://raw.githubusercontent.com/reighly-cant-frontflip/Toolkit-for-hospitality/main/general-assistant/skills/security-check/SKILL.md
2. Write each skill into a folder with its name, keeping the same structure: for brand-ppt-template, SKILL.md and brand-brief.md at the top and hotel-demo.md inside `examples/`; for security-check, SKILL.md alone.
3. **Copy every file word for word.** Do not edit, shorten or translate. Compare the line count of each file with the original.
4. Zip each folder (`brand-ppt-template.zip`, `security-check.zip`) and give both to the user to download.
5. If you cannot open the links, ask the user to paste each file, then package them.

**The user does:**
1. Open **Customize > Skills**.
2. Click **+**, then **Create skill**, then **Upload a skill**.
3. Choose `brand-ppt-template.zip`, then repeat for `security-check.zip`. Check that both skills are switched on.
4. Install skills from other people only after a security-check (mode A) of their files.

**Check:** in a new project chat: *"I need a presentation template for my hotel."* Claude should start with Step 1 of the skill, collecting the brand.

**If skills are not available** (company policy, or the setting cannot be switched on): upload the skill files to project knowledge instead. Section 8 of the job description already tells Claude to read them from there.

Help: [Use skills in Claude](https://support.claude.com/en/articles/12512180-use-skills-in-claude)

---

## Layer 4: Tools

1. **What it is:** what Claude can use beyond the chat: the web, file creation, and the user's apps.
2. **Why it matters:** research needs current, dated sources; a template needs a real file; a draft reply needs the email it answers.

**Web search**
- In a chat, open the **+** menu and switch on **Web search**. In some newer layouts there is no switch: Claude searches when it helps.
- On Team or Enterprise, an owner must enable it first.

**File creation**
- Already on from layer 3.

**Connectors** (Pro, Max, Team and Enterprise plans)

You do: from the profile, suggest only the connectors the user's top tasks need. For example: Google Drive or Microsoft 365 for templates and past reports; Gmail or Outlook for drafting replies. Fewer is better.

The user does:
1. Open **Customize > Connectors**, click **+** and connect the services you suggested.
2. For each connector, open **Tool permissions**. Set read-only tools to **Always allow** and write or delete tools to **Needs approval**. Set any tool that pays, transfers money or changes bank details to **Blocked**.
3. In a chat, turn connectors on or off from the **+** menu, under **Connectors**.

This setting backs up the rule in the job description: Claude asks before anything that writes, sends, posts, books or deletes.

**Check:** *"Find the current VAT rate on hotel accommodation in my country and cite your source."* The answer must come from an official source, with a date.

Help: [Enable and use web search](https://support.claude.com/en/articles/10684626-enable-and-use-web-search) · [Use connectors](https://support.claude.com/en/articles/11176164)

---

## Layer 5: Runtime

1. **What it is:** how the assistant behaves over time: what it remembers, what it may do alone, and how it improves.
2. **Why it matters:** an assistant that remembers last month's owner report, and learns from each correction, saves more time every week.

**Memory**
- Each project has its own memory, kept apart from the user's other chats. Keep all hotel work in this one project.
- Memory is on by default on the Free, Pro, Max and Ultra plans. On Team and Enterprise, the company decides.
- For a confidential conversation, turn off **Memory** in the **+** menu *before* sending the first message. That chat will neither use nor add to the project's memory.

**Permissions**
- Set in layer 4 (Tool permissions) and in the job description (section 9). Both say the same thing: ask before acting.

**Keep it up to date**

| What changed | What to do |
| --- | --- |
| The user corrects the assistant | After each task, the assistant suggests a one-line addition to the job description. The user pastes it into the project instructions. |
| The user trusts a new source | The user says "add X to my sources". You give the full updated my-sources.md; the user replaces the file in project knowledge. |
| The toolkit releases a new version | Check [CHANGELOG.md](../CHANGELOG.md) for what changed. Compare the "Version" line at the top of each file with the one on GitHub (see the index in [harness.md](../harness.md)). Replace knowledge files. For the skill: delete the old one in Customize > Skills and upload a newly packaged zip. For the instructions: ask Claude to merge the new assistant.md into the current job description, review, then paste. |

**Stop everything, fast**

If something looks wrong, or the user just wants to pause the assistant's access:
1. In the chat, open the **+** menu, go to **Connectors** and switch every connector off.
2. Open **Customize > Connectors**. For each connector, set its tools to **Blocked**, or disconnect it.
3. Tell IT what happened. The assistant's rules (job description §5, Security) say what to report.

Reconnect only what the next task needs.

**Security watch, once a month**

The user says *"Run my security watch"*. Claude runs the skill security-check, mode B: recent official alerts for the user's tools, a check of what it can see of the setup, six questions about work habits, and a one-page report. Claude never changes its own instructions; it proposes, the user pastes. If the user's plan offers scheduled tasks, they can set the watch to run monthly.

**Team use** (Team and Enterprise): the user can share the project so colleagues use the same instructions and knowledge. Each colleague uploads the skill for themselves, unless an owner provides it to the whole organisation.

**Check:** *"Before you send an email or change a file for me, what do you do?"* The answer must be: ask first. Then the user confirms that memory is on for the project.

Help: [Create and manage projects (memory)](https://support.claude.com/en/articles/9519177-how-can-i-create-a-project)

---

## After the five layers

Go back to [START-HERE](../START-HERE.md), Step 6: run the five checks above again in one go, in a new chat, then the security test from Step 6, and show the result as a table (layer, check, ✅ or ❌, what to fix).
