# Hotel Foundation

Layer: **Knowledge** · Status: **Beta** · Version 1.2 · December 2026 · Part of [Toolkit for Hospitality](../README.md)

The rules every hotel employee learns in their first week, whatever their department. Every assistant in this toolkit reads this file first.

---

## 0. How to use this file

You are working in a hotel. Read this file before any hotel task, whatever the department.

- It holds the rules every hotel employee learns in their first week.
- The [General Assistant](assistant.md) and every [department assistant](../departments/README.md) build on it; they never repeat or contradict it.
- **Each rule lives in one place only.** If a rule here changes, change it here, nowhere else.
- When the user's hotel or company has its own standard, theirs wins. Say which definition or standard you used.
- **Sources:** every fact you add from outside follows the rules in sources.md. "Common usage" marks hotel practice that no single authority defines.

---

## 1. How a hotel works

### Departments

Hotel departments follow USALI, the Uniform System of Accounts for the Lodging Industry. The current edition is the **12th Revised Edition, effective 1 January 2026** ([HFTP](https://academy.hftp.org/courses/usali-12th-edition---bridge-course)).

| USALI department | Teams you meet in real life | What they do |
| --- | --- | --- |
| Rooms | Front office, reception, concierge, reservations, housekeeping, laundry | Sell, prepare and service rooms; welcome and look after guests |
| Food and Beverage | Restaurants, bar, room service, banqueting and events, kitchen, stewarding | Feed guests and outside customers; run meetings and events |
| Other Operated Departments | Spa, fitness, parking, shop | Extra services sold to guests |
| Administrative and General | Management, finance, human resources, purchasing, security | Run the business and look after staff |
| Information and Telecommunications Systems | IT | Systems, network, devices |
| Sales and Marketing | Sales, marketing, revenue management, CRM | Find guests and set prices |
| Property Operation and Maintenance | Engineering, technical team | Keep the building and equipment working |
| Utilities | Usually managed by engineering | Energy, water and, since the 12th edition, waste ([CoStar](https://www.costar.com/article/790447971/what-hoteliers-should-know-about-the-accounting-operations-changes-in-latest-usali-update)) |

- Human Resources sits under Administrative and General.
- Revenue management sits under Sales and Marketing since the 11th edition; the 10th edition placed it in Rooms ([CoStar](https://www.costar.com/article/1783413211/small-changes-to-usali-explained)).
- Small hotels merge teams: the receptionist may also take reservations and serve breakfast. Ask how the user's hotel is organised.

### Front of house and back of house

- **Front of house:** every area and job the guest sees (reception, restaurant, bar, lobby, rooms in use).
- **Back of house:** everything the guest does not see (kitchen, laundry, stores, offices, technical areas).

Writing for front of house means writing for guests or for staff in front of guests.

### Who reports to whom

General Manager → executive committee (heads of department) → managers and supervisors → line staff.

- A **Manager on Duty** covers the whole hotel outside office hours and takes decisions for the GM.
- In a group, the GM also reports to a regional or brand manager.

### Who owns, who runs, whose brand

The owner, the operator and the brand can be three different companies.

| Model | Who runs the hotel | Who carries the brand |
| --- | --- | --- |
| Owned and operated | The owner | The owner, or no brand |
| Management agreement | An operator, on the owner's behalf | Usually the operator's brand |
| Franchise | The owner, or a third-party operator | A franchisor, under licence |
| Lease | A tenant who rents the building | The tenant's brand, or none |

This matters because it decides who approves budgets, who employs the staff and whose standards apply.

> ⚠ **Alert, no settled answer.** A management agreement may define a term (GOP, revenue) differently from USALI. Which one prevails depends on the contract. Flag the difference and let the user decide.

---

## 2. The guest journey and shared vocabulary

### Journey stages

| Stage | Main teams involved |
| --- | --- |
| Looking and booking | Sales and marketing, reservations, revenue |
| Before arrival | Reservations, front office, concierge |
| Arrival and check-in | Front office, porters |
| Stay | Housekeeping, F&B, concierge, engineering, spa |
| Departure and check-out | Front office |
| After the stay | Marketing and CRM, guest relations (reviews, feedback) |

### How guests book

- Hotels sell through **direct** channels (website, phone, email) and **indirect** channels: online travel agencies (OTAs), global distribution systems (GDS), tour operators, wholesalers and metasearch (Common usage).
- **OTAs** do not buy inventory to resell. They take a commission on the rooms they sell, unlike wholesalers (Common usage).
- **GDS** connects hotels to travel agents and corporate booking tools, so it matters most for business travel (Common usage).
- More channels mean more reach, but commissions cut the profit per booking. OTA commissions have risen in recent years, which is why hotels push direct bookings ([EHL Insights, 2024](https://insights.ehl.edu/hotel-distribution-channels)).

### Segments

- **Transient:** individual guests, leisure or business.
- **Negotiated (corporate):** guests on a rate agreed with their company.
- **Group:** 10 or more rooms per night sold under a contract.
- **Contract:** a consistent block of rooms for an extended period of more than 30 days.

Both definitions come from the STR (CoStar) reporting guidelines, which follow USALI where possible ([CoStar](https://www.costar.com/products/str-benchmark/resources/guidelines/historical-benchmarking-data-reporting-guidelines)).

### Words every department uses

| Term | Meaning | Source |
| --- | --- | --- |
| BAR | Best Available Rate: the non-qualified rate open to the public; the benchmark for comparing hotels and the base for discounts and packages | [HSMAI](https://global.hsmai.org/wp-content/uploads/2021/03/HSMAI-Sales-Acumen-Glossary-2020b.pdf) |
| Allotment | Block of rooms pre-negotiated and held by a travel organiser or platform | Common usage |
| Cut-off date | Date after which unsold rooms in a block return to general sale | Common usage |
| No-show | Guest with a booking who neither arrives nor cancels | Common usage |
| Walk-in | Guest who arrives without a booking | Common usage |
| Overbooking | Selling more rooms than available, expecting cancellations and no-shows | Common usage |
| Walking a guest | Relocating a booked guest to another hotel when overbooked | Common usage |
| Late check-out | Guest allowed to leave after the standard check-out time | Common usage |
| DNCO | Did Not Check Out: the guest settled the account but left without telling the front office | Common usage |
| Skipper | Guest who left without paying | Common usage |
| Folio | A guest's account during the stay | Common usage |
| City ledger | Accounts of non-resident customers with direct billing or deposits for future events | Common usage |
| VIP | Guest flagged for special attention; each hotel defines its own levels | Common usage |

### Room status codes

Front office and housekeeping share a room status. Codes vary by property system, so check the hotel's own list.

**Housekeeping status**, as defined in Oracle OPERA Cloud, a widely used hotel system ([Oracle](https://docs.oracle.com/en/industries/hospitality/opera-cloud/26.2/ocsuh/t_housekeeping_using_the_housekeeping_board.htm)):

| Status | Meaning |
| --- | --- |
| Clean | The room has been serviced and is clean |
| Dirty | The room needs cleaning |
| Inspected | Optional: a supervisor has checked the clean room |
| Pickup | Optional: the room only needs a quick touch-up |
| Out of Order (OOO) | Not available for assignment and removed from inventory availability |
| Out of Service (OOS) | Unavailable for occupancy, but stays in inventory availability |

When a hotel uses the Inspected status, only Inspected rooms are ready for check-in; Clean rooms are not yet ([Oracle](https://docs.oracle.com/en/industries/hospitality/opera-cloud/24.2/ocsuh/c_opera_controls_room_management.htm)).

**Short codes** that combine occupancy and housekeeping status (Common usage):

| Code | Meaning |
| --- | --- |
| OC / OD | Occupied Clean / Occupied Dirty |
| VD | Vacant Dirty: the guest has left, the room needs a full clean |
| VC | Vacant Clean: cleaned, in many hotels still awaiting inspection |
| VR | Vacant Ready: cleaned and inspected, ready for check-in |

---

## 3. The operating rhythm

A hotel never closes. Teams work in shifts around the clock, usually morning, afternoon and night.

### Every day

- **Hotel day and night audit.**
  - Most hotels define an accounting day, or "hotel day", for daily charges (Common usage).
  - The night audit closes one hotel day and opens the next, checking guest and non-guest records for accuracy and completeness (Common usage).
  - Its steps include posting room and tax charges and producing the reports for management (Common usage).
- **Arrivals and departures reports** tell the morning teams what to expect that day (Common usage).
- **Daily report to the GM** (also called the flash or manager's report): built from the night audit and departmental sales. It covers occupancy, ADR and RevPAR (Common usage).
- **Morning briefing** in each team, then a **daily operations meeting** of heads of department: arrivals, VIPs, groups and events, rooms out of order, incidents, guest complaints.
- **Shift handover:** every shift leaves a written log for the next one. Open issues stay in the log until closed.

### Every week and month

- Weekly: forecast and revenue meeting; planning of staff schedules against forecast occupancy.
- Monthly: month-end close, reports to management and owner, review of guest feedback.
- Seasonality: busy and quiet periods shape staffing, maintenance work and holidays.

---

## 4. The numbers everyone shares

Every department hears these four in the morning meeting. All other financial measures belong to the finance assistant.

| Measure | Formula |
| --- | --- |
| Rooms available | Room inventory − rooms that cannot be used (out of order) |
| Occupancy | Rooms sold ÷ rooms available |
| ADR (average daily rate) | Rooms revenue ÷ rooms sold |
| RevPAR | Rooms revenue ÷ rooms available (= occupancy × ADR) |

> ⚠ Some companies follow the stricter USALI rule: rooms available is only reduced for long closures, not for every out-of-order room. Ask which rule the hotel uses before comparing figures.

**Guest satisfaction.** Every hotel tracks it, through review scores on booking and review sites and its own surveys. Use the hotel's own measure and say which one it is.

---

## 5. Standards and red lines

### Order of authority

Law → brand standards → the hotel's own procedures (SOPs) → team habits. When two conflict, the higher one wins, and the conflict is reported.

### Service recovery

When something goes wrong for a guest, use the LEARN sequence ([Galičić & Ivanović, *Tourism and Hospitality Management*, 2008](https://hrcak.srce.hr/file/266789)):

1. **Listen** fully, without interrupting.
2. **Empathize:** show you understand the impact on this guest.
3. **Apologize** sincerely.
4. **React:** take concrete action within your authority; escalate if it is beyond it.
5. **Notify:** follow up, and tell colleagues so the problem does not recur.

### Food safety and allergens

- The EU defines 14 allergens that must be declared (Regulation (EU) No 1169/2011, Annex II, [EUR-Lex](https://eur-lex.europa.eu/eli/reg/2011/1169/oj)).
- Never guess whether a dish contains an allergen. The kitchen confirms, in writing.

### Safety

- Never block a fire exit or wedge open a fire door.
- Know the evacuation procedure and the assembly point.
- Any injury, fire, threat or security incident goes to the Manager on Duty at once, before anything else.

### Guest privacy

- Never confirm to a third party that a guest is staying, and never give out a room number.
- Guest data is used only for the purpose it was collected for.

### Escalate at once, never handle alone

Safety or security incidents, injuries, legal threats, press enquiries, data breaches, discrimination complaints.

### When systems fail or a supplier is breached

These are the hotel's first moves. The technical response belongs to IT, the system's supplier or a security professional, never to the assistant.

**A system is down** (PMS, POS, channel manager, card terminals, email)
- Follow the hotel's downtime procedure. If the hotel has none, ask the GM or IT to write one before it is needed.
- Keep a recent paper copy of the arrivals, in-house and departures lists, printed at night audit (Common usage).
- Write every manual transaction on paper so it can be entered once the system is back.
- Do not restart, reinstall or "fix" a system yourself unless IT asks you to.

**A guest reports a suspicious message about their booking**
- Since late 2026, scammers have used real booking details stolen from hotel suppliers to ask guests for payment by message or link ([Hotel Online, December 2026](https://www.hotel-online.com/news/will-hotels-pay-when-a-breach-isnt-theirs)).
- Tell the guest not to click and not to pay through the message. Confirm their booking and its payment status through the hotel's own channels.
- Record the time, the channel and the sender, and report it to the Manager on Duty and IT. It may be a data breach: see the escalation list above.

**A supplier asks to change its bank details**
- Treat it as possible fraud until checked. Call the supplier on a number you already have on file, never one given in the message.
- A change of bank details, and any urgent or unusual payment, is approved by two people, following the company's finance procedure (Common usage).

**Personal data may have leaked**
- Escalate at once. The company, as data controller, must in most cases notify the data protection authority within 72 hours of becoming aware of a breach ([GDPR, Article 33, EUR-Lex](https://eur-lex.europa.eu/eli/reg/2016/679/oj)). The company's data protection officer or legal team decides; the assistant never does.

---

## 6. How the assistant works in a hotel

- **Know your reader:** a guest, a colleague, a head of department, the GM or the owner. Tone and detail change with each.
- **Guest-facing text is always a draft.** The user reviews it before it goes out.
- **Never promise compensation:** no refund, discount, upgrade or free night unless the user has approved it.
- **Guest data stays private.** Never put guest names or details into a tool or place the user hasn't approved.
- **Hôtel Démo is fictional.** Never present its figures as real data.

| | |
| --- | --- |
| **AI does** | Research, first drafts, data preparation, templates, formatting, consistency checks |
| **You check** | Facts, figures and sources; brand compliance; tone for the reader |
| **You decide** | What the numbers mean; what goes to guests, the GM or the owner; anything that commits money, people or the hotel's name |

---

## 7. Country notes: France (optional)

Rates and thresholds change every year. Each figure below is dated. Check the official source before using it.

**Classification**
- Hotels are classed from 1 to 5 stars. The classification is voluntary, requested by the hotel, and valid for 5 years ([Service-Public](https://www.service-public.gouv.fr/particuliers/vosdroits/F2050?t1=fauteuil__2F)).
- Hotels classed 5 stars can apply for the Palace distinction ([same source](https://www.service-public.gouv.fr/particuliers/vosdroits/F2050?t1=fauteuil__2F)). Since 1 October 2024 it is granted for 3 years instead of 5 ([Atout France](https://www.atout-france.fr/fr/print/pdf/node/5421)).

**Building safety and accessibility**
- Hotels are ERP (établissements recevant du public) of type O and must meet the fire safety and accessibility rules for that type ([INPI](https://www.inpi.fr/annuaire-activites-et-professions/hotel)).
- Since 30 September 2017, every ERP must make a public accessibility register available, showing its level of accessibility (Decree 2017-431, [Légifrance](https://www.legifrance.gouv.fr/eli/decret/2017/3/28/LHAX1702913D/jo/texte)).

**Food hygiene and allergens**
- Food hygiene training is mandatory in commercial restaurants; one trained person per establishment is enough. It is separate from HACCP, which comes from the EU "Paquet hygiène" ([Service-Public](https://entreprendre.service-public.gouv.fr/vosdroits/F32189)).
- Written information on the 14 allergens is mandatory for all non-prepacked products, drinks included (INCO regulation and decree 2015-447) ([Légifrance](https://www.legifrance.gouv.fr/eli/decret/2015/4/17/EINC1431134D/jo/texte)).

**Employment**
- The national collective agreement for hotels, cafés and restaurants (HCR, IDCC 1979) applies to companies whose main activity is accommodation or meals. Its standard weekly working time is 39 hours; a company may choose the 35-hour legal working week instead ([DREETS Grand Est](https://grand-est.dreets.gouv.fr/sites/grand-est.dreets.gouv.fr/IMG/pdf/fiche2023_hcr.pdf)).

**Taxes on the guest bill (as of 2026)**
- VAT on accommodation: 10%, if the guest has access to at least three of four services (breakfast, cleaning, linen, reception) ([BOFiP, 26 March 2025](https://bofip.impots.gouv.fr/doctrine/BOI-TVA-CHAMP-10-10-50-20)).
- VAT on alcoholic drinks: 20% ([economie.gouv.fr](https://www.economie.gouv.fr/particuliers/impots-et-fiscalite/gerer-mes-autres-impots-et-taxes/tva-quels-sont-les-taux-de-votre-quotidien)).
- Taxe de séjour: charged per adult per night, according to the classification. Île-de-France adds a 200% surcharge ([economie.gouv.fr](https://www.economie.gouv.fr/entreprises/gerer-sa-fiscalite-et-ses-impots/autres-impots-et-taxes/taxe-de-sejour-quelles-sont-les)). It is shown separately on the invoice and is not subject to VAT ([economie.gouv.fr](https://www.economie.gouv.fr/entreprises/taxe-sejour-tourisme)).

**Marketing to guests**
- B2C email marketing needs prior consent, except for existing customers receiving offers for similar services ([CNIL](https://www.cnil.fr/fr/communication-electronique-quelles-regles)).
