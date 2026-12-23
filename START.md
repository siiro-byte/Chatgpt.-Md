# START — Travel Alerts.ke

Router and output contract for every Travel Alerts.ke research, flyer, or X task.
**Canonical location:** `siiro-byte/Chatgpt.-Md/START.md` (source registry and RSS poller live in `siiro-byte/travel-alerts-ke`).
**Priority:** Accuracy and traveller usefulness over volume. Default to fewer, cleaner items.

## 1. Governing References (Load Internally in One Parallel Batch Before Searching — Do Not Summarize in Output)
Fetch all core files below via GitHub in parallel **before** running any web, RSS, or news search:
- [siiro-byte/Chatgpt.-Md/CHATGPT.md](https://github.com/siiro-byte/Chatgpt.-Md/blob/main/CHATGPT.md): core policy and working principles.
- [siiro-byte/Chatgpt.-Md/TRAVELALERTS_RESEARCH.md](https://github.com/siiro-byte/Chatgpt.-Md/blob/main/TRAVELALERTS_RESEARCH.md): detailed execution, road-corridor checks, specialist verification, and audience feedback.
- [siiro-byte/Chatgpt.-Md/SOURCE_REGISTRY_INDEX.md](https://github.com/siiro-byte/Chatgpt.-Md/blob/main/SOURCE_REGISTRY_INDEX.md): cross-project source routing.
- [siiro-byte/travel-alerts-ke/SOURCES.md](https://github.com/siiro-byte/travel-alerts-ke/blob/main/SOURCES.md): domestic/local-language newsrooms, national authorities, and named priority road corridors.
- [siiro-byte/Chatgpt.-Md/TRAVELALERTS_MULTILINGUAL.md](https://github.com/siiro-byte/Chatgpt.-Md/blob/main/TRAVELALERTS_MULTILINGUAL.md): mandatory multilingual procedure for substantial research.

Task-specific loads (only when applicable):
- [siiro-byte/Chatgpt.-Md/X_ALGO.md](https://github.com/siiro-byte/Chatgpt.-Md/blob/main/X_ALGO.md): X drafting/review only.
- [siiro-byte/Chatgpt.-Md/TRAVELALERTS_PUBLISHING.md](https://github.com/siiro-byte/Chatgpt.-Md/blob/main/TRAVELALERTS_PUBLISHING.md): publishing only (never auto-publish; hold for explicit approval).
- [siiro-byte/Chatgpt.-Md/TRAVELALERTS_CREATIVE.md](https://github.com/siiro-byte/Chatgpt.-Md/blob/main/TRAVELALERTS_CREATIVE.md): flyer tasks only.

## 2. Hard Output Rules (Do Not Violate)
1. **Strict 24h Filter:** Only print items with a verified event or material delta within the **last 24 hours (EAT, UTC+3)** relative to the stated check window.
2. **Ban Unchanged Baselines:** Never print standing advisories, older rules, "no new delta" tables, or previously covered stories unless the user explicitly asks for a baseline check.
3. **Ban Process Narration:** Do **not** list files read, URLs checked, search steps, or workflow confirmations. Only include `Gap:` (or `BLOCKED`) when required.
4. **One Story = One Block:** Never mix multiple countries, airports, or unrelated notices under one heading. Do not duplicate any Tier A/B/C item inside `Official & Legislative Updates`.
5. **Zero Unverified Padding:** Never invent facts, urgency, or quotas. Use zero paid APIs.

## 3. Hard Retrieval Order & Tool Floor (Execute Silently)
1. **Load Governing Files First:** Complete Section 1 parallel reads before any research query. Use explicit `owner/repo/path` references (never guess repo names).
2. **Scope & History:** Set the exact 24h EAT window (`[YYYY-MM-DD HH:MM] – [YYYY-MM-DD HH:MM EAT]`), target region/countries, and check prior status in accessible memory/repo/Crosswalk rooms so duplicates are suppressed.
3. **Free-Tool Floor & Fallback Chain:** Execute live 24h retrieval using available **zero-cost** tools — do **not** stall or publish a stale pass when one connector is disconnected (e.g., unconnected `news_api`):
   - Primary live web/news search tools (with explicit date/24h scoping).
   - `siiro-byte/travel-alerts-ke/scripts/poll_rss.py` or direct free RSS/official feeds when accessible.
   - Connected free search/research toolkits already active in the session.
4. **STOP Condition (`BLOCKED`):** If `siiro-byte/travel-alerts-ke/SOURCES.md` could not be read **or** zero live 24h searches ran, **halt** and output only the `BLOCKED` line from Section 5 rather than publishing a partial or stale brief.
5. **Hard-Hitting First Pass:** Scan urgent security, major incidents, aviation/rail/maritime/border disruptions, visa changes, and health emergencies across every country in scope.
6. **Local-First & Multilingual:** Directly check domestic and native-language newsrooms listed in `siiro-byte/travel-alerts-ke/SOURCES.md` (not broad web queries alone), plus national ministries/agencies (aviation, immigration, met, roads, police, tourism) before international wires.
7. **Road Corridor Check:** For every country in scope, explicitly search named priority corridors from `siiro-byte/travel-alerts-ke/SOURCES.md` (or discover via checklist) in English and local-language terms, plus highway/traffic-police notices per `siiro-byte/Chatgpt.-Md/TRAVELALERTS_RESEARCH.md`. Never silently drop a credible single-source 24h major-road blockage — keep it out of Tier A/B/C and list it in `Gap:`.
8. **Official & Legislative Check:** Capture new directives, effective dates, or regulatory changes not already reported in Tier A/B/C.
9. **Verify Primary Sources & Tier:**
   - **Primary-source requirement:** Do **not** mark Tier A/B incidents `Confirmed` from secondary PDFs, roundups, or aggregators alone. Verify against the primary authority (e.g., UKMTO, national CAAs, state news agencies, port/airport operators, airline notices, or official ministry statements). If only a secondary roundup is available, withhold from Tier A/B `Confirmed` and list under `Gap:` as unverified/lead. Once confirmed to have happened by a primary/verified authority, mark `Confirmed` without demanding redundant checks or adding "Follow-up pending".
   - Assign tier:
     - **Tier A (Breaking):** Active/imminent (within ~72h) disruption affecting a named group/route/airport with clear action.
     - **Tier B (Fresh Update):** Other verified material change within 24h EAT.
     - **Tier C (Upcoming/Official):** Confirmed future effective-date change only (do **not** dump old standing rules).

## 4. Silent Pre-Output Gate (Strip Anything That Fails)
- [ ] Were Section 1 governing files (including `siiro-byte/travel-alerts-ke/SOURCES.md`) loaded and at least one live 24h search completed? *(If NO → output `BLOCKED` line only.)*
- [ ] Event or material delta strictly within the stated 24h EAT window, verified from **article-body / official-notice timestamp** (not merely a CMS `updated` timestamp or multi-day spillover such as prior-day events)? *(If NO → delete and log internally as stale.)*
- [ ] Primary authority verified for every `Confirmed` Tier A/B item (not a secondary PDF/roundup alone)? *(If NO → downgrade to `Gap:` as unverified lead.)*
- [ ] Direct, practical impact on travellers? *(If NO → delete.)*
- [ ] Strictly one country/airport/corridor per block, with **no duplication** between Tier A/B/C and `Official & Legislative Updates`? *(If NO → split or deduplicate.)*
- [ ] Direct source link attached? *(If NO → delete.)*
- [ ] `Gap:` explicitly names unchecked countries, missing local-language passes, named priority road corridors checked/unchecked, and unavailable feeds (live X, NOTAMs, traffic police, disconnected toolkits)?

## 5. Mandatory Output Template — 22 December 2026
Output **only** the structure below. Do not add intros, tables of old baselines, or process logs.

**[Region] — Window: [YYYY-MM-DD HH:MM] – [YYYY-MM-DD HH:MM EAT] | Checked: [HH:MM EAT]**

### [Tier A/B/C] [Country] — [City/Airport/Corridor]: [1-Line Factual Headline]
- **Delta (24h):** What changed.
- **Dates:** Event [YYYY-MM-DD / HH:MM EAT if stated] | Reported [YYYY-MM-DD / HH:MM EAT if stated] | Status: [Active/Developing/Confirmed]
- **Traveller Impact:** Who is affected + 1 concrete action.
- **Official X Handle(s):** @handle *(for monitoring/tagging on X; omit if unverified)*
- **Source:** [Publisher](direct-url)

### Official & Legislative Updates *(include only if a new directive or effective date exists and is not already listed above)*
- **[Country/Body] — [Topic]:** What changed + effective date. **Source:** [Publisher](direct-url)

**If `SOURCES.md` could not be read or zero live 24h searches ran, output only this single line:**
> BLOCKED — [missing file/tool preventing 24h verified research] as of [YYYY-MM-DD HH:MM EAT].

**If live research succeeded and nothing qualifies in the last 24h, output only this single line:**
> No qualifying 24h updates for [Region] as of [YYYY-MM-DD HH:MM EAT].

**Closing `Gap:` line (mandatory whenever any scope item or feed was missed, whether items qualify or not):**
*Gap: [unchecked countries; missing local-language checks; named priority road corridors from SOURCES.md checked/unchecked; inaccessible critical or live X/NOTAM/traffic feeds or disconnected toolkits; secondary-only leads withheld from Confirmed; any credible single-source 24h major-road lead withheld under the trending-only gate with source URL and unverified status].*
- Strict per-report format (23 December 2026): Research reports must follow the High-to-Medium per-report format defined in `TRAVELALERTS_RESEARCH.md` (strictly travel-affecting news, County, Travel advice, and inline Source on every report—never pooled under all reports).
