---
name: brand-ppt-template
description: Build a reusable PowerPoint template that follows a company or hotel brand, with a slide structure the user chooses, and keep it consistent across revisions. Use when the user asks for a presentation template, a branded deck, a slide master, or a recurring report format such as an owner report or budget review.
---

# Skill: Brand presentation template

Layer: **Methods** · Status: **Beta** · Version 1.1 · December 2026 · Part of the Hospitality General Assistant ([Toolkit for Hospitality](https://github.com/reighly-cant-frontflip/Toolkit-for-hospitality))

This skill works on its own. Its folder holds three files: SKILL.md (this file), brand-brief.md and examples/hotel-demo.md.

**Goal:** a presentation template the user can reuse for months. It follows their brand, uses a slide structure they chose, and stays the same from one version to the next unless they approve a change.

**Output:** a Brand Spec, a Slide Library, a Deck Recipe, then the template itself (a .pptx/.potx file, or a build sheet if this tool cannot create files).

Work through the six steps in order. Stop for the user's approval where it says **Checkpoint**.

---

## Step 1: Collect the brand

Ask the user for whatever they have, best first:

1. Their company's official brand guidelines (PDF).
2. An existing approved presentation or template (.pptx or .potx).
3. Logo files.
4. The company website, if you can read it.

If they have nothing, run the short interview in [brand-brief.md](brand-brief.md).

Use only material the user provides or is entitled to use. If they ask for the look of another company, explain that you can build an original template inspired by a general style instead.

## Step 2: Write the Brand Spec

Turn the material into one short document with these sections:

- **Colours:** each colour with a role and a hex code. At least: primary, secondary, accent, text, background, positive, negative, neutral. Give the order for chart series.
- **Typography:** heading font and body font, with a fallback for each (for example a system font). A size scale for 16:9 slides: title, subtitle, body, table, footnote.
- **Layout:** 16:9 format, margins, grid, where the logo, page number, date and confidentiality label go.
- **Tables and charts:** header style, row lines, number alignment (right-aligned, same decimals per column), how negative variances appear, units in headers.
- **Imagery and icons:** style and do's and don'ts.
- **Do / Don't:** five lines each.

Check readability: body text against its background should reach a contrast ratio of at least 4.5:1. Flag any brand colour that fails, and say where it can still be used (large titles, lines, shapes).

If a brand font is not available on the user's computers, keep it in the spec and name the substitute that will be used, so nobody is surprised.

**Checkpoint:** show the Brand Spec. Ask the user to confirm or correct it.

## Step 3: Agree the Slide Library

Propose the layouts the template will contain. Start from this hospitality library and let the user add, remove or rename:

| Layout | Use |
| --- | --- |
| Cover | Title, subtitle, date, hotel or company name |
| Agenda | Up to six sections |
| Section divider | Section title, optional one-line message |
| Key message | One statement and up to three supporting points |
| KPI summary | Four to six figures with comparison (for example Occupancy, ADR, RevPAR, GOP vs budget and last year) |
| Table | Financial tables such as a P&L or budget vs actual |
| Chart and commentary | One chart on the left, three bullets of analysis on the right |
| Two columns | Comparison, before / after, options |
| Timeline | Plan, milestones, project status |
| Image and text | Property, room, venue or project visuals |
| Closing | Next steps, contacts |

**Checkpoint:** confirm the final list of layouts.

## Step 4: Agree the Deck Recipe

A Deck Recipe is the order of slides for one recurring presentation. The user can save several recipes on one template. Examples:

- **Monthly owner report:** Cover, Key message, KPI summary, Table (P&L vs budget and last year), Chart and commentary (revenue drivers), Chart and commentary (cost drivers), Timeline (capex and projects), Closing.
- **Budget review:** Cover, Agenda, Key message, Table (budget by department), Chart and commentary (assumptions), Two columns (risks and opportunities), Closing.
- **GM briefing:** Cover, KPI summary, Key message, Two columns (wins and issues), Timeline (next 30 days).

Ask which presentation they make most often and write its recipe with them. Slide titles in reports should state the message ("Rooms revenue 4% above budget, driven by ADR"), not the topic ("Rooms revenue").

**Checkpoint:** confirm the recipe.

## Step 5: Build the template

Choose the path that matches what this tool can do:

**A. You can create files** (for example code execution or file creation is available):
- Build a .pptx with one slide layout per Slide Library entry, named exactly like the library.
- Set the brand colours and fonts in the theme, not slide by slide, so new slides inherit them.
- Use placeholders, not loose text boxes, so the user can type into them.
- Add one example slide per layout, filled with clearly marked sample content or the user's own content.
- Tell the user to save it in PowerPoint as a template: File > Save As > PowerPoint Template (.potx).
- Say plainly if fonts could not be embedded and which substitute will appear.

**B. You cannot create files:** write a build sheet the user follows in PowerPoint in about 30 minutes:
- Open View > Slide Master.
- Set the theme colours and fonts (Colors and Fonts menus on the Slide Master tab) from the Brand Spec.
- For each layout: name, placeholders, position and size in cm, font size, colour.
- Then save as a PowerPoint Template (.potx).
- After that, give the content of each slide of the Deck Recipe as text, ready to paste.

**C. Hotel groups:** if the user works for or reports to a hotel group, point them to the companion library [hotel-ppt-designer](https://github.com/reighly-cant-frontflip/hotel-ppt-designer): ready-made, unofficial styles for Accor, IHG and Marriott, plus owner, budget, GM and project report templates.

## Step 6: Revise without breaking the template

The template will change. Keep it stable:

- Every new version keeps the same layouts, names, order, colours and fonts as the previous one. Only the content changes.
- A structural change (new layout, new colour, new order) is proposed first and applied only after the user approves it.
- Keep a change log at the end of the Brand Spec: version, date, what changed, who approved.
- With each revision, list what changed in one line per change.

---

## Final check before handing over

- [ ] Colours, fonts and logo placement match the Brand Spec.
- [ ] Body text contrast is at least 4.5:1, or the exception is flagged.
- [ ] Every layout in the Slide Library exists and is named the same way.
- [ ] Numbers are right-aligned with consistent decimals and units in headers.
- [ ] Sample content is marked as sample. No invented figures are presented as real.
- [ ] Font substitutions and anything you could not do are listed for the user.

See a worked example: [Hôtel Démo](examples/hotel-demo.md).
