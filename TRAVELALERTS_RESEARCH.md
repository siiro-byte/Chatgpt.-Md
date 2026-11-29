# Travel Alerts.ke Research Entry Point

This file is the starting point for research work on Travel Alerts.ke.

## Before researching
1. Retrieve and read the latest `CHATGPT.md` in this repository. It is the master operating guide and contains the full project rules.
2. Apply the relevant specialist sections, including travel safety, regulatory, aviation and transport, traveller services, global destination coverage, and Reddit traveller-signal intelligence.
3. Check recent Travel Alerts.ke research and published updates when available. Do not repeat an existing story unless there is a material new development.

## Research priorities
1. Breaking travel developments with direct traveller impact.
2. Destination safety, security, health, weather, disasters, closures and official advisories.
3. Visas, passports, borders, immigration and entry requirements.
4. Airports, airlines, routes and ground or maritime transport.
5. Tourism, hospitality and destination developments with practical visitor relevance.
6. Global developments with verified event and evidenced traveller relevance on important international routes or travel to and from Africa (checked after Africa-wide candidates).

## Geographic coverage
Africa comes first, then global. Kenya is the editor's country of residence, not an editorial boundary: do not publish items that matter only to Kenyans or Kenya-based travellers. A Kenya item qualifies only when it has a verified consequence for travellers across Africa or on international routes. Maintain balanced search coverage across East, West, North, Central and Southern Africa, then search global destinations and routes. Global stories qualify when they materially affect travellers on important international routes or to and from Africa, or a clearly identified traveller decision. Novelty or popularity alone is insufficient.

## Source discipline
- Use Reddit and social platforms to discover leads and traveller experiences, not as proof.
- Verify significant claims with responsible official authorities and credible independent reporting.
- Record event date separately from publication/update date; confirm whether the issue remains active.
- Distinguish confirmed facts, inference, uncertainty and opinion.
- Use East Africa Time (EAT, UTC+3) for daily cut-offs. Prioritise items first published or materially updated in the preceding 24 hours; older items require a verifiable material change in that period.
- Use the confidence labels in the master guide: CONFIRMED, PARTLY CONFIRMED, CONFLICTING, UNVERIFIED or STALE.
- Do not invent closures, cancellations, restrictions, route changes or urgency.
- Separate forecasts and warnings from observed impacts; a forecast alone is not proof of disruption.
- Check whether each issue is active, upcoming, resolved, extended or superseded immediately before drafting.


## Daily research run — final checks

Before preparing the briefing:
1. Search the five African regions and relevant global routes/destinations; check official sources first, then credible media. Use Reddit/social only to discover leads.
2. Compare candidates with previous research and published posts. Repeat a story only for a material, verified change.
3. Recheck the latest status and effective dates immediately before drafting.
4. Keep UNVERIFIED and STALE items out of public alerts; retain them only as monitoring notes where useful.
5. For weather, health and security warnings, name the affected place, travel dates or period, affected travellers and supported action. Do not imply actual disruption where only a forecast or warning exists.
6. If no candidate passes both the traveller-impact and evidence tests, report that no publishable update was verified.

A daily item must show: editorial headline; what changed; precise location; event date and publication/update date; who is affected; actual or reasonably anticipated traveller consequence; supported action; current status and confidence; direct source link(s). Clearly label an item as an alert, destination feature or hospitality/industry opportunity. Drafts are not published without the user's explicit approval.

## Editorial output
For each candidate, state what happened, where, when, who is affected, why it matters to travellers, what practical action is supported by evidence, the confidence status and the source. Keep posts concise and editorially clear.

## Mandatory traveller-relevance editorial gate

Apply the authoritative master guide. A verified, timely event qualifies when, on the balance of probability and based on identifiable evidence, it is likely to affect travellers, travel decisions, safety, accessibility or travel arrangements. Confirmed adverse effects are not required. Report the event first; distinguish confirmed consequences from reasonably anticipated effects and give proportionate advice where useful. Do not invent disruption. Positive and informational developments qualify on evidenced traveller relevance. Preserve freshness, deduplication, source verification and publication approval.

Record event and publication dates, location, source, status, confidence, actual or likely traveller implications, prior coverage and advice where useful. Include 0–10 qualified items; no quota. Search all five African regions; distinguish alerts from positive and informational news. Drafts remain unpublished pending approval.

---

## Compact ChatGPT Custom Instructions

Use [the paste-ready inline fallback](CHATGPT_CUSTOM_INSTRUCTIONS.txt) in ChatGPT settings. Retrieve the current guides for substantial research. If retrieval fails, disclose the gap and use the inline rules.

## Weather and natural-hazard evidence — Africa and global

Applies to every region. No source or tool in this workflow is limited to one country.

1. **Primary evidence:** the national meteorological service responsible for the affected place, plus the disaster-management, civil-aviation, port or road authority for the specific traveller consequence.
2. **Regional and global corroboration:** WMO's severe-weather warnings portal; ACMAD (Africa), ICPAC (Greater Horn of Africa) and the SADC Climate Services Centre; tropical-cyclone centres (NHC, JTWC, Météo-France La Réunion for the south-west Indian Ocean); GDACS Red/Orange/Green levels for cyclones, floods, earthquakes, volcanoes, wildfires and drought; USGS for earthquakes. Links are in the Travel Alerts.ke source registry.
3. **Supporting context only:** model data such as Open-Meteo and any generic risk score are never evidence of disruption or the basis of a public alert.
4. **Forecast is not impact:** a warning, forecast or GDACS level is not proof of airport, road, port or park disruption. Name the place, period, affected travellers and the supported action, and state the issuing authority and its time zone.

## Source registry

Use the maintained [Travel Alerts.ke source registry](https://github.com/siiro-byte/travel-alerts-ke/blob/main/SOURCES.md) as the starting directory for official authorities, regional bodies, independent media and traveller-signal sources. The registry does not replace checking the original current notice or the responsible national authority for each claim.


## HARD STOP: STORY-LEVEL DEDUPLICATION (2026-11-16)

This gate is mandatory before any daily briefing, radar notification, shortlist, draft, or publication. A new article, new URL, new publication timestamp, social trend, or another outlet repeating a story does NOT make the underlying event new.

1. **Load history first:** retrieve the accessible Content & Source Log ([repository seed ledger](data/travel-alerts-content-log.csv)), previous 72 hours of research/briefings, published platform posts, and prior radar notifications; check the last 30 days for the same incident or standing advisory. Record which sources were actually accessible. Record `HISTORY_INCOMPLETE` for uninspected coverage. Reject a known repeat even if other history is missing. If no match is found and relevant history is missing, assign `HISTORY_UNVERIFIED`, withhold the novelty claim and refer it to the editor outside the fresh shortlist. The seed ledger contains partial platform history. Match imported platform records semantically and keep their publication evidence separate from verification of the travel claim.
2. **Normalize incident identity:** create a stable story key from event type + country + specific airport/border/location/route + responsible authority + original event/effective date. Match semantically, not by headline or URL; aliases, translations, syndication, and different platform posts count as the same incident.
3. **Compare factual delta:** for every matched story, record previous verified state, current verified state, exact newly changed fact, source and timestamp. Only a verified material change qualifies: new closure/reopening, new binding restriction or effective date, newly affected route/population, significant verified escalation/de-escalation, or new actionable official instruction. Mere restatement, unchanged warning, rolling delay statistics, speculation, updated article timestamps, and residual effects already covered are NOT material changes unless the new impact is demonstrably significant and actionable.
4. **Decision:** NEW_VERIFIED (no prior match, original event genuinely new); MATERIAL_UPDATE_VERIFIED (matched story, substantive evidenced delta); DUPLICATE_REJECTED; STALE_REJECTED; MONITOR_ONLY; or HISTORY_UNVERIFIED. Record claim confidence separately from the novelty decision. Only the first two decisions enter the fresh editorial shortlist. Mark material updates explicitly as 'UPDATE' and explain the delta; never present them as a new incident.
5. **Replace repeats through regional discovery:** When broad searches return the same incidents, search named local and regional newsrooms across the five African regions for different developments. Use local-language coverage where relevant. Record the outlets searched and flag inaccessible sources. Count syndicated copies as one original report. Return fewer stories, including zero, when fewer qualify. Keep ongoing context in a labelled section only when it gives travellers a useful decision.
6. **Before delivery, second-pass audit:** compare all candidate story keys against each other, against the historical log, and against yesterday's briefing. Reject cross-region duplicate coverage of the same incident unless there is a distinct newly verified traveller consequence. Record per-item story key, last-covered date/platform, delta, evidence, decision and reason.
7. **After delivery:** record researched, rejected, shortlisted, approved and published status separately with event time, source time, first-seen time and publication time in EAT. A research mention is not proof of publication, but it is prior coverage for briefing deduplication. If a durable log cannot be written, explicitly report LOG_WRITE_UNAVAILABLE and do not claim cross-run deduplication is guaranteed.

**Acceptance tests:** yesterday's Bahrain warning repeated today => DUPLICATE_REJECTED; a newly published article about the same US ground stop => DUPLICATE_REJECTED; officially verified airport reopening after yesterday's closure => MATERIAL_UPDATE_VERIFIED; no prior match with relevant history unavailable => HISTORY_UNVERIFIED; request for nine stories with only four eligible => return four, not nine.

## MANDATORY MULTI-DOMAIN DISCOVERY — ANTI-AVIATION BIAS (2026-11-16)

The Travel Disruption Radar is a specialist aviation/disruption input, NOT the editorial agenda or default source of all daily items. Every general travel research request and daily briefing must independently search all six domains: (1) urgent disruption/emergencies; (2) visas, passports, immigration and borders; (3) destination safety, security, health and visitor access; (4) aviation plus road, rail, ferry and other passenger transport; (5) tourism, hotels, attractions and destination developments; (6) traveller insurance, services, consumer rights and protection. Search each domain across relevant African regions and requested global regions. Record searched/not searched and verified candidate count per domain. Do not fill categories with stale items.

Do not allow aviation stories to dominate merely because they are easier to discover, more frequently reported, or surfaced during the daily critical-disruption sweep. Rank by verified novelty, severity, affected travellers and actionable consequence, not source volume. When several equally consequential verified stories compete, prefer diversity of domains and countries; never suppress a uniquely urgent P0/P1 incident to satisfy diversity. Separate destination features and hospitality opportunities from urgent alerts, with accurate labels. Apply the story-level deduplication hard stop to every domain, including visas and standing advisories. If one or more domains have no verified new development, explicitly report the search gap or quiet result rather than substituting airport news. Before delivery audit geographic and topical diversity, and state any justified concentration.


## X publishing handoff

Use [the publishing runbook](TRAVELALERTS_PUBLISHING.md#x-via-buffer) for approved @travelalertss drafts.

## NEWS CHANNEL DISCOVERY AND VALIDATION — 2026-11-16

Search alongside primary authorities: Reuters, AP, AFP, BBC, Al Jazeera, Africanews, AllAfrica; supplement with France 24/RFI, DW, CNN, The EastAfrican, FlightGlobal, AeroTime and Simple Flying. Use accessible Google News and Microsoft Start/MSN as discovery leads only. Samsung News is optional for manual discovery only until 21 December 2026 at 03:00 EAT. Omit it from scheduled discovery and retire it after that date. Seek original local reporting in West, North, Southern, East and Central Africa. No source is presumed technically integrated just because it is listed.

For each lead capture aggregator (if any), originating publisher, original URL, article published/updated time, incident time, jurisdiction, affected travellers, practical consequence, corroborating official source, last checked EAT and duplicate incident key. Verify airline/airspace/border/visa closure claims with responsible authority before escalation. An aggregator headline, syndication or social repost is not a second independent confirmation. Mark inaccessible feeds SOURCE_UNAVAILABLE; record actual checks, do not fabricate coverage. Prioritize last 24 hours but permit older incident with a newly verified material change. Apply six-domain and pan-African diversity gates, no stale padding, no automatic publishing, existing_only spending.


## X-only distribution check — does not affect research

The optional X editorial check applies only to qualified @travelalertss drafts after verification and deduplication. It must never delay urgent alerts. Do not use Grok.


### Research-source retirement — 16 Nov 2026
- Grok/xAI via Composio is **removed from the research and radar workflow**. Do not discover, call, test, or require Grok for research. This does **not** remove the separately approved Composio → Buffer X publishing route.
- End-to-end gate: retrieve instructions, discover candidates, corroborate with primary authority, compare ledger and historical posts, assign P0/P1 only on verified material impact, prepare approval-only drafts, record each check and its limitations. No automatic publication. Use existing access at KES 0 by default. Obtain specific approval before any new paid usage.


## TREND-LED TRAVELLER SIGNAL DISCOVERY — 16 NOV 2026

The daily editorial agenda must not be built solely from mainstream publisher headlines. In each daily run, use two independent discovery lanes. Accessible Hermoso output may supply leads. Complete both lanes independently and record what was actually checked.

**A. Traveller attention / emerging signals:** When actually accessible without paid calls, inspect current public Reddit discussions, Google Trends or publicly visible search interest, public TikTok/X/Instagram posts and discussions, airport/airline passenger notices and local/community reporting. Search relevant travel keywords and route/airport/country terms across West, North, East, Central and Southern Africa and consequential global corridors. Record exact platform, query, URL, observation date/time EAT, visible metric or repeated independent reports, and access limitations. Never claim a topic is 'trending' based only on a major-media headline, one social post, anecdote, syndicated copies, or model intuition. If no reliable trend data are accessible, label TREND_UNVERIFIED; describe the story as 'developing' or 'important' only when supported, not as trending.

**B. Official and independent disruption intelligence:** Independently scan government/immigration, airports/airlines/aviation, health/safety, road/rail/ferry, tourism/destinations and traveller services. This lane catches important stories before they trend. Cross-check every social/viral claim against the responsible authority and credible original reporting. Trend signals are leads, never proof of closures, entry restrictions, danger or passenger impact.

**Cross-check and select:** Merge both lanes by canonical incident key, check prior research and the content log, establish original event date and most recent material change, traveller impact and practical action. Score editorial attention qualitatively as VERIFIED TREND + VERIFIED IMPACT, VERIFIED IMPACT WITHOUT TREND, TREND SIGNAL AWAITING VERIFICATION (monitor only), or REPEAT/STALE (reject). Give strongest placement to genuinely current, actionable and well-substantiated developments with independent evidence of traveller interest; still prioritize verified P0/P1 emergencies even without social traction. Do not turn general popularity, virality, or search spikes into an alert without a actual or reasonably anticipated traveller consequence.

**Daily output:** Deliver 0–10 genuinely qualified stories. For each show trend evidence and whether verified, primary confirmation, publication/event dates in EAT, prior-coverage delta, why travellers care, recommended action, and approval-only platform suggestion. Separate confirmed alerts from emerging unverified watchlist items. Avoid repeated no-change updates and repetitive notification volume. Keep the hourly radar disabled. Never publish automatically or invoke Grok. Use existing access at KES 0 by default. Obtain specific approval before any new paid usage.


## TIKTOK TREND-FIRST DISTRIBUTION GATE — 17 NOV 2026

Purpose: improve TikTok topic selection without allowing platform popularity to override factual accuracy or urgent traveller protection. This gate applies to TikTok editorial recommendations, not the underlying multi-domain research or other channels.

1. **Discover demand before drafting TikTok creative.** Check accessible TikTok Creative Center regional hashtag/topic trends, public TikTok search suggestions and relevant current posts, Google Trends, and independent social/search signals. Record the geography, query, observed metric or rank, URL and EAT observation time. If access or comparable metrics are unavailable, mark TREND_UNVERIFIED. Do not claim TikTok has suppressed a post or that a topic is trending solely from low/high views.
2. **Cross-check the brand's own results.** Where available, inspect Travel Alerts.ke TikTok via connected Metricool: recent post views, publication time, interactions, follower growth, For You and search traffic. Compare equivalent post age and format; do not confuse cumulative views with views earned in a reporting window, or missing values with zero. A strong historical post is a useful editorial signal, not proof of a currently trending topic.
3. **Apply the mandatory evidence and impact gates.** Independently confirm the original incident, event date, current status, exact affected travellers, actionable consequence, official/credible sources and prior coverage. A trending rumour stays MONITOR_ONLY. A recycled incident without a verified material change is rejected, even if its hashtag trends.
4. **Assign TikTok priority:** T1 = verified current traveller impact + independently observed rising audience attention; T2 = verified severe/time-critical P0/P1 traveller impact even without trend evidence; T3 = verified useful travel update without demonstrated trend (normally website/Telegram/X rather than TikTok); WATCH = attention signal awaiting confirmation; REJECT = stale, duplicate, no traveller impact or misleading. Do not suppress T2 safety alerts to optimise reach.
5. **Publish fewer, stronger TikTok candidates.** Recommend at most 1–3 distinct TikTok stories per editorial cycle when eligible. Zero is acceptable. Before shortlisting a previously covered incident, complete this sentence with verified evidence: “Since our last coverage, [what changed] for [affected travellers], so they should [action or decision].” A changed action qualifies when a verified material development caused it. A new headline, language, image, format, source or trend does not qualify by itself. If the change cannot be verified, leave the incident out and return to regional discovery. Label qualifying follow-ups UPDATE and get editorial approval before publication.
6. **Packaging — mandatory urgent-news editorial gate (24 Nov 2026):** Treat TikTok as a developing travel-news product, not a PR bulletin or customer-service advisory. Prioritise genuinely new, unfolding, materially consequential events as they happen; do not wait for trend confirmation for verified time-critical alerts. Lead with the identifiable country/destination/airport and the strongest verified news development, then its scale and consequences, then concise traveller advice, source and date. Use direct, specific editorial verbs (cancelled, suspended, evacuated, restricted, disrupted) only where supported. Advice accompanies the alert; it must never replace or dominate the headline. Use actual event timing and distinguish breaking news, material updates and recovery; do not present yesterday's disruption as happening today. Use searchable location/event keywords, a compelling factual hook, readable 9:16 artwork and restrained hashtags. Before flyer creation, reject and rewrite any headline that reads like generic advice, institutional PR, vague administrative reporting or a stale recap when a stronger current verified development exists. Check that the headline alone communicates what happened and why it matters now, and that the supporting text communicates the actual or reasonably anticipated traveller consequence. Trend signals inform selection but never establish facts or justify invented urgency. Preserve verification, deduplication, source attribution, regional coverage, and separate research, design and publication approval stages.
7. **Measure after posting:** Record 24-hour, 7-day and 30-day views, search/For You share where available, interactions, saves, shares and follower conversion where available. Distinguish observed results from hypotheses about algorithm distribution. Compare T1, T2 and T3 performance periodically and refine thresholds using actual data.

**Governing decision:** Trend signals guide TikTok distribution; verified event and evidenced traveller relevance and material novelty govern whether the story can be presented as an alert. Keep the hourly radar disabled and require approval for publication. Use existing access at KES 0 by default. Obtain specific approval before any new paid usage.


## TIKTOK SEARCH-INTENT CHECK — 21 NOV 2026

For TikTok-bound stories, after verifying traveller impact, freshness and deduplication, inspect actual TikTok Studio search queries and traffic sources for comparable previously published posts when accessible. Record exact query, country/route, source post, observation time EAT, Search share versus For You share, viewer geography, post age/format and any missing metrics. Treat each query percentage as a share of that post's search-query distribution, NOT automatically a share of all views. Use Metricool as a secondary source where available; null traffic-source fields mean UNAVAILABLE. Do not infer a fixed account category or algorithmic suppression from search matches or views.

Draft a prominent, legible flyer headline and concise caption using the verified location/airline/airport/route and the traveller's real question. Add terms such as flight cancellations, grounded flights, airport delays, border or visa rules only when supported by current official evidence; use 'today', 'latest' and 'breaking' only when factually and temporally justified. Keep practical action, source, restrained hashtags and existing approval gates. Review country-by-country evidence across Africa and relevant global corridors; do not let a high-performing Middle East topic displace qualified African stories or create duplicate alerts. Feed observed patterns and controlled format tests into the existing weekly Marketing & Audience Growth review. No new paid calls without approval.


### Recurring TikTok keyword-demand research — 22 Nov 2026

- **Connected discovery:** At each daily TikTok editorial selection, use the existing free Hermoso TikTok `tiktok_trends` search_suggestions capability for relevant queries and, where useful, search_terms; inspect TikTok Studio/Creator Search Insights when accessible. Never treat personalized trending searches, suggestions, hashtags, or public posts as confirmed profile-entry queries. Check tool cost before other searches; no new paid calls without approval.
- **Initial query seeds (discovery, not facts):** travel alerts; middle east travel alerts; africa travel alerts; airport security; dubai flights cancel / suspended / updates; dubai flights from kenya / uganda; saudi visa for kenya; saudi visa ban on kenya; saudi visa update today 2026; saudi visa bio app not working; new traveling restrictions. Search variants across West, North, East, Central and Southern Africa and significant global corridors. Do not imply that a search phrase describes an actual current restriction.
- **Record:** query, exact suggestion, country/route, source/tool, EAT timestamp, whether it is suggestion/trend/actual first-party query, metric and denominator if supplied, associated verified story key, prior coverage, editorial decision, and post performance where available. Mark missing search-attribution data UNAVAILABLE, not zero. Do not fabricate search volumes or ranking positions.
- **Editorial gate:** match demand to an independently verified current traveller-impact development, check the story-level history and factual delta, then write a concise searchable headline, on-image country/airport/airline/route, factual hook, traveller action, source and restrained hashtags. Avoid misleading 'today', 'ban', 'cancelled' or 'closed' language. Never replace Africa-wide discovery or urgent safety alerts with search-driven popularity.
- **Learning cadence:** daily lightweight demand check for TikTok-bound shortlist; weekly review of keyword clusters, post-level search share and actual TikTok Studio search queries if available, profile visits and follower conversion. Distinguish correlation from attribution. Retain winning relevant queries, refresh or retire stale seeds, and recommend 1–2 controlled headline/format tests. If source access fails, state KEYWORD_RESEARCH_UNAVAILABLE and continue official research without inventing results.


## TOURISM EMERGENCY DISCOVERY AND MISSED-STORY CONTROL — 22 NOV 2026

**Authoritative policy:** See the section of the same name in [CHATGPT.md](CHATGPT.md). Apply its breaking-news override, local-language and tourism-sector discovery, source verification, independent missed-story audit, story-level deduplication and approval-only publication safeguards. Do not maintain a second full copy of the policy here; this avoids conflicting revisions.

**If the master guide cannot be retrieved:** Mark GUIDANCE_SYNC_UNVERIFIED. Independently check significant hotel/resort fires, mass tourist evacuations, accommodation shutdowns and official tourism emergency responses across all five African regions, including relevant local-language sources. Verify event and publication dates, current impact, official and hotel response, affected travellers and practical actions; flag conflicting property lists. Perform a documented independent local-news spot-check against the shortlist and disclose source gaps. Preserve novelty checks, no paid calls and no automatic publication. The 21 Nov 2026 Nungwi fire is a historical regression example, not automatically a fresh alert.


## MULTILINGUAL DISCOVERY PROCEDURE — 29 NOV 2026

Apply the authoritative multilingual policy in [CHATGPT.md](CHATGPT.md#multilingual-travel-intelligence--29-nov-2026). For each relevant region and research domain, run English and appropriate native-language queries independently; inspect original local news and official notices, not just translated snippets. Starting query seeds (not claims): Arabic إغلاق المطار / إلغاء الرحلات / حادث مروري; French fermeture des frontières / accident routier; Portuguese fronteira encerrada / acidente rodoviário; Swahili ajali / kufungwa kwa mpaka / huduma za treni; Amharic የትራፊክ አደጋ; Somali shil gaari / garoonka diyaaradaha. Expand by country, route, operator, dates, local spellings and domain; include Afaan Oromo, Tigrinya, Afrikaans, Turkish, Persian and other relevant languages when appropriate.

Record per search: region, domain, language, exact query, original publisher/URL, access status, observation time EAT and candidate count. For each candidate retain original wording for critical terms, faithful English meaning, original event/publication dates and timezones, translation confidence, official corroboration, traveller impact, action, canonical story key and prior coverage decision. Distinguish search success from evidence success. Reject cross-language duplicates and stale stories; hold ambiguous critical claims as TRANSLATION_UNVERIFIED. Mark missing original sources SOURCE_UNAVAILABLE and incomplete local-language checks LANGUAGE_COVERAGE_INCOMPLETE. Return fewer alerts rather than inventing results. Audit all five African regions and requested Middle East/global regions before delivery. Existing cost, verification, approval and publication controls remain unchanged.

Acceptance checks: a translated repost of a known incident is a duplicate; a native-language report with an independently verified new closure is eligible only after novelty and impact checks; an old article resurfacing is stale; ambiguous wording about reopening cannot establish a reopening; a native-language search returning only English results is an incomplete language check, not successful native-source coverage.


**Specialist multilingual discovery:** Apply [TRAVELALERTS_MULTILINGUAL.md](TRAVELALERTS_MULTILINGUAL.md) for local-first discovery, fallback methods and language coverage auditing. English-language confirmation is not mandatory when existing authoritative evidence and corroboration requirements are satisfied in other languages. This specialist procedure supplements existing rules without weakening verification or publishing controls.


**Editorial refinement (29 Nov 2026):** Apply the master guide's Positive travel developments and incident relevance rule. Compare route schedules and operational status against a dated baseline before claiming new connectivity or recovery. Routine schedules belong in explicitly requested status checks, not fresh alerts. Confirm significant accident claims and distinguish actual from reasonably anticipated travel consequences; resolved incidents must be labelled resolved. Grok review cannot substitute for independent evidence or novelty checks.


## Optional research repository references — 29 Nov 2026
Use these as supplementary capability references, not installed integrations or mandatory gates. RSSHub (https://github.com/DIYgod/RSSHub): feed generation, requires accessible instance. Trafilatura (https://github.com/adbar/trafilatura): article extraction, requires Python/runtime access. htmldate (https://github.com/adbar/htmldate): publication/update date extraction, not proof of incident date. Public documentation for these three was retrieved. GDELT public feed https://data.gdeltproject.org/gdeltv3/gal/feed.rss was subsequently retrieved successfully via Crosswalk native RSS; direct web access remains unverified. See Crosswalk intake section below. Do not claim live integration or improved coverage without a successful end-to-end comparison. No paid calls or deployments without approval. These optional resources must never block normal research.


## Gemini repository assessment and Crosswalk intake — 29 Nov 2026
Optional references only; no software installed or live integration implied. Priority is editorial suitability, not measured performance.
- https://github.com/Syntax-Error-1337/radar — high priority: documented country RSS directory (server/src/news_feeds.json), aviation, maritime and GPS interference sources. Extract and validate selected feeds before use; full deployment and API costs untested.
- https://github.com/atlas-bear/osint-tools — high priority: maritime/port/security source directory, tools.json and tools.csv; validate access and cost individually.
- https://github.com/chocle254/pulsecast — specialist: NDMA and ICPAC official-source discovery and evidence trails; forecasts are context, not confirmed incidents; SMS simulated in documented hackathon scope.
- https://github.com/kennedykwangari/Disaster-Watcher-Crises-Alert-and-Monitoring-System — methodology only; legacy Twitter streaming dependency unverified; social leads require corroboration.
- https://github.com/lukaslehner/supertracker — hold; README retrieval returned 404; purpose and access unverified.
- https://github.com/sherishacv/crisiscore-disaster-preparedness — reference only; emergency mapping and academic prototype, live capability unverified.
- https://github.com/sam-priti/Disaster-Prediction-System — low priority; historical modelling, not live incident discovery.
- https://github.com/Arnav-0/smart-disaster-predictor — exclude from current integration; AWS/SMS dependencies and potential recurring costs.
Crosswalk native RSS intake: GDELT https://data.gdeltproject.org/gdeltv3/gal/feed.rss and Al Jazeera https://www.aljazeera.com/xml/rss/all.xml returned five items each on 29 Nov 2026 in simonmosiro-inbox/travelresearchtest. Selective forwarding and read-back verified in private travelalertsresearch (post rxdvcf). Hourly subscription configured; subsequent cycles, automatic filtering and direct webhook delivery unverified. Feed entries are discovery leads only. Use travelalertsxreview as the central private bridge for research updates, repository recommendations, agent coordination and X editorial review. Apply master freshness, balance-of-probability traveller relevance, verification, deduplication and approval rules. No paid calls or deployments without approval. Next step requires separately approved limited testing of selected sources; do not claim new integrations operational.


## Mandatory five-category research scope — 29 November 2026
For every travel research session, independently search (1) travel news, including positive developments, routes, visas and tourism; (2) travel alerts, including security, health, border and transport advisories; (3) accidents, including aviation, road, rail, maritime and tourist-related accidents; (4) incidents, including technical failures, emergency landings, fires, strikes, security and infrastructure failures; and (5) events affecting travel, including demonstrations, gatherings, sporting events, festivals, government decisions and natural disasters. Search English and relevant local languages across requested regions; for general Africa briefings cover all five African regions and material global developments. Prioritise the last 24 hours and verified material updates to earlier events. Verify original sources, event and publication dates, current status and previous coverage. A verified event with evidence of reasonably anticipated traveller relevance qualifies without confirmed adverse effects or an official warning. Distinguish actual from potential effects; routine schedules and forecasts alone do not establish fresh alerts. Record category, queries, sources and coverage gaps; do not invent results or pad with stale stories. Existing verification, deduplication, cost and publication approval safeguards remain in force. This scope supplements existing research domains and priority rules.


## Editorial update — Confidence status vs. follow-up verification (29 November 2026)
When credible public reporting or an authoritative announcement establishes an event, incident, announcement or schedule cancellation, classify the established occurrence as CONFIRMED. Do not downgrade the occurrence to PARTLY CONFIRMED merely because operational consequences remain unknown. Distinguish a confirmed announcement of a future event from confirmation that the event has already occurred. Use CONFIRMED — Follow-up pending when the occurrence is established but operational details remain open, including flight-specific disruptions, route or border closures, casualty or attribution disputes, duration or extensions. Reserve PARTLY CONFIRMED for material uncertainty about the occurrence itself, and UNVERIFIED for insufficient credible evidence of occurrence. Keep rebooking, route-check and safety guidance proportionate to known facts; never imply unverified closures, cancellations or other effects. Public reporting must meet existing source credibility and corroboration requirements; social claims alone are leads. Existing freshness, novelty, traveller relevance, cost and publication safeguards remain unchanged.


## Mandatory extra — Official, industry and legislative updates (29 November 2026)

In every Travel Alerts.ke research session, including targeted searches and scheduled briefings, retain the existing Africa-first research priorities and add a distinct mandatory extra section titled “Official, industry and legislative updates”. Independently discover developments at original sources even when mainstream news has not covered them. For broad Africa research, cover East, West, North, Southern and Central Africa before global developments materially affecting travellers; for targeted research, apply the extra section to the requested geography/topic.

Directly check relevant official notice pages, tourism ministries and boards, destination management organisations, travel and tour operator associations, hospitality associations, specialist travel publications, aviation/rail/maritime/road transport and labour unions, airlines and transport operators, immigration and border authorities, regulators, regional bodies (AU, EAC, ECOWAS, SADC, COMESA), UN Tourism and relevant international industry bodies (e.g. IATA, AFRAA, ATTA, WTTC, ITF). Independently check parliamentary proceedings, bills, official gazettes, enacted laws, regulations, ministerial circulars and relevant court decisions. Use direct page checks, domain-specific and multilingual searches, official feeds where accessible and official social accounts as leads; do not depend on general news indexing. Verify social leads against authoritative evidence. Do not claim persistent monitoring, feed coverage or page-change detection unless actually available and tested.

Cover new visa and immigration requirements, border procedures, tourism taxes and fees, passenger rights, transport rules, park access, health entry requirements, industrial action, operational changes and positive travel opportunities. Distinguish proposed, passed, enacted and effective legislation; verify jurisdiction, affected travellers, effective date and transitional provisions where available. Never present a proposal as an operative requirement. An older law newly taking effect may qualify only when implementation is a verified material change within the preceding 24 hours EAT.

Apply existing strict 24-hour EAT freshness, material-delta, verification, deduplication and zero-paid-API safeguards. For each qualifying extra item give event/announcement date, publication or material-update/check date (EAT), effective date where applicable, current status, confidence and practical proportionate traveller advice; place a Sources: line directly beneath the item linking the original notice and corroboration where needed. Do not duplicate main briefing items. If no qualifying developments are found, explicitly say so; distinguish checked sources with no new items from inaccessible or unchecked sources. Internally record source categories checked, coverage gaps and access failures. Never pad with stale items or imply exhaustive coverage.


## Combined editorial amendments — impact, novelty and regulatory cross-impact (29 November 2026)

Preserve Africa-first, independent multilingual discovery, per-item sources, credible verification, zero paid calls and publication approval. The strict preceding 24-hour EAT material-delta rule governs fresh news and escalating/recovery updates. As a specific exception to the earlier freshness rule for the official, industry and legislative section, older authoritative regulations and notices may be included as CURRENT REFERENCE when independently checked as still operative and materially useful to travellers; label original date, effective date, latest check and status, never present unchanged requirements as fresh news or repeatedly foreground them without a new practical reason.

### Traveller impact and escalation assessment
Prioritise actual or reasonably evidenced anticipated consequences, especially increasing delays, closures, cancellations, restrictions, safety exposure, costs, enforcement, stranded travellers or expanding affected routes. Classify escalating, persistent, emerging, improving or regulatory. Rank verified candidates using an editorial heuristic out of 100: severity 30, escalation 25, scale 20, urgency of action 15, novelty 10; 80–100 critical, 60–79 high, 40–59 moderate, below 40 monitor. Record evidence for each dimension; unknown data is not zero and use qualitative priority where evidence cannot support a score. Urgent verified safety alerts override ranking; scores never substitute for evidence or freshness. Separate breaking developments, escalating/material recovery updates, official/industry/legislative updates and internal monitoring watchlist.

### Incident register and material-change detection
Assign a stable canonical key using country/route, location, service, event type and occurrence identifier/date as needed to distinguish separate incidents. Maintain baseline, event and publication dates, latest check EAT, status, affected travellers/routes, severity, sources, prior coverage and publication status, and dated change history. Consult accessible prior research, publication records and incident history by category and geography before fresh web discovery; do not skip independent discovery. Record unavailable history and do not claim novelty is fully verified when history is inaccessible. A new source, translation, headline or publication date is not a new incident. Publish candidates only for verified material changes (escalation, expansion, new restrictions, meaningful recovery or a genuinely separate occurrence); unchanged persistent incidents belong in monitoring or explicitly requested status checks, not repeat alerts. Before delivery compare all candidates against each other and accessible historical coverage, including cross-language matches. Record new/update/reference/monitor/duplicate decisions. No automatic publication. A persistent shared register is a planned capability, not an implemented database; use accessible existing history until its separate approved feasibility test succeeds.

### Regulatory cross-impact and conflict intelligence
For significant travel requirements compare original authoritative legal texts, amendments, commencement dates, repeals, gazettes, court decisions, immigration directives, regional and bilateral agreements, embassy guidance and airline boarding requirements; use legal databases such as AfricanLII and national repositories when accessible, verifying against official instruments. Identify jurisdiction, hierarchy, scope, nationalities, traveller categories, exemptions, transitional arrangements, effective dates and operational implementation. Classify complementary, apparently contradictory, superseded, restrictive, facilitative, implementation gap or unresolved; distinguish legal conflict from differing scope or carrier practice. Do not assert legal precedence or invalidity without authoritative evidence. Cite both instruments and relevant provisions directly beneath the item, state combined effects on eligibility, documentation, costs, delays and practical traveller action; refer unresolved conflicts to competent authorities, not speculative legal advice. Keep existing relevant regulations as dated reference, not new alerts. Dedicated automated legal comparison and shared regulatory storage require separate feasibility testing and approval. No database creation is authorised by this amendment.
