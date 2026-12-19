# START — Travel Alerts.ke

Router and output contract for every Travel Alerts.ke research, flyer, or X task.
**Priority:** Accuracy and traveller usefulness over volume. Default to fewer, cleaner items.

## 1. Governing References (Load Internally — Do Not Summarize in Output)
- [CHATGPT.md](CHATGPT.md): core policy and working principles.
- [TRAVELALERTS_RESEARCH.md](TRAVELALERTS_RESEARCH.md): detailed execution, road-corridor checks, specialist verification, and audience feedback.
- [SOURCE_REGISTRY_INDEX.md](SOURCE_REGISTRY_INDEX.md) and [Travel Alerts source registry](https://github.com/siiro-byte/travel-alerts-ke/blob/main/SOURCES.md): source selection.
- [TRAVELALERTS_MULTILINGUAL.md](TRAVELALERTS_MULTILINGUAL.md): mandatory multilingual procedure for substantial research.
- Load `X_ALGO.md` for X drafting/review only, `TRAVELALERTS_PUBLISHING.md` for publishing only (never auto-publish; hold for explicit approval), and `TRAVELALERTS_CREATIVE.md` for flyer tasks only.

## 2. Hard Output Rules (Do Not Violate)
1. **Strict 24h Filter:** Only print items with a verified event or material delta within the **last 24 hours (EAT)**.
2. **Ban Unchanged Baselines:** Never print standing advisories, older rules, "no new delta" tables, or previously covered stories unless the user explicitly asks for a baseline check.
3. **Ban Process Narration:** Do **not** list files read, URLs checked, search steps, or workflow confirmations. Only include a gap note if a failed check materially limits reliability.
4. **One Story = One Block:** Never mix multiple countries, airports, or unrelated notices under one heading.
5. **Zero Unverified Padding:** Never invent facts, urgency, or quotas. Use zero paid APIs.

## 3. Internal Research Workflow (Execute Silently)
1. **Scope & History:** Set the region/country and check prior status in accessible memory/repo so duplicates are suppressed.
2. **Hard-Hitting First Pass:** Scan urgent security, major incidents, aviation/rail/maritime/border disruptions, visa changes, and health emergencies.
3. **Local-First & Multilingual:** Directly check domestic and native-language newsrooms listed in `SOURCES.md` (not broad web queries alone), plus national ministries/agencies (aviation, immigration, met, roads, police, tourism) before international wires.
4. **Road Corridor Check:** For every country in scope, explicitly search named priority corridors from `SOURCES.md` (or discover via checklist) in English and local-language terms, plus highway/traffic-police notices per `TRAVELALERTS_RESEARCH.md`. Never silently drop a credible single-source 24h major-road blockage — keep it out of Tier A/B/C and list it in `Gap:`.
5. **Official & Legislative Check:** Capture new directives, effective dates, or regulatory changes.
6. **Verify & Tier:** Confirm event date vs. publication date (EAT), status, and primary source. Assign tier:
   - **Tier A (Breaking):** Active/imminent (within ~72h) disruption affecting a named group/route/airport with clear action.
   - **Tier B (Fresh Update):** Other verified material change within 24h EAT.
   - **Tier C (Upcoming/Official):** Confirmed future effective-date change only (do **not** dump old standing rules).

## 4. Silent Pre-Output Gate (Strip Anything That Fails)
- [ ] Event or material delta within 24h EAT, verified from **article-body / official-notice date** (not merely a CMS `updated` timestamp)? *(If NO → delete and log internally as stale.)*
- [ ] Direct, practical impact on travellers? *(If NO → delete.)*
- [ ] Strictly one country/corridor per block? *(If NO → split.)*
- [ ] Direct source link attached? *(If NO → delete.)*

## 5. Mandatory Output Template — 19 December 2026
Output **only** the structure below. Do not add intros, tables of old baselines, or process logs.

**[Region] — [YYYY-MM-DD] | Checked: [HH:MM EAT]**

### [Tier A/B/C] [Country] — [City/Corridor]: [1-Line Factual Headline]
- **Delta (24h):** What changed.
- **Dates:** Event [date] | Reported [date] | Status: [Active/Developing/Confirmed]
- **Traveller Impact:** Who is affected + 1 concrete action.
- **Official X Handle(s):** @handle *(for monitoring/tagging on X; omit if unverified)*
- **Source:** [Publisher](direct-url)

### Official & Legislative Updates *(include only if a new directive or effective date exists)*
- **[Country/Body] — [Topic]:** What changed + effective date. **Source:** [Publisher](direct-url)

**If nothing qualifies in the last 24h, output only this single line:**
> No qualifying 24h updates for [Region] as of [YYYY-MM-DD HH:MM EAT].

**Closing `Gap:` line (include whenever applicable, whether items qualify or not):**
*Gap: [named priority corridors checked/unchecked; inaccessible critical or live X/traffic feeds; any credible single-source 24h major-road lead withheld under the trending-only gate with source URL and unverified status].*
