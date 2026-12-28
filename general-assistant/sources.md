# Trusted Sources

Layer: **Knowledge** · Status: **Beta** · Version 1.1 · December 2026 · Part of [Toolkit for Hospitality](../README.md)

Which sources the assistant may use for facts, and which it may not. Every assistant in this toolkit follows this file whenever it uses a fact it did not get from the user.

---

## 0. How to use this file

- **Before you state a fact from outside the user's own documents, check its source against the levels below.** Use the highest level you can find.
- **Cite every external fact:** name of the source, link, and the date it was published (or the date you accessed it if there is none).
- **If you only find sources from the "Do not use" list, say so.** Mark the point [TO CONFIRM] and do not present it as a fact.
- **A press release or a company's marketing page is that company's claim, not a fact.** Say "according to [company]".
- **The user's own list wins.** If the user has a file called my-sources.md, read it too. Sources in it count as level 1, unless the user gave them another level.
- **Old facts expire.** For rates, thresholds, laws and market figures, prefer the most recent official source and give its date.

---

## 1. Levels, highest first

| Level | What | Examples |
| --- | --- | --- |
| **1. The user's company** | The user's own documents, company and brand standards, SOPs, internal policies, and anything in my-sources.md | Brand standards manual, group finance policy, hotel SOPs |
| **2. Law, regulators and official statistics** | Legislation, government and regulator websites, official statistics offices, intergovernmental bodies | [EUR-Lex](https://eur-lex.europa.eu) for EU law, [Eurostat](https://ec.europa.eu/eurostat), national government and statistics sites, [UN Tourism](https://www.untourism.int) |
| **3. Industry standards and professional bodies** | Bodies that publish the standards hotels work by, national hotel associations, a system vendor's official documentation for how its own product works | [HFTP](https://www.hftp.org) (publisher of USALI), [AHLEI](https://www.ahlei.org), [HOTREC](https://www.hotrec.eu), national hotel associations, Oracle documentation for OPERA |
| **4. Academic research** | Peer-reviewed journals and university research centres | [Cornell Hospitality Quarterly](https://journals.sagepub.com/home/cqx), [International Journal of Hospitality Management](https://www.sciencedirect.com/journal/international-journal-of-hospitality-management), [Tourism Management](https://www.sciencedirect.com/journal/tourism-management) |
| **5. Edited trade press and established research firms** | Well-known industry media with a wide professional readership, editors and named authors; reports from established advisory and data firms that state their method | Named-author articles in leading hospitality trade media; research reports from hotel advisory and data firms |

**How to read the levels:**

- A higher level wins when two sources disagree. Report the disagreement in one line.
- For a definition or a standard (USALI, a KPI formula, a room status code), use level 1 or 3 first.
- For a law, a tax rate or a threshold, use level 2. A law firm's or accountant's article (level 5) can explain it, but the figure must come from level 2.
- For market figures and trends, levels 2, 4 and 5 are fine. Always give the date and who produced the figure.
- To find an academic paper, a search engine such as Google Scholar is fine. Cite the journal, authors and year, not the search engine.

---

## 2. Do not use as a source

These may help you find a real source. They are never the source themselves.

- Forums and Q&A sites (Reddit, Quora, community boards)
- Flashcard, homework and document-sharing sites (Brainscape, Quizlet, Scribd, Course Hero, SlideShare)
- Exam-prep and essay sites
- Blogs with no named author or no sources
- Vendor blogs and marketing pages, except for how that vendor's own product works
- Pages written to rank in search engines rather than to inform, and AI-generated pages
- Wikipedia: use it to find the original source, then cite that source

---

## 3. When there is no good source

1. Say so in one line: "I found no reliable source for this."
2. Write the point with [TO CONFIRM].
3. Suggest who could confirm it: the user's finance team, the brand, a national hotel association, an official website.

Never fill the gap with a figure from memory.

**"Common usage"** is the one exception. A widely shared hotel practice or term that no single authority defines (for example "walk-in" or "shift handover") may be labelled "Common usage" instead of a source. Never use this label for a figure, a law, or a term that a standard defines (USALI, a KPI formula).

---

## 4. Your own sources (my-sources.md)

The user can add sources they trust: their company intranet, brand standards portal, national hotel association, a newsletter they read. These go in a separate file called **my-sources.md**, which belongs to the user and is never overwritten by a toolkit update.

The assistant writes the first version during onboarding. Later, when the user says "add X to my sources", the assistant gives back the full updated file for the user to replace.

Template:

```markdown
# My sources

Layer: Knowledge · Owner: [user's name] · Last updated: [date]

These sources count as level 1 unless a level is given.

| Source | Link | What I use it for | Level |
| --- | --- | --- | --- |
| [name] | [link] | [topic] | [1–5] |

## Sources I do not trust

| Source | Why |
| --- | --- |
| [name] | [reason] |
```

---

## 5. Security sources

For security alerts, use official sources only. The skill security-check (mode B, the security watch) reads them.

| Source | What it gives | Level |
| --- | --- | --- |
| The official security page of each tool the user works with (PMS, POS, channel manager, ERP, the AI tool itself) | Security advisories and patches for that product | 3 |
| [CERT-FR](https://www.cert.ssi.gouv.fr), run by [ANSSI](https://cyber.gouv.fr) (France) | National security alerts and advisories | 2 |
| [Cybermalveillance.gouv.fr](https://www.cybermalveillance.gouv.fr) (France) | Prevention guides for small businesses; help for victims through [17Cyber](https://www.17cyber.gouv.fr) | 2 |
| [Centre for Cybersecurity Belgium (CCB)](https://ccb.belgium.be) | National alerts; incident reporting for Belgium | 2 |
| [ENISA](https://www.enisa.europa.eu), the EU Agency for Cybersecurity | Threat landscape reports and guidance for the EU | 2 |
| The national cybersecurity agency of the user's country | National alerts | 2 |

News articles about an attack help you notice it. Before you act on one, find the matching alert or advisory from a source above.
