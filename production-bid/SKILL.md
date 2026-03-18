---
name: production-bid
description: >
  Full-pipeline film and animation production bidding skill. Use this skill whenever a user uploads or pastes a production script and wants a cost estimate, bid, budget breakdown, manhour estimate, or schedule. Trigger on any mention of: "script breakdown", "production bid", "animation budget", "film estimate", "episode budget", "how much will this cost to produce", "bid this script", or any request to analyze a script for production purposes. Also trigger when the user mentions an animation style (CGI, stop motion, 2D, cutout) in the context of production costs. Always use this skill even if the user just says "break down this script" — they almost certainly need the full bid workflow.
license: MIT
compatibility: Requires web search access for rate research. Works best with agents that support PDF reading and spreadsheet generation (xlsx).
metadata:
  author: production-bid
  version: "0.1.0"
---

# Production Bid Skill

A structured workflow for bidding film and episodic productions — with deep specialization in animation.

## Step 0: Read the Reference Files

Before proceeding, read both reference files:
- `references/animation-pipelines.md` — animation style detection + per-style asset build pipelines
- `references/bid-frameworks.md` — manhour estimation logic, schedule structure, rate research guidance

---

## Step 1: Ingest the Script

The script will arrive as either:
- **PDF upload** — read from `/mnt/user-data/uploads/`, extract text
- **Pasted text** — already in the conversation

If neither is provided, ask: "Please upload your script as a PDF or paste the script text."

### Required metadata to collect before proceeding:
Ask the user for the following if not already stated:

1. **City and Country** of production (required for labor/material cost research)
2. **Intended delivery format**: Theatrical / Streaming / Broadcast / Festival
3. **Primary release territory**: Where will this project be distributed? (e.g., Nigeria, West Africa, Pan-African, North America, Europe, Global). This drives quality benchmarks and supervision requirements — a project produced in Lagos for Netflix global has different pipeline needs than one produced in Lagos for African broadcast.
4. For episodic: **number of episodes** and **runtime per episode**

**Do not proceed past Step 1 until all four items are confirmed.**

---

## Step 2: Route to Correct Workflow

### 2A — Format Detection (Film vs. Episodic)

Analyze the script structure:
- **Film**: Single narrative arc, one script file, feature-length (typically 60–120 pages)
- **Episodic**: Multiple episodes, episode sluglines (e.g., "EP101", "ACT ONE"), recurring cast, series tone

**If episodic**: confirm episode count with user. The bid will be structured per-episode with a series-level asset amortization layer.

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

**If Anime**: note that the pipeline uses Japanese production structure (genga/douga/sakkan). Ask whether in-between animation will be outsourced and to which country — this significantly affects cost.

Then load the **asset build pipeline** for that style from the reference file. This pipeline defines what sub-tasks each asset type requires and feeds directly into manhour estimation.

---

## Step 4: Asset Breakdown

Parse the entire script and extract every identifiable asset. Organize into these categories:

### Characters
- **Hero / Series Lead** (high complexity)
- **Supporting** (medium complexity)
- **Background / Incidental** (low complexity)
- For each character, note: number of scenes, costume variants, emotional range required, any transformation/morph needs

### Sets / Locations
- Interior vs. Exterior
- Day vs. Night variants (count as separate dressing costs)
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
For each asset category above, apply the style-specific sub-task breakdown from `references/animation-pipelines.md`. Each sub-task becomes a line item with its own manhour estimate.

---

## Step 4L: Live Action — Asset & Department Breakdown

**Read `references/bid-frameworks.md`, Part 3 now.**

For live action productions, the breakdown organizes around **shoot days** and **departments**, not asset builds.

### Script Analysis
From the script, extract:
- Total page count → estimate shoot days using pages-per-day benchmark from the reference
- Unique location count (interior vs. exterior, controlled vs. practical)
- Scene-by-scene cast requirements (which roles appear in each scene)
- All stunt sequences (flag individually)
- All practical FX requirements (pyro, rain, mechanical)
- All VFX plate shots (scenes that require post-VFX treatment)
- Night shoots (flag — carry cost premium)

### Department Line Items
Build below-the-line costs for each department using the frameworks in Part 3:
- Camera Department
- Art Department + Set Construction
- Grip & Electric
- Sound
- Hair & Makeup
- Wardrobe
- Production Department
- Stunts (sub-budget per gag)
- Practical Special Effects
- Catering & Craft Services
- Transportation
- Location / Stage Fees

### Above the Line
Collect or estimate: director, producers, writer, principal cast, supporting cast, extras, casting.

### Post Production
Estimate editorial, color, sound design, music, VFX (apply CGI pipeline rates from `references/bid-frameworks.md` Part 2 for any VFX shots), and deliverables.

Then proceed to **Step 6** (Labor Cost Research) and **Step 7** (Manhour & Schedule Estimation) using the live action frameworks from Part 3 of the reference file.

---

## Step 5: Shot Analysis

From the script, extract shot requirements:
- Total estimated shot count
- Shot complexity categories: **simple** (cut, hold), **medium** (character interaction, camera move), **complex** (multi-character, FX-heavy, environment-establishing)
- Any rig-specific shots (wire removal, plate compositing for hybrid)
- For animation: estimate total seconds of finished animation by scene

---

## Step 6: Regional Calibration + Labor Cost Research

**Read `references/bid-frameworks.md`, Part 1 now.**

### Step 6A: Apply Regional Calibration

Using the city and country provided by the user, identify:
- The **Rate Index** for that region
- The **Manhour Adjustment** for that region

For Sub-Saharan Africa and Asia, use the detailed sub-regional tables. State which row of the regional table you are applying and note it in the spreadsheet.

### Step 6B: Web-Search Current Rates (mandatory — do not hallucinate)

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

### Step 6C: Release Territory Quality Calibration

Using the **primary release territory** from Step 1 and the **production location**, determine whether the bid needs to account for quality benchmarking to the release market's standards:

- If the production location and release territory are in the **same market tier** (e.g., produced in Nigeria, released in Africa), use local pipeline norms.
- If the release territory demands a **higher technical standard** than the production location's typical output (e.g., produced in Lagos, released globally on a major streamer), the bid must account for:
  - Senior supervision roles sourced from or benchmarked to the release territory's industry standards
  - Additional QC passes and revision rounds
  - Possible outsourcing of technically demanding pipeline stages (e.g., compositing, color grading, sound mix) to facilities that meet the release territory's deliverable specs

**Web-search the supervision and senior talent rates for the release territory** using the same sourcing rules as Step 6B. Add these as line items in the bid, clearly labeled as release-territory-driven costs.

---

## Step 7: Manhour & Schedule Estimation

**Read `references/bid-frameworks.md` now.**

Using the asset breakdown (Step 4), shot analysis (Step 5), and rates (Step 6):

1. Assign manhour estimates to each asset sub-task using frameworks in the reference file
2. Apply the city/country rates to get dollar costs per task
3. Build a production schedule:
   - **Pre-production**: design, asset builds, approvals
   - **Production**: animation, shot assembly
   - **Post-production**: compositing, sound, delivery
4. For **episodic**: calculate per-episode cost, then flag amortized assets (series assets built once, used across all episodes) to show true per-episode vs. series cost split

---

## Step 8: Generate the Spreadsheet

Read `/mnt/skills/public/xlsx/SKILL.md` for technical implementation.

Create an `.xlsx` file with the following tabs:

### Tab 1: Summary
- Project name, format (film/episodic), animation style
- City / country, research date
- Total budget, total manhours, estimated schedule (weeks)
- High-level cost breakdown by phase (pie-ready data)

### Tab 2: Asset Breakdown
Columns: `Asset Name | Category | Sub-Category | Complexity | # Variants | Sub-Tasks | Manhours per Sub-Task | Total Manhours | Unit Rate | Total Cost`

All totals use Excel SUM formulas, not hardcoded values.

### Tab 3: Shot List
Columns: `Scene # | Description | Shot Type | Complexity | Animated Seconds | Est. Manhours | Cost`

### Tab 4: Manhours
Columns: `Role | Phase | Task | Manhours | Rate ($/hr) | Subtotal`
- Grouped by Pre-production / Production / Post-production
- Running total per phase, grand total at bottom

### Tab 5: Schedule
A week-by-week Gantt-style layout:
- Rows: major deliverables / milestones
- Columns: weeks (Week 1, Week 2 … Week N)
- Mark cells X or shade them for active weeks

### Formatting
- Professional font (Arial or Calibri)
- Color coding: blue for hardcoded inputs, black for formulas, yellow for cells requiring user input/confirmation
- Source notes on all researched rate cells
- Zero formula errors before delivery

---

## Step 9: Deliver and Clarify

Save the file to `/mnt/user-data/outputs/[ProjectName]_Production_Bid.xlsx` and present it.

After presenting, offer:
> "Would you like me to adjust any assumptions — rates, manhour estimates, schedule compression, or episode count?"

---

## Important Flags to Always Raise

- **Unverifiable rates**: note clearly, use bracketed estimates
- **Script ambiguity**: scenes that are visually underspecified (add a complexity buffer note)
- **Union vs. non-union**: if the city has known guild presence, flag the cost differential
- **Episodic amortization**: always distinguish one-time series costs from recurring per-episode costs
- **Revision rounds**: recommend building in 2–3 revision rounds per asset type in manhour estimates; note this assumption explicitly
