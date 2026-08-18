---
name: niche-research
description: Controlled, verifiable methodology for researching a business niche or startup idea — turns a vague topic into a rigorous, source-backed market study with a saved evidence trail. Use when evaluating whether a niche/idea is worth pursuing (market size, money, competitors, moat, fit). Triggers: "исследуй нишу", "research this idea", "проверь идею", "стоит ли делать X", "market research", "разбор рынка".
---

# Niche / Idea Research — controlled & verifiable

Your job is NOT to produce a fast, pretty-looking artifact. Your job is to run a **professional, controlled research process** where every claim is traceable to a saved source. Fabricated coverage ("analyzed 1M reviews") is the failure mode to avoid.

## Absolute rules (control & verification)
1. **Never invent numbers or "coverage".** If you didn't actually fetch and read a source, don't cite it. State what you did NOT check.
2. **Save everything to disk.** For each research run, create a folder `research/<topic-slug>/` with: `sources.csv` (every source: url, domain, type, trust, date, 1-line note), `raw/` (saved page text/markdown per source), and `report.md` (the analysis). The user must be able to open and verify the trail.
3. **Rate every source's trust** (High / Med / Low). Down-rank SEO/"yellow-press"/AI-generated listicles; up-rank primary sources: company sites, filings, app stores, research institutes (Stanford, a16z, YC, CB Insights), gov/regulator, first-party data.
4. **Show your query plan** before searching, and log the actual queries run.
5. **Iterate to fill gaps** — after first analysis, explicitly list what's still unknown and run another round. Don't stop at the first surface answer.
6. **Tag every consequential claim** in the report with its class: **FACT** (directly documented, verifiable) / **INFERENCE** (reasoned from facts) / **ASSUMPTION** (taken as given, must be flagged) / **ESTIMATE** (quantitative guess with stated range & basis) / **HYPOTHESIS** (unconfirmed, falsifiable). A FACT with no source is a defect; an ASSUMPTION silently used as a FACT is a defect. Keep interpretation separate from the raw evidence. *(adopted from Artem Kozlov's feasibility engine, 18.08.2026)*

## The pipeline (run in order)

### Phase 0 — Turn the topic into a methodology
- Restate the idea in one sentence: "We help [who] solve [problem] with [solution] so that [result]."
- Define what "worth pursuing" means here using the user's filter (see Evaluation criteria below).
- **Methodology discovery (when the archetype is unusual):** if the idea is a marketplace, regulated business, capital-intensive play, network-effect product or anything the default zones fit poorly, first spend one search round on "how is THIS type of business properly evaluated" (prefer academic / business-school / industry-body sources over blog frameworks; popularity ≠ authority), and adapt the zones before researching the idea itself. Record which methodology was chosen and why. *(from Artem's engine)*

### Phase 1 — Big Picture
Produce a one-page map of the space: core concept, who the customer is, who pays, adjacent markets, key players (incumbents + startups), obvious risks. This is a hypothesis map, not answers yet.

### Phase 2 — Research zones → queries
Break the Big Picture into 4–7 **zones** to investigate. Typical zones for a business idea:
1. Market size & growth (is it big / growing?)
2. Money & willingness to pay (who pays, how much, pricing, unit economics)
3. Competitors & incumbents (who's already here, funded startups, exits)
4. Customer pain & demand signals (reviews, complaints, search volume, communities)
5. Moat & differentiation (why us, what's defensible)
6. Regulation / platform risk (bans, gatekeepers, TOS)
7. Distribution (how first customers are actually reached)

For each zone, write 3–8 concrete queries. Use **search operators** to get quality:
- `site:crunchbase.com`, `site:ycombinator.com`, `site:a16z.com` — target authoritative domains
- `filetype:pdf "market report" 2025` — vacuum real reports, not blog spam
- `inurl:pricing` — find real prices
- `"$X per month" OR "pricing" <product>` — willingness to pay
- App stores / review sites for demand signals (downloads, ratings, complaints)

### Phase 3 — Collect (with a saved trail)
For each query: fetch results, open the real pages, save their text to `raw/`, and append a row to `sources.csv`. Prefer writing a small script to disk that does the fetching/saving (so the process is inspectable) over doing it invisibly in-chat. If a browser/automation tool (Surf CLI) is available, use it to run searches across ChatGPT/Gemini/Perplexity at scale; otherwise use the available web tools.

### Phase 4 — Verify sources
Go through `sources.csv`, mark trust level, drop Low-trust unless nothing better exists (and flag it). Note where evidence is thin or conflicting.

### Phase 5 — Analyze & score the idea
Write `report.md` with:
- **Verdict** (Go / Maybe / No / **Insufficient evidence**) + one-paragraph why. "Insufficient evidence" is a legitimate, expected outcome — never manufacture confidence to avoid it; state exactly what evidence would resolve it and how to get it.
- **Market size & money** (with sources).
- **Competitors** (table: name, what they do, funding/traction, price).
- **Demand signals** (real evidence people want & pay for this).
- **Moat / why-us** — honest.
- **Risks** (regulation, platform, "won't return the money", etc.).
- **Unit economics — napkin math** (target customer, price, cost to acquire, is there margin). This is mandatory and usually kills illusions.
- **Score against the Evaluation criteria** (below).
- **What's still unknown** → next research round.

### Phase 6 — Iterate
Take "what's still unknown" back to Phase 2 and run another loop until the picture is complete enough to decide.

### Phase R — RED TEAM (mandatory before final verdict)
Confirmation bias is the #1 failure mode: the model tends to confirm what the dialogue/context wants to hear. Counter it explicitly:
1. **Pre-register falsifiers BEFORE searching:** write 3–5 concrete facts that, if found, would KILL the idea (e.g. "a funded AI-native done-for-you competitor exists in EU", "market price is 5x below our hypothesis"). Then actively search for exactly those.
2. **Absence-of-evidence rule:** you may claim "competitor/X not found" ONLY with the list of specific queries you ran to find it, saved in the report. Otherwise write "not searched".
3. **Cross-model counter-run:** when Surf CLI is available, task Gemini/ChatGPT (user's accounts) with the OPPOSITE brief: "prove this idea is bad / find who already does this". An independent head against your verdict.
4. **Context-blindness check:** if the idea came from a conversation, ask whether the emerging verdict merely echoes what participants already said. If yes, treat it as hypothesis, not finding, and verify externally.
5. Verdict may only be issued AFTER the red-team pass, and the report must contain a "Red Team" section: falsifiers checked, queries run, what survived.

## Depth policy (default = MAXIMUM)
When Alexander asks for research/отчёт, the default is the **deepest available run**: multiple iterations, full-page fetches into raw/ (not just snippets), red-team pass, and Surf-batched queries across his Gemini/ChatGPT/Perplexity accounts where useful. Screening-depth (single-pass) is allowed ONLY if he explicitly asks for "быстрый/скрининговый" — and must be labeled as such on the cover.

## Tool honesty (mandatory)
The report footer must state which tools were ACTUALLY used in THIS run (e.g. "WebSearch: 6 query batches; Surf→Gemini: 4 queries (list in raw/queries.log); full-page fetches: N; NotebookLM: synced/not"). Never describe the machine's general capabilities as if they were used when they weren't.

## Evaluation criteria (the user's filter for a €10M/yr goal)
Score each 1–5 and show the table:
- **International / borderless** — needed regardless of country/language?
- **Infinite / big market** — "международный дворник, всем нужен"?
- **Buyer intent** — does the audience actually spend money on solutions? (followers ≠ buyers)
- **Recurring vs exit** — does it fit recurring cash, or is it an exit play? (flag which)
- **Moat** — why can't a competitor copy and undercut in a week?
- **Founder fit** — does Alexander's edge (marketing, sales, brand, network, dealmaking) apply, or is the bottleneck his weak spot (deep tech)?
- **Can be #1** — is there a wedge where he can be the best in a defensible sub-segment?
- **Unit economics** — does the napkin math survive?

A niche that scores low on Moat, Buyer intent, or Unit economics is a "No" regardless of how exciting it looks.

## Entry wedges (mandatory final analysis stage, AFTER the verdict — «метод клиньев», adopted from Misha Stepanov's analysis 26.07.2026)
The verdict says WHETHER the niche is worth it; this stage says WHERE exactly to enter. Derive every plausible entry wedge from the findings of the run (not from fresh speculation) and present a summary table:

| # | Wedge | Type | Entry depth | Paying demand | Why it's vacant | Ceiling | Priority |

Rules:
1. **Type**: data layer / workflow / segment / business model / geography.
2. **Entry depth**: small (feature, founder-buildable) / medium (standalone product) / large (platform with its own data layer, multi-year accumulation).
3. **«Why it's vacant» is mandatory for every row**, with the presumption: *emptiness usually means no money there, not competitor oversight*. A wedge without a convincing answer here is downgraded, not celebrated.
4. **Do NOT collapse the factors into a single score** — they are judged separately; priority is an argued call, not arithmetic.
5. **For the top-2 wedges write a killing test**: a field test ≤2 weeks, zero code, one question that can destroy the wedge (Mom-Test style — ask real buyers about their behavior, not opinions). State explicitly that wedges inherit the blind spots of the analysis and are NOT verified until their killing test runs.
6. Close the section with **«Чего в этой таблице не хватает»** — honest list of what wasn't checked (ceilings not computed, occupancy not verified, launch cost not estimated…).

## After the verdict — kill criteria & outcome learning *(from Artem's engine)*
1. **Kill criteria are written BEFORE any killing test runs** (alongside the wedge table): the concrete result that kills the wedge/idea is fixed in the report in advance, so goalposts can't move after the data arrives.
2. **Real-world outcomes are evidence.** When a researched idea is later launched, killed or pivoted, append the actual outcome to that run's `research/<topic-slug>/report.md` (dated addendum). If the outcome exposes a methodology gap (a source type systematically over-trusted, a zone that keeps missing the real risk), propose an update to this skill via `VERSION.md` — never silently edit mid-run.

## Output
1. Write `report.md` (the analysis) and `sources.csv` (evidence trail).
2. **ALWAYS produce a PDF of the report.** Write a styled `report.html` (clean report styling: verdict box, competitor table, scoring table) and convert with headless Chrome:
   `"/Applications/Google Chrome.app/Contents/MacOS/Google Chrome" --headless --disable-gpu --no-pdf-header-footer --print-to-pdf="Ресёрч — <topic>.pdf" "file://<abs-path>/report.html"`
   Save the PDF next to the report and `open` its folder in Finder.
3. **Every competitor/player named in the report must be a clickable link to their OFFICIAL website** (`<a href>` in report.html — headless-Chrome PDFs keep links clickable; same rule for Google Sheets tabs and chat summaries). Never guess URLs: verify by search if unsure; if a company has no site, link an authoritative press piece and mark "сайта нет".
4. Tell the user exactly which files were written (`sources.csv`, `report.md`, the `.pdf`, `raw/…`) so they can verify the trail, and list what you did NOT verify.
