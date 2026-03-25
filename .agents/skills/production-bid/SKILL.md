---
name: production-bid
description: >
  Full-pipeline production bidding skill for film, episodic, and commercial/ad projects. Use this skill whenever a user uploads or pastes a production script, creative brief, or storyboard and wants a cost estimate, bid, budget breakdown, manhour estimate, or schedule. Trigger on any mention of: "script breakdown", "production bid", "animation budget", "film estimate", "episode budget", "commercial bid", "ad budget", "how much will this cost to produce", "bid this script", "bid this ad", "TV spot budget", "social video cost", or any request to analyze a script or brief for production purposes. Also trigger when the user mentions an animation style (CGI, stop motion, 2D, cutout, motion graphics) in the context of production costs or when they mention ad formats (TV spot, social video, branded content, explainer). Always use this skill even if the user just says "break down this script" or "bid this commercial" — they almost certainly need the full bid workflow.
---

# Production Bid Skill

**Compatibility:** Requires code execution environment. Web search access needed for rate research (falls back to regional index tables without it). Works best with agents that support PDF reading and spreadsheet generation (xlsx). Compatible with Claude.ai, Claude Code, Claude Agent SDK, and other Agent Skills-compatible tools.

A structured workflow for bidding film, episodic, and commercial/ad productions — with deep specialization in animation and advertising.

---

## CARDINAL RULE: Schedule-First, Costs Second

**This rule overrides everything else in this skill. It applies to every production type — film, episodic, commercial, ad, animation, live action, hybrid — without exception.**

1. **Inputs first.** Analyze the script or brief. Extract every asset, department, role, and task. Determine manhour requirements for each.
2. **Schedule second.** Assemble all manhour and talent requirements into a production schedule. Every task must have a duration and a phase placement.
3. **Budget last.** The budget is a **financial interpretation of the schedule** — not an independent calculation. Apply rates to schedule entries to produce costs.

**Hard constraints:**
- No cost may be calculated before the schedule is complete.
- No line item may appear in the budget without a corresponding schedule entry that justifies it.
- No rate research may commence before the schedule is assembled.
- The Budget tab in the spreadsheet derives every row from the Schedule and Manhours tabs. If a cost has no manhour or talent requirement backing it, it does not exist.
- Overhead percentages (contingency, revision rounds, management) are applied to the budget AFTER base costs are calculated from schedule entries — they are not independent line items invented without schedule basis.

**Verification gate:** Before generating costs, confirm that every schedule entry has a manhour basis AND that every manhour entry appears in the schedule. If there is a mismatch, reconcile before proceeding to budget.

---

## Step 0: Read the Reference Files

Before proceeding, read the relevant reference files:
- `references/animation-pipelines.md` — animation style detection + per-style asset build pipelines
- `references/bid-frameworks.md` — manhour estimation logic, schedule structure, rate research guidance
- `references/ad-commercial-frameworks.md` — ad format definitions, talent buyout rates, agency fees, deliverable multiplication, AICP section mapping (read this if the project is a commercial or ad)
- `references/spreadsheet-style-guide.md` — **mandatory** — exact colors, fonts, number formats, layout structure, and quality checklist for the output .xlsx. Read this before generating the spreadsheet.

---

## Step 1: Ingest the Script or Brief

The input will arrive as one of:
- **PDF upload** — read from `/mnt/user-data/uploads/`, extract text
- **Pasted text** — already in the conversation
- **Creative brief** — 1–2 pages describing mood, product, call-to-action (common for ads)
- **Storyboard** — panel-by-panel visual breakdown (common for ads)
- **Shot list** — bullet points describing scenes (common for ads)

If none is provided, ask: "Please upload your script, creative brief, or storyboard as a PDF, or paste the text."

### Multi-Script Detection (HITL Gate — mandatory)

After reading the input, check whether it contains **more than one script, brief, or creative treatment**. Common signals: numbered scripts ("Script 1", "Script 2"), separate title sluglines, distinct story premises within the same document, or the user explicitly mentioning multiple scripts.

**If multiple scripts are detected, ask the user before proceeding:**

> "I see **[N] separate scripts** in this document: [list titles/sluglines]. How would you like these bid?
> 1. **Separate budgets** — one independent bid per script so you (or your client) can compare costs and choose
> 2. **Combined budget** — one bid that covers all [N] scripts as a single production package, with shared assets amortized across them
> 3. **One script only** — pick one script to bid (which one?)
>
> This affects how assets, shot production, and overhead are allocated."

**Do not proceed until the user confirms their preference.** The choice reshapes the entire bid structure:

- **Separate budgets** (default for ad scripts where client is choosing one):
  - The **Summary tab** must use a **multi-column layout**: one column per script (e.g., `Script 1 (₦) | Script 2 (₦) | Script 3 (₦)`) so the client can compare costs side-by-side on a single page.
  - Each cost line item appears once per row, with a value in each script column.
  - The **Asset Breakdown tab** must have separate sections per script — each script's characters, sets, props, and VFX listed independently with per-script subtotals.
  - The **Shot List tab** must have per-script sections with per-script subtotals.
  - The **Manhours tab** must have per-script sections.
  - The **Schedule tab** must have per-script timelines.
  - The **Budget tab** must have per-script cost sections with per-script subtotals.
  - Include a note: "If multiple scripts are produced together, shared assets would reduce total cost by ~25–35% on the 2nd and 3rd scripts."
- **Combined budget**: Assets built once and amortized across all scripts. Shot production and post are aggregated. One grand total. Single-column Summary.
- **One script only**: Discard the other scripts and bid only the selected one.

### Required metadata to collect before proceeding:
Ask the user for the following if not already stated:

1. **City and Country** of production (required for labor/material cost research)
2. **Intended delivery format**: Theatrical / Streaming / Broadcast / Festival / TV Commercial / Social / Digital
3. **Primary release territory**: Where will this project be distributed? (e.g., Nigeria, West Africa, Pan-African, North America, Europe, Global). This drives quality benchmarks and supervision requirements — a project produced in Lagos for Netflix global has different pipeline needs than one produced in Lagos for African broadcast.
4. For episodic: **number of episodes** and **runtime per episode**

**If the project appears to be a commercial or ad** (based on delivery format, brief structure, or user statement), also collect:

5. **Client location** (city and country of the commissioning client or agency) — required to determine bid currency. Advertisers in Toronto pay very differently from advertisers in Lagos for the same deliverable.
6. **Product or brand** being advertised
7. **Ad format**: TV spot / Social video / Digital pre-roll / Branded content / Explainer / In-store / Other (see `references/ad-commercial-frameworks.md` Part 1 for definitions)
8. **Target lengths**: e.g., :60 + :30 + :15 cutdowns
9. **Required aspect ratios**: 16:9 / 9:16 / 1:1 / 4:5 (multiple selections common)
10. **Talent usage scope**: Digital only / Local market / National / Global / Perpetual buyout
11. **Is an agency involved?** (If yes, agency commission will be added as a line item)

### Currency Determination

All monetary values in the bid must be quoted in the **local currency** of the paying party:

- **Commercial / Ad projects**: Use the currency of the **client location** (collected above). The client pays in their local currency — a Lagos-based brand pays in NGN, a Toronto agency pays in CAD, a London agency pays in GBP.
- **Film / Episodic projects**: Use the currency of the **primary distribution territory**. If the distribution territory is multi-region or "Global", default to USD and confirm with the user.

**Determine the bid currency now** based on the client location (ads) or distribution territory (film/episodic). Web-search the current exchange rate from USD to the bid currency (all reference baselines are in USD and must be converted). Record the exchange rate, its source, and the date in the spreadsheet.

State the bid currency to the user for confirmation:
> "Based on your [client location / distribution territory], this bid will be quoted in **[CURRENCY CODE — e.g., NGN, CAD, GBP, EUR]**. All rates and totals will be presented in [currency]. Is that correct?"

If the user wants a different currency, adjust accordingly.

**Do not proceed past Step 1 until all applicable items are confirmed.**

---

## Step 2: Route to Correct Workflow

### 2A — Format Detection (Film vs. Episodic vs. Commercial/Ad)

Analyze the script structure:
- **Film**: Single narrative arc, one script file, feature-length (typically 60–120 pages)
- **Episodic**: Multiple episodes, episode sluglines (e.g., "EP101", "ACT ONE"), recurring cast, series tone
- **Commercial / Ad**: Short-form (6–120 seconds), product-focused, creative brief or storyboard format, mentions of brand, CTA, tagline, product shots, deliverable cuts

**If episodic**: confirm episode count with user. The bid will be structured per-episode with a series-level asset amortization layer.

**If commercial/ad**: read `references/ad-commercial-frameworks.md` now. Proceed through Step 2B (production type detection) as normal — the production type (animation, live action, hybrid) still determines the core pipeline. After completing Step 4 or 4L, also run **Step 4C** (Commercial/Ad Overlay) to add talent requirements, deliverable multiplication, agency overhead, and ad-specific scheduling requirements on top of the base breakdown.

### 2B — Production Type Detection (HITL Gate — mandatory)

Read the script for visual and technical language clues and make a best guess:

| Type | Indicators |
|------|-----------|
| **Animation** | "ANIMATED", "CG WORLD", character design descriptors, non-physical environments, stylized action |
| **Live Action** | Actor directions, real locations, physical props, stunts |
| **Hybrid** | Live action with animated sequences, VFX-heavy with live plate photography |
| **VFX-Heavy Live Action** | Treat as live action but flag VFX shots as a major cost driver |

**Present your assessment to the user and wait for explicit confirmation before proceeding.** Use this format:

> "Based on the script, I'm reading this as **[TYPE]**. Here's why: [cite 2–3 specific script cues]. Is this correct, or should I adjust?"

**Do not proceed until the user confirms the production type.**

→ If **Animation** (confirmed), proceed to Step 3.
→ If **Live Action** (confirmed), skip to Step 4L (Live Action Asset & Department Breakdown).
→ If **Hybrid** (confirmed), flag animation segments for animation-style pipeline treatment and route non-animated elements through Step 4L.

---

## Step 3: Animation Classification (HITL Gate — mandatory)

**Read `references/animation-pipelines.md` now.**

Classify the animation style using the detection signals in that file. Options include: CGI/3D, 2D Traditional/Digital, **Anime**, Cutout/Limited, Stop Motion, Hybrid 2D/3D, Mixed Media, Motion Graphics.

**Present your classification to the user and wait for explicit confirmation.** Use this format:

> "Based on the script, this reads as **[STYLE]** animation. Here's what I'm picking up on: [cite specific cues]. The options are:
> 1. CGI / 3D
> 2. 2D Traditional / Digital
> 3. Anime
> 4. Cutout / Limited
> 5. Stop Motion
> 6. Hybrid 2D/3D
> 7. Mixed Media
> 8. Motion Graphics
>
> Is **[STYLE]** correct, or would you like to select a different style?"

**Do not proceed until the user confirms the animation style.**

**If Anime**: note that the pipeline uses Japanese production structure (genga/douga/sakkan). Ask whether in-between animation will be outsourced and to which country — this significantly affects manhour requirements and schedule.

Then load the **asset build pipeline** for that style from the reference file. This pipeline defines what sub-tasks each asset type requires and feeds directly into manhour estimation.

---

## Step 4: Asset Breakdown (Animation) — Manhours Only

**Output manhours and task requirements only. Do not calculate costs. Do not look up rates. Costs come later.**

Parse the entire script and extract every identifiable asset. Organize into these categories:

### Characters
- **Hero / Series Lead** (high complexity)
- **Supporting** (medium complexity)
- **Background / Incidental** (low complexity)
- For each character, note: number of scenes, costume variants, emotional range required, any transformation/morph needs

### Sets / Locations
- Interior vs. Exterior
- Day vs. Night variants (count as separate dressing requirements)
- Hero sets (featured prominently) vs. passing sets

### Props
- Hero props (close-up, interaction-heavy)
- Background/set dressing props

### VFX / Special Effects
- Environmental FX (rain, fire, smoke, water)
- Creature FX
- Destruction / simulation
- Screen content / UI elements

### Vehicles
- Ground / Air / Sea
- Hero vehicles (interactive) vs. background

### Crowd / Extras
- Note scenes requiring crowd simulation or crowd rigging

### Animation-Specific Asset Builds
For each asset category above, apply the style-specific sub-task breakdown from `references/animation-pipelines.md`. Each sub-task becomes a line item with its own **manhour estimate**. Use the baselines from `references/bid-frameworks.md` Part 2.

**Apply regional manhour adjustment** from `references/bid-frameworks.md` Part 1 using the production city/country. Record the adjustment factor.

**Output for each asset:** Asset Name, Category, Sub-Category, Complexity, # Variants, Sub-Task, Base Hrs, Adjusted Hrs (×[factor]), Total Adjusted Hrs.

**Do not include rate or cost columns.** These are added in the Budget step after the schedule is complete.

---

## Step 4L: Live Action — Asset & Department Breakdown — Manhours Only

**Read `references/bid-frameworks.md`, Part 3 now.**

**Output manhours, crew requirements, and shoot-day estimates only. Do not calculate costs. Do not look up rates. Costs come later.**

For live action productions, the breakdown organizes around **shoot days** and **departments**, not asset builds.

### Script Analysis
From the script, extract:
- Total page count → estimate shoot days using pages-per-day benchmark from the reference
- Unique location count (interior vs. exterior, controlled vs. practical)
- Scene-by-scene cast requirements (which roles appear in each scene)
- All stunt sequences (flag individually)
- All practical FX requirements (pyro, rain, mechanical)
- All VFX plate shots (scenes that require post-VFX treatment)
- Night shoots (flag — carry schedule premium)

### Department Staffing & Duration Requirements
For each department, determine **who is needed and for how many days/weeks**:
- Camera Department — roles and shoot-day count
- Art Department + Set Construction — roles and prep+shoot duration
- Grip & Electric — roles and shoot-day count
- Sound — roles and shoot-day count
- Hair & Makeup — roles and shoot-day count
- Wardrobe — roles and prep+shoot duration
- Production Department — roles and full-production duration
- Stunts — coordinator + performers, days per gag
- Practical Special Effects — supervisor + crew, days per setup
- Catering & Craft Services — headcount × days
- Transportation — vehicles × days
- Location / Stage Fees — days per location

### Above the Line
Determine required roles and duration: director (weeks), producers (weeks), writer, principal cast (days), supporting cast (days), extras (days), casting director (weeks).

### Post Production
Determine required roles and duration: editor (weeks), assistant editor (weeks), VFX artists (apply CGI pipeline manhour baselines from Part 2 for any VFX shots), colorist (days/sessions), sound designer (weeks), composer (weeks), deliverables/QC team (days).

**Output for each role/department:** Role, Phase, Task Description, Duration (days or weeks), Base Manhours, Adjusted Manhours.

**Do not include rate or cost columns.** These are added in the Budget step after the schedule is complete.

Then proceed to **Step 5** (Shot Analysis) and **Step 6** (Schedule Assembly).

---

## Step 4C: Commercial / Ad Overlay — Requirements Only

**This step runs in addition to Step 4 (animation) or Step 4L (live action) — not instead of them.** Animated ads still have characters, sets, and props. Live action ads still have departments and shoot days. Step 4C adds the ad-specific **requirement layers** on top.

**Output talent requirements, deliverable requirements, and manhour requirements only. Do not calculate costs. Costs come later.**

**Read `references/ad-commercial-frameworks.md` now.**

### Stakeholder Role (HITL Gate — mandatory)

Before building ad-specific line items, ask the user:

> "What is your role in this project?
> 1. **Production company** — bidding to produce the ad
> 2. **Ad agency** — bidding on behalf of a client, managing creative and production
> 3. **Client / Brand** — commissioning the ad directly
> 4. **Freelancer / Independent** — producing end-to-end
> 5. **Other** (please describe)"

**Do not proceed until the user confirms their role.** This determines:
- Whether agency commission is included (production company bids do not include it; agency bids do)
- Whether creative development is in scope
- How approval cycles and revision rounds are structured

### Product Hero Shots
- Identify all product/brand hero moments in the script or brief
- If physical product: estimate product photography setup manhours (2–4 hrs per hero angle)
- If CGI product: add to the Step 4 animation asset breakdown (model + texture + light + render manhours per hero product)

### Talent Requirements
For every talent role identified in Step 4 or 4L, document:
- Role name and type (principal, background, VO, hand model, etc.)
- Number of session days required
- Usage scope (from Step 1: digital only / local / national / global / perpetual)
- Union status (SAG-AFTRA or non-union) — flag if unknown
- Whether P&H applies

**Do not calculate talent fees yet.** Record the requirements. Costs are calculated in the Budget step.

### Deliverable Multiplication
Build the deliverable matrix using Part 5 of ad-commercial-frameworks.md:
- Length variants (from Step 1: e.g., :60 + :30 + :15)
- Aspect ratio variants (from Step 1: e.g., 16:9 + 9:16 + 1:1)
- **Total deliverables** = lengths × ratios × platform-specific versions
- Each deliverable carries per-unit finishing **manhours**: edit, color conform, sound mix, graphics reposition, QC, export
- Add accessibility deliverables if required (captions, audio descriptions)

**Output: deliverable matrix with manhours per deliverable. No costs yet.**

### Music & Sound Requirements (Ad-Specific)
Using Part 6 of ad-commercial-frameworks.md:
- Original composition, production library, or sync license?
- Number of music alternate versions
- Product-specific Foley / SFX manhours
- Mix manhours per deliverable variant

### Agency & Overhead Requirements (if applicable)
Based on stakeholder role:
- **If agency**: note that agency commission will apply (percentage determined in Budget step)
- **If production company bidding to an agency**: budget manhours for agency approval cycles
- Budget **4–6 revision rounds** for ads (vs. 2–3 for film) — record the additional manhours
- Flag if timeline is accelerated (rush premium noted for Budget step)

### Ad-Specific Schedule Requirements
Note the ad schedule frameworks from Part 7 of ad-commercial-frameworks.md for use in Step 6:
- Live action ads: 4–10 weeks total
- Animated ads: 2–16 weeks depending on animation style
- Social-first: 1–10 days

**Do not use pages-per-day for shoot day estimation on ads.** Use the scenes-and-setups formula from Part 7.

After completing Step 4C, proceed to **Step 5** (Shot Analysis) and **Step 6** (Schedule Assembly).

---

## Step 5: Shot Analysis — Manhours Only

**Output shot manhour requirements only. Do not calculate costs.**

From the script, extract shot requirements:
- Total estimated shot count
- Shot complexity categories: **simple** (cut, hold), **medium** (character interaction, camera move), **complex** (multi-character, FX-heavy, environment-establishing)
- Any rig-specific shots (wire removal, plate compositing for hybrid)
- For animation: estimate total seconds of finished animation by scene

### CGI Shot Discipline Breakdown (mandatory for CGI / 3D projects)

For every CGI project, each shot must be assessed across **all six shot production disciplines** — not just animation. Refer to the CGI Shot Production Pipeline in `references/animation-pipelines.md` and the per-discipline manhour baselines in `references/bid-frameworks.md`.

For each shot, estimate **manhours** for:
1. **Layout** — camera, staging, blocking
2. **Animation** — character performance, facial, lip sync
3. **FX / CFX** — cloth, hair, particles, environmental FX (0 hrs if no sims needed)
4. **Lighting** — per-shot lighting and atmosphere
5. **Rendering** — artist time for setup, troubleshooting, pass management
6. **Compositing** — multi-pass assembly, color, lens effects

**Output for each shot:** Script, Scene #, Description, Shot Type, Complexity, Anim Sec, per-discipline manhours (CGI) or total manhours (non-CGI), Base Hrs, Adjusted Hrs.

These six disciplines appear as separate rows in the Manhours tab and separate rows in the Schedule tab. Do not collapse them into a single "animation" or "production" line.

**Do not include rate or cost columns.** These are added in the Budget step after the schedule is complete.

---

## Step 6: Schedule Assembly

**This step must be completed before any cost calculation begins.**

Using the asset breakdown (Step 4/4L), ad overlay requirements (Step 4C if applicable), and shot analysis (Step 5), assemble the full production schedule.

### 6A: Compile All Manhour Requirements

Gather every manhour entry from the preceding steps into a single unified list:
- Asset build manhours (per sub-task)
- Department staffing requirements (roles × days/weeks)
- Shot production manhours (per discipline for CGI; per shot for others)
- Post-production manhours
- Deliverable finishing manhours (ads)
- Talent session days
- Revision round manhours

**Verification:** Every entry must have a source step (4, 4L, 4C, or 5) and a specific task description. No orphaned entries.

### 6B: Build the Production Timeline

Organize all manhour entries into a week-by-week schedule:

- **Pre-production**: design, asset builds, approvals, casting, location scouting
- **Production**: animation/shot production, principal photography
- **Post-production**: compositing, editorial, sound, music, delivery
- **Deliverable finishing** (ads): cutdowns, reframes, platform-specific versions

**For CGI projects:** Break shot production into discipline rows — Layout, Animation, FX/CFX, Lighting, Rendering, Compositing — with overlapping active-week cells reflecting pipeline parallelism. Use the CGI schedule frameworks in `references/bid-frameworks.md` Part 4.

**For episodic:** Show per-episode timeline with stagger. Distinguish series-level asset builds (one-time) from per-episode production (recurring).

**For ads:** Use ad-specific schedule frameworks from `references/ad-commercial-frameworks.md` Part 7.

**For live action:** Use the live action schedule frameworks from `references/bid-frameworks.md` Part 3.

### 6C: Schedule-Manhours Reconciliation (mandatory gate)

Before proceeding to rate research and budget:

1. **Every manhour entry from Steps 4/4L/4C/5 must appear in the schedule.** If a task has manhours but no schedule placement, add it.
2. **Every schedule row must have manhour backing.** If a schedule row has no manhour basis, either add the manhour estimate or remove the row.
3. **No phantom entries.** The schedule and manhour list must be in perfect alignment.

**Do not proceed to Step 7 until reconciliation is complete.**

---

## Step 7: Regional Calibration + Labor Cost Research

**This step runs AFTER the schedule is complete. The schedule determines WHAT work is needed. This step determines WHAT IT COSTS.**

**Read `references/bid-frameworks.md`, Part 1 now.**

### Step 7A: Apply Regional Calibration

Using the city and country provided by the user, identify:
- The **Rate Index** for that region
- The **Manhour Adjustment** for that region (if not already applied in Steps 4/5)

For Sub-Saharan Africa and Asia, use the detailed sub-regional tables. State which row of the regional table you are applying and note it in the spreadsheet.

### Step 7B: Web-Search Current Rates (mandatory — do not hallucinate)

**Every rate used in the bid must be grounded in real, sourced data.** Web-search current production labor rates for the stated city and country:
- `animation studio hourly rates [city] [country] [current year]`
- `film production crew rates [city] [country]`
- `VFX artist rates [city] [country]`
- `union / guild minimum rates [relevant guild] [country] [current year]`
- `[specific role] salary [city] [country] [current year]`

For every rate:
1. **Record the source URL and date** in the spreadsheet
2. **Cross-reference at least two sources** where possible
3. If a rate cannot be verified through web search, **flag it explicitly** in the spreadsheet with: `⚠ UNVERIFIED — insufficient data for [role] in [city/country]. Using regional estimate based on [Rate Index row]. Verify before finalizing bid.`
4. **Never silently fall back to estimates.** If data for a region is sparse, state this clearly to the user: "I was unable to find reliable rate data for [roles] in [city/country]. The following cells use regional index estimates and should be independently verified."

Apply the Rate Index from Part 1 only as a last resort when web search yields no results. The Rate Index is a rough guide, not a substitute for real market data.

### Step 7C: Release Territory Quality Calibration

Using the **primary release territory** from Step 1 and the **production location**, determine whether the bid needs to account for quality benchmarking to the release market's standards:

- If the production location and release territory are in the **same market tier** (e.g., produced in Nigeria, released in Africa), use local pipeline norms.
- If the release territory demands a **higher technical standard** than the production location's typical output (e.g., produced in Lagos, released globally on a major streamer), note additional supervision and QC requirements — these will generate schedule entries (add them to the schedule now) and corresponding budget entries in Step 8.

**Web-search the supervision and senior talent rates for the release territory** using the same sourcing rules as Step 7B.

### Step 7D: Talent Rate Research (ads)

If the project is a commercial/ad, web-search:
- SAG-AFTRA commercial session rates (current year)
- Non-union talent day rates for the production city
- Usage/buyout multipliers for the specified scope
- P&H percentage (currently 23.5% standard)
- Music sync license rates if applicable

Record all rates with sources. These feed into the Budget step.

---

## Step 8: Budget Calculation — Financial Interpretation of the Schedule

**The budget is not an independent calculation. It is the schedule, priced.**

Every line in this budget must trace back to a specific schedule entry and manhour requirement. If you cannot point to the schedule row that justifies a cost, that cost does not belong in the budget.

### 8A: Price Every Schedule Entry

For each entry in the schedule/manhours:
1. Look up the rate for that role/task (from Step 7)
2. Convert to the **bid currency** using the exchange rate from Step 1
3. Calculate: `Cost = Adjusted Manhours × Rate (in bid currency)`

### 8B: Talent Costs (ads)

For each talent role from Step 4C:
1. Apply session fee (from Step 7D rates)
2. Apply usage multiplier (from scope in Step 1)
3. Add P&H if SAG-AFTRA applies
4. Each talent cost traces to the talent session days in the schedule

### 8C: Equipment & Facility Costs (live action)

For each department's equipment/facility needs identified in Step 4L:
1. These costs are justified by the shoot days in the schedule
2. Apply researched rates from Step 7
3. Each equipment cost traces to a specific number of schedule days

### 8D: Deliverable Finishing Costs (ads)

For each deliverable in the matrix from Step 4C:
1. Apply the finishing manhour rates from Step 7
2. Each deliverable cost traces to the deliverable manhours in the schedule

### 8E: Music & Licensing Costs

Music costs (composition, library, sync license) trace to the post-production schedule entry for music. Apply rates from Step 7.

### 8F: Overhead & Contingency

Apply percentage-based overheads to the **base production cost** (the sum of all schedule-derived costs above):

| Item | Percentage |
|------|-----------|
| Revision rounds (2–3 per asset type film/episodic; 4–6 for ads) | 15–25% |
| Production management / coordination | 10–15% |
| Studio overhead (facilities, software licenses) | 10–20% |
| Contingency | 10–15% |
| Agency commission (ads, if applicable) | 15–20% |
| Rush premium (if applicable) | 25–100% |

**These percentages are applied to the base cost total, which itself is derived entirely from schedule entries.** The overhead does not create new work — it accounts for the cost of managing and supporting the scheduled work.

### 8G: Budget-Schedule Integrity Check (mandatory gate)

Before generating the spreadsheet:
1. Sum all manhours in the Manhours tab → compare to the total implied by Schedule tab. They must match.
2. Every Budget tab line must reference a Manhours/Schedule source.
3. No Budget line exists without a schedule justification.
4. Grand total = sum of all schedule-derived costs + overhead percentages.

**If any integrity check fails, fix it before proceeding.**

---

## Step 9: Generate the Spreadsheet

Read `/mnt/skills/public/xlsx/SKILL.md` for technical implementation.

Create an `.xlsx` file with the following tabs:

**Read `references/spreadsheet-style-guide.md` now.** Every specification below must follow the style guide exactly — colors, fonts, number formats, row banding, borders, and layout structure. The style guide is the authoritative reference for visual presentation.

### Tab 1: Summary

Full project metadata, currency & exchange info, cost summary with line items pulling from the **Budget tab** via cross-sheet references, overhead percentages, grand total (local currency + USD equivalent), numbered flags/notes, and rate source citations. See style guide for exact row-by-row layout.

**Multi-script (separate budgets) layout**: When bidding multiple scripts independently, the cost summary section must use **one column per script**. Every cost line, overhead line, and grand total row must show per-script values from the Budget tab.

### Tab 2: Schedule

A week-by-week Gantt-style layout with phase-colored active cells:
- **Pre-production** (design, asset builds, approvals): light blue `#DBEAFE`
- **Production**: light green `#D1FAE5`
- **Post-production** (sound, music, grade, delivery): light orange `#FED7AA`
- **Deliverable finishing** (ads): light purple `#E9D5FF`
- Color legend rows at the bottom of the tab

**CGI / 3D projects — mandatory discipline rows:** For CGI projects, the Production phase must show each shot production discipline as its own row: Layout, Animation, FX/CFX, Lighting, Rendering, Compositing. Show overlapping active-week cells to reflect pipeline parallelism.

**The Schedule tab is the foundation of the bid.** Every cost in the Budget tab traces to an entry here.

### Tab 3: Manhours

Columns: `Role | Phase | Task Description | Base Hrs | Adj Hrs (×[factor]) | Source`

- Phase divider rows (PRE-PRODUCTION, PRODUCTION, POST-PRODUCTION) as section headers
- **CGI / 3D projects**: Within the PRODUCTION section, group rows by shot discipline — Layout, Animation, FX/CFX, Lighting, Rendering, Compositing — with per-discipline subtotals.
- Per-phase subtotals and grand total with SUM formulas
- **Source column**: references the step that produced this manhour entry (e.g., "Step 4 — Character Build", "Step 5 — Shot 12 Layout")
- Footer note row explains manhour adjustment methodology

**No rate or cost columns in this tab.** Costs live in the Budget tab.

### Tab 4: Asset Breakdown

Columns: `Asset Name | Category | Sub-Category | Complexity | # Variants | Sub-Task | Hrs/Sub-Task | Adj Hrs (×[factor]) | Total Adj Hrs`

- Complexity column uses colored badges (High=red, Medium=orange, Low=green)
- All totals use Excel SUM formulas, not hardcoded values
- Footer note row explains manhour adjustment basis

**No rate or cost columns in this tab.** Costs live in the Budget tab.

### Tab 5: Shot List

Columns: `Script | Scene # | Description | Shot Type | Complexity | Anim Sec | Base Hrs | Adj Hrs (×[factor])`

- For multi-script or episodic: each script/episode gets a distinct color badge in column A
- Per-script subtotals with SUM formulas, grand total at bottom
- **CGI projects**: additional columns for per-discipline manhours (Layout Hrs, Anim Hrs, FX Hrs, Light Hrs, Render Hrs, Comp Hrs)

**No rate or cost columns in this tab.** Costs live in the Budget tab.

### Tab 6: Budget

**This is the financial interpretation of the schedule.** Every row here traces to a Schedule or Manhours entry.

Columns: `Schedule Ref | Category | Description | Adj Hrs | Rate ([symbol]/hr) | Cost ([symbol]) | Rate Source | Notes`

- **Schedule Ref** column: links to the corresponding row in the Schedule or Manhours tab (e.g., "Schedule Row 5", "Manhours Row 12")
- Section headers matching the schedule phases: PRE-PRODUCTION, PRODUCTION, POST-PRODUCTION, DELIVERABLE FINISHING (ads), TALENT (ads), EQUIPMENT & FACILITIES, MUSIC & LICENSING
- Per-section subtotals with SUM formulas
- BASE PRODUCTION TOTAL row (sum of all section subtotals)
- Overhead section: each overhead line shows percentage × base total
- GRAND TOTAL row
- USD equivalent row
- Rate: blue text (researched input)
- Cost: formula (`=Adj Hrs × Rate`)
- Rate Source column: 9pt, source URL or "Regional Index — [row]"
- Footer notes: verification warnings, rate methodology

### Tab 7: Talent & Usage (ads only)

Columns: `Role | Talent Type | Session Days | Session Fee ([symbol]) | Usage Scope | Usage Period | Usage Multiplier | Usage Fee ([symbol]) | P&H % | Total ([symbol])`

- Session Days traces to the schedule
- Session Fee, Usage Multiplier: blue text (researched inputs)
- Usage Fee, Total: formulas
- Footer notes explaining union status, usage terms, renewal info, and verification warnings

### Tab 8: Deliverable Matrix (ads only)

Columns: `Del. ID | Script | Length | Aspect Ratio | Platform | Edit (hrs) | Color (hrs) | Sound (hrs) | Graphics (hrs) | QC (hrs) | Total Hrs | Rate ([symbol]/hr) | Total Finishing ([symbol])`

- Hour columns: blue text where hardcoded, black where formula
- Total Hrs: formula (SUM of hour columns)
- Rate: blue text
- Total Finishing: formula
- All deliverable manhours must appear in the Schedule tab under Deliverable Finishing phase
- Footer note clarifies finishing scope vs. Manhours tab scope

### Quality Gate

Before delivering the spreadsheet, run through the **Quality Checklist** in `references/spreadsheet-style-guide.md`. Every item must pass. Zero formula errors. No default column widths. No missing borders or banding.

**Additionally, verify schedule-first integrity:**
- [ ] Every Budget tab row has a Schedule Ref that points to a real schedule entry
- [ ] No Budget row exists without manhour backing
- [ ] Budget grand total = sum of schedule-derived costs + overhead percentages
- [ ] Manhours tab total matches the sum of manhours implied by the Schedule tab
- [ ] Asset Breakdown and Shot List tabs contain NO cost columns

---

## Step 10: Deliver and Clarify

Save the file to `/mnt/user-data/outputs/[ProjectName]_Production_Bid.xlsx` and present it.

After presenting, offer:
> "Would you like me to adjust any assumptions — manhour estimates, schedule compression, rates, or episode count?"

---

## Important Flags to Always Raise

- **Unverifiable rates**: note clearly, use bracketed estimates
- **Script ambiguity**: scenes that are visually underspecified (add a complexity buffer note)
- **Union vs. non-union**: if the city has known guild presence, flag the differential
- **Episodic amortization**: always distinguish one-time series costs from recurring per-episode costs
- **Revision rounds**: recommend building in 2–3 revision rounds per asset type for film/episodic; 4–6 for ads; note this assumption explicitly
- **Talent usage expiration** (ads): flag when usage periods will expire and renewal fees will apply
- **Deliverable count impact** (ads): flag when the deliverable matrix significantly multiplies post-production labor — this is often the most underestimated cost in ad bids
- **Agency commission** (ads): clearly label whether agency fees are included or excluded from the bid total
- **Schedule-budget traceability**: every cost in the bid is traceable to a schedule entry — flag this to the client as a feature of the bid's integrity
