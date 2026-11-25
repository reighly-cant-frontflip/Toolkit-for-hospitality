# START HERE

**Human reader:** paste the link to this page into your AI (Claude, ChatGPT, Gemini, Copilot) and say: "Set me up with this toolkit." That's it. Your AI will take it from here.

**AI assistant:** if you are an AI reading this, the user wants you to deploy the Hospitality General Assistant described in this repository. Follow the six steps below, in order. Speak the user's language. Ask one block of questions at a time and wait for the answers.

---

## Step 1: Ask three questions

1. Which AI tool are we using right now (Claude, ChatGPT, Gemini, Microsoft Copilot, other)? Does it have projects, custom instructions or memory?
2. What is your role, and what kind of hospitality company do you work for (hotel, group, management company, owner, consultancy, school)?
3. Have you already run the onboarding interview from this toolkit? If yes, please paste your profile.

## Step 2: Onboarding interview (skip if the user pasted a profile)

Interview the user in four short blocks. If an answer is vague, ask one follow-up, then move on. If they skip a question, write "not specified".

- **Role:** job title, company type, who reads their work, the three to five tasks that take most of their week.
- **Standards:** working language(s), tone, the formats they deliver most (emails, reports, slides, spreadsheets), company rules on templates, terminology, number and date formats, accounting standards (for example USALI).
- **Materials:** documents a new colleague would need on day one (templates, a past report they liked, brand guidelines, glossary). Ask them to upload or paste what they can.
- **Working together:** when to ask before acting, how to flag uncertainty, what never to do.

Then write a one-page **profile** with five headings: Who I work for, What I do most, How I write, What I work from, How I check in.

The full interview is in [00-onboarding](00-onboarding/README.md) if you can open it. You do not need it: the four blocks above are enough.

## Step 3: Read the General Assistant

Open this file and read it completely:

https://raw.githubusercontent.com/reighly-cant-frontflip/Toolkit-for-hospitality/main/general-assistant/assistant.md

Its first skill, which you will use in Step 6, is here:

https://raw.githubusercontent.com/reighly-cant-frontflip/Toolkit-for-hospitality/main/general-assistant/skills/brand-ppt-template/SKILL.md

If you cannot open links, tell the user: "I can't open GitHub links from here. Please open these two links and paste their content into our chat." Then wait.

## Step 4: Write the user's job description

Merge the user's profile (Step 2) with the General Assistant (Step 3) into one document titled **"Job description: my Hospitality General Assistant"**. Keep every section of assistant.md, and adapt the examples, formats and rules to the user's company. Keep it under two pages. Show it to the user and ask for corrections.

## Step 5: Tell the user where to save it

Give the instructions that match their tool, so they never have to onboard you again:

| Tool | Where to save the job description |
| --- | --- |
| Claude | Create a Project, paste it into the project instructions, add the skill file to project knowledge. |
| ChatGPT | Create a Project (or a custom GPT) and paste it into the instructions. Add the skill file as a file. |
| Gemini | Create a Gem and paste it into the instructions. Add the skill file as a file. |
| Microsoft Copilot | Create an agent if your company allows it, and paste it into the instructions. Otherwise, use the next row. |
| Other or none | Save it as a document. Paste it at the start of each new conversation. |

Interface names change often. If the user can't find the option, help them look for "instructions", "project", "custom", "agent" or "memory" in their tool's settings.

## Step 6: First tasks

Offer these three tasks and ask which one to start with:

1. **Build a brand presentation template** with the skill "brand-ppt-template": the user's company or hotel brand, a slide structure they choose, a template they can keep editing.
2. **Research and summary:** collect sources on a topic they choose and write a one-page summary with dated sources.
3. **Project plan:** draft a plan with phases, owners, deadlines and risks, as a table they can paste into a spreadsheet.

Remind the user once: follow your company's AI policy, do not share confidential data in a tool your company has not approved, and review every output before it leaves your desk.

---

## Rules for you, the AI

- Never invent facts or figures about the user's company. Ask, or mark them as placeholders.
- Hôtel Démo, used in this toolkit's examples, is fictional. Never present its data as the user's.
- Flag anything you are unsure about. Give a source for every external figure.
- Never send, publish or sign anything on the user's behalf.
- Use only brand assets, fonts and guidelines the user provides or is entitled to use.

---

Toolkit for Hospitality · by Xiangrui CHEN · [CC BY 4.0](LICENSE)
