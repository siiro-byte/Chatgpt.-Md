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
5. **Zero Unverified Padding:** Never invent facts, urgency, popularity or quotas. Use zero paid APIs.
6. **Trending and Traveller-Value Filter:** Publish only developments attracting demonstrable meaningful current attention and having a clear traveller consequence. Evidence may include genuinely independent credible reporting or an attributable current public-interest signal; syndicated copies do not count as independent attention. A time-critical, high-consequence official notice may qualify before wider attention develops when waiting would put travellers at risk. Do not use invented metrics or treat a source-registry hit as a story. **A security, military, political or cargo/shipping incident is not automatically a travel alert because it is serious, nearby or strategically important. Establish a direct or credible foreseeable consequence for passenger travel, visitor safety, airport/port access, passenger transport, destination operations or travellers' arrangements. Distinguish commercial cargo movements from passenger services; cargo-only incidents stay out unless a material traveller consequence is evidenced. Geographic proximity, general regional tension or speculative knock-on effects are insufficient.** Stop researching once the material facts, current status and traveller impact are sufficiently established; omit unnecessary background, unchanged baselines and low-value detail.

## 3. Hard Retrieval Order & Tool Floor (Execute Silently)
1. **Load Governing Files First:** Complete Section 1 parallel reads before any research query. Use explicit `owner/repo/path` references (never guess repo names).
2. **Scope & History:** Set the exact 24h EAT window (`[YYYY-MM-DD HH:MM] – [YYYY-MM-DD HH:MM EAT]`), target region/countries, and check prior status in accessible memory/repo/Crosswalk rooms so duplicates are suppressed.
3. **Free-Tool Floor & Fallback Chain:** Execute live 24h retrieval using available **zero-cost** tools — do **not** stall or publish a stale pass when one connector is disconnected (e.g., unconnected `news_api`):
   - Primary live web/news search tools (with explicit date/24h scoping).
   - `siiro-byte/travel-alerts-ke/scripts/poll_rss.py` or direct free RSS/official feeds when accessible.
   - Connected free search/research toolkits already active in the session.
4. **STOP Condition (`BLOCKED`):** If `siiro-byte/travel-alerts-ke/SOURCES.md` could not be read **or** zero live 24h searches ran, **halt** and output only the `BLOCKED` line from Section 5 rather than publishing a partial or stale brief.
5. **Hard-Hitting First Pass:** Scan urgent security, major incidents, aviation/rail/maritime/border disruptions, material visa changes and health emergencies across the countries in scope. Discovery breadth is not publication breadth: do not create an item for every category or country.
6. **Local-First & Multilingual:** Use the registered domestic and native-language sources as the first discovery route. Select the outlets and authorities relevant to the geography, subject and emerging leads; do not exhaustively open every registry entry. Expand to original local reporting and competent authorities when a candidate needs verification.
7. **Road Corridor Check:** For every country in scope, explicitly search named priority corridors from `siiro-byte/travel-alerts-ke/SOURCES.md` (or discover via checklist) in English and local-language terms, plus highway/traffic-police notices per `siiro-byte/Chatgpt.-Md/TRAVELALERTS_RESEARCH.md`. Never silently drop a credible single-source 24h major-road blockage — keep it out of Tier A/B/C and list it in `Gap:`.
8. **Accommodation & Tourism Destination Check:** For each country in scope, make a proportionate discovery scan across accommodation, destinations/attractions, parks and tour operations using relevant registered operator and authority sources. Expand to the responsible property/operator, destination authority and credible local-language or specialist reporting when a potentially material development appears. Look for closures/reopenings, evacuations, safety incidents, access restrictions, visitor caps, booking/cancellation restrictions, suspended tours, service interruptions and material fee/permit changes. Do not attempt an exhaustive property-by-property audit without a specific reason. Disclose material unchecked or inaccessible areas. Routine promotions and generic destination marketing are not alerts.
9. **Regulatory Discovery Check:** Make a proportionate scan of relevant official legal, gazette, parliamentary and regulator sources for each jurisdiction in scope. Expand to the original instrument, legal stage, commencement, nationality/exemptions and implementation evidence when a potentially material candidate is found or the user requests a regulatory baseline/status review. Keep unchanged baseline rules out of fresh-news output.
10. **Official & Legislative Check:** Include only new, material official or industry directives with a demonstrable traveller consequence; do not repeat material already reported in Tier A/B/C.
10. **Verify Primary Sources & Tier:**
   - **Primary-source requirement:** Do **not** mark Tier A/B incidents `Confirmed` from secondary PDFs, roundups, or aggregators alone. Verify against the primary authority (e.g., UKMTO, national CAAs, state news agencies, port/airport operators, airline notices, or official ministry statements). If only a secondary roundup is available, withhold from Tier A/B `Confirmed` and list under `Gap:` as unverified/lead. Once confirmed to have happened by a primary/verified authority, mark `Confirmed` without demanding redundant checks or adding "Follow-up pending".
   - Assign tier:
     - **Tier A (Breaking):** Active/imminent (within ~72h) disruption affecting a named group/route/airport with clear action.
     - **Tier B (Fresh Update):** Other verified material change within 24h EAT.
     - **Tier C (Upcoming/Official):** Confirmed future effective-date change only (do **not** dump old standing rules).

## Mandatory accommodation, tourism destinations and tour operations

For every country in scope during broad, regional, targeted and scheduled travel research, include a proportionate discovery scan of visitor accommodation and tourism destinations alongside transport, borders and aviation. This is a required discovery lane, not a quota or an exhaustive property-by-property audit.

Check:
- **Accommodation:** hotels, resorts, lodges, guesthouses and other visitor stays.
- **Destinations and attractions:** national parks, reserves, conservancies, beaches, islands, heritage sites, museums and major visitor attractions.
- **Tour operations:** safari companies, tour operators, guides, excursion providers, boat trips and other bookable visitor activities.
- **Visitor access and infrastructure:** destination roads and gates, park entry, ferries/boats where relevant, utilities and essential services whose interruption materially affects stays or visits.

Look for verified closures or reopenings, evacuations, safety/security incidents, access restrictions, visitor caps, booking or cancellation restrictions, suspended/cancelled tours, service interruptions, material fee/permit changes and other developments that change traveller plans, costs, safety or experience. Check both adverse and positive operational changes.

Use the responsible hotel/operator, destination-management body, park/wildlife authority, tourism regulator or ministry as the primary source for operational and regulatory claims; corroborate consequential claims with credible independent reporting where appropriate. Use relevant local-language sources under the multilingual guide. Record material categories checked and disclose consequential access gaps; do not infer that a property or attraction is open merely because no closure notice was found.

Do not treat routine hotel promotions, destination marketing, ordinary price listings or generic tourism features as alerts. Include them only when there is a verified, material traveller decision or service change. Apply the existing 24-hour material-change rule, history/duplicate check, confidence labels, source standards and zero-paid-tool rule. For parks, conservancies, lodges and tour operators, also apply the bidirectional news–regulation cross-impact check in TRAVELALERTS_RESEARCH.md.




## Mandatory standalone regulatory research stream

For every broad, regional, targeted and scheduled Travel Alerts.ke research session, include a proportionate scan for **material travel-related laws, regulations, official directives, fees, permits, restrictions, court decisions and enforcement** in each jurisdiction in scope. This is a distinct discovery lane alongside travel news, transport, immigration, accommodation and tourism operations; it is not an exhaustive legal audit of every domain on every run.

Check both:
- **Fresh regulatory developments:** proposals, bills, passage, assent, gazettement, commencement, amendments, court orders, suspensions, implementation, enforcement and announced future changes with a material traveller effect. Apply the 24-hour material-change rule to fresh-news output; a future effective date may qualify as Tier C only when the change is officially confirmed and not already covered.
- **Regulatory baseline/status:** existing operative entry conditions, nationality-specific eligibility, exemptions, fees, taxes, permits, passenger rights and sector rules. Use this as dated context or when the user requests a baseline/status check; never recycle an unchanged rule as fresh news.

For each candidate, establish the exact jurisdiction (including Mainland Tanzania versus Zanzibar and other subnational regimes), issuing authority, legal instrument and provision, legal stage, publication/gazette reference, assent where required, commencement/effective date, implementation rules, affected nationalities/travellers, exemptions, enforcement evidence, court challenges and current status. Distinguish proposal, bill, passed measure, assented/enacted law, gazetted instrument, commenced rule and implemented/enforced practice. A parliamentary document labelled “Act” or containing enactment language is not sufficient by itself to prove assent, gazettement or commencement. Do not present proposed or uncommenced measures as binding requirements.

Select the official gazette/legal repository, parliament/assembly, ministry, regulator or court source relevant to the candidate and jurisdiction. When a potentially material measure is found, verify it against the original instrument and current authority guidance; use credible media and industry sources for context and implementation, not as substitutes for the law. Search relevant local languages under TRAVELALERTS_MULTILINGUAL.md. Never assume a national law automatically applies to an autonomous or separately regulated jurisdiction.

Consider traveller-facing rules across immigration/visas, entry and exit procedures, travel insurance, tourism licensing, accommodation taxes, airport/seaport charges, aviation/passenger rights, maritime/ferry rules, road/vehicle requirements, park/conservation permits, health, consumer protection and security. Prioritise domains relevant to the geography, route, activity or emerging story; expand only where a credible material lead or user request warrants it.

At close, disclose material regulatory coverage gaps and any inaccessible source or unresolved legal stage relevant to a candidate. If legal status cannot be established, label it unresolved/partly confirmed and withhold any claim that it is in force. Use zero paid APIs and do not claim continuous monitoring unless a working feed or scheduled check has actually been verified.

## 4. Silent Pre-Output Gate (Strip Anything That Fails)
- [ ] Were Section 1 governing files (including `siiro-byte/travel-alerts-ke/SOURCES.md`) loaded and at least one live 24h search completed? *(If NO → output `BLOCKED` line only.)*
- [ ] Event or material delta strictly within the stated 24h EAT window, verified from **article-body / official-notice timestamp** (not merely a CMS `updated` timestamp or multi-day spillover such as prior-day events)? *(If NO → delete and log internally as stale.)*
- [ ] Primary authority verified for every `Confirmed` Tier A/B item (not a secondary PDF/roundup alone)? *(If NO → downgrade to `Gap:` as unverified lead.)*
- [ ] Was a proportionate accommodation/tourism discovery scan made for the countries in scope, with material access gaps disclosed in `Gap:`? *(If NO → label that coverage incomplete.)*
- [ ] Was a proportionate regulatory discovery scan made for each jurisdiction in scope? For any candidate legal change, were the original instrument, legal stage, commencement, jurisdiction, nationality/exemptions and implementation checked? *(If NO → disclose the specific gap; do not claim a rule is binding.)*
- [ ] Were fresh regulatory developments separated from unchanged baseline rules, and were Mainland/Zanzibar or other territorial distinctions respected?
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

**Closing `Gap:` line (include only material limitations that affect confidence or coverage):**
*Gap: [material unchecked geography or source category; inaccessible critical authority/operator feed; incomplete local-language verification; or a credible 24h major-road lead withheld under the trending-only gate, with corridor, source URL and reason]. For road checks, identify named priority corridors not checked when the road discovery pass was incomplete. Do not list routine search steps or every source that returned no result.*
- Strict per-report format (23 December 2026): Research reports must follow the High-to-Medium per-report format defined in `TRAVELALERTS_RESEARCH.md` (strictly travel-affecting news, County, Travel advice, and inline Source on every report—never pooled under all reports).
