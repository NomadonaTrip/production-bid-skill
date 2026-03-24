# production-bid

An [Agent Skill](https://agentskills.io) for bidding film, episodic, and commercial/ad productions from a script or creative brief.

Works with Claude Code, Cursor, Gemini CLI, and any agent that supports the Agent Skills open standard.

Upload or paste a production script, creative brief, or storyboard and get a structured cost estimate: asset breakdowns, manhour calculations, department budgets, talent usage/buyout modeling, deliverable matrices, production schedules, and a formatted `.xlsx` bid document — all calibrated to your production location and release market.

## What it does

1. **Reads your script or brief** (PDF, pasted text, creative brief, storyboard) and extracts every asset: characters, sets, props, vehicles, VFX, crowds, product hero shots
2. **Detects production type** (animation, live action, hybrid) and confirms with you before proceeding
3. **Classifies animation style** (CGI, 2D, anime, stop motion, cutout, hybrid, mixed media, motion graphics) if applicable
4. **Identifies ad/commercial projects** and collects ad-specific metadata: product, ad format, target lengths, aspect ratios, talent usage scope, agency involvement, stakeholder role
5. **Breaks down the full pipeline** into sub-tasks with manhour estimates per asset, using style-specific pipelines
6. **For ads: layers on commercial-specific costs** — talent buyout/usage fees, deliverable multiplication (length x aspect ratio variants), agency commission, music sync licensing
7. **Researches real labor rates** for your city and country via web search — flags gaps instead of guessing
8. **Calibrates for release territory** — a project produced in Lagos for African broadcast is bid differently than one produced in Lagos for Netflix global
9. **Generates a multi-tab `.xlsx` bid** with summary, asset breakdown, shot list, manhours, schedule, and (for ads) talent usage and deliverable matrix tabs

## Supported production types

| Type                         | Coverage                                                                                                    |
| ---------------------------- | ----------------------------------------------------------------------------------------------------------- |
| **CGI / 3D Animation**       | Full pipeline: concept, modeling, rigging, texturing, surfacing, lookdev, groom; shot production broken out by discipline (layout, animation, FX/CFX, lighting, rendering, compositing) |
| **2D Traditional / Digital** | Character design, background painting, animation rate (FSPD), clean-up, compositing                         |
| **Anime**                    | Japanese pipeline: genga/douga/sakkan, per-cut estimation, outsourcing rate tables                          |
| **Cutout / Limited**         | Puppet rig builds, swap libraries, Harmony/Spine/AE pipelines                                               |
| **Stop Motion**              | Puppet fabrication, set construction, maintenance budgets, frame capture rates                              |
| **Live Action**              | Department-by-department breakdown (camera, art, G&E, sound, stunts, etc.), shoot day estimation            |
| **Motion Graphics**          | Style frames, icon/illustration libraries, kinetic typography, After Effects/C4D pipelines                  |
| **Hybrid / VFX-Heavy**       | Mixed routing — animation pipeline for animated segments, department breakdown for live action              |
| **TV Commercial**            | All of the above + talent buyout/usage fees, deliverable multiplication, agency fees, AICP-aligned sections |
| **Social / Digital Ad**      | Compressed timelines, multi-aspect-ratio delivery, platform-specific versioning                             |
| **Branded Content**          | Longer-form ad content with storytelling structure + ad cost overlays                                       |

## Regional coverage

Rate indices and manhour adjustments for:

- North America, Western Europe, Eastern Europe, Australia/NZ
- Japan, South Korea, China, India, Southeast Asia
- Sub-Saharan Africa (detailed sub-regional: South Africa, Nigeria, Kenya, Ghana, Ethiopia, East Africa)
- North Africa / MENA, Latin America

All rates are web-searched at bid time. The regional tables serve as fallbacks only — and are clearly flagged when used.

## Install

### Option 1: npx (recommended)

```bash
npx skills add NomadonaTrip/production-bid
```

You can also target a specific agent or install globally:

```bash
# Install globally (available across all projects)
npx skills add NomadonaTrip/production-bid --global

# List skills in the repo without installing
npx skills add NomadonaTrip/production-bid --list
```

### Option 2: Claude.ai (web interface)

Requires a Pro, Max, Team, or Enterprise plan with code execution enabled.

1. Download [`production-bid.zip`](https://github.com/NomadonaTrip/production-bid/releases) from the latest release (or zip the `production-bid/` directory yourself)
2. Go to **claude.ai > Settings > Features**
3. Upload the zip file
4. The skill activates automatically when you upload a script and ask for a bid

> **Note**: Web search availability on claude.ai depends on your plan and admin settings. If web search is unavailable, rate research (Step 6B) will fall back to the regional index tables and flag all rates as unverified.

### Option 3: Manual clone (Claude Code)

Clone the repo and copy the skill directory into your agent's skills location:

```bash
git clone https://github.com/NomadonaTrip/production-bid.git
cp -r production-bid/production-bid/ ~/.claude/skills/production-bid/
```

### Verify

After install, the skill triggers automatically on phrases like "bid this script", "production budget", "animation budget", "commercial bid", "ad budget", "TV spot budget", or "how much will this cost to produce". In Claude Code, you can also invoke it directly with `/production-bid`.

### Compatibility

This skill follows the [Agent Skills specification](https://agentskills.io/specification) and works across:

- **Claude.ai** — upload as zip via Settings > Features (Pro/Max/Team/Enterprise)
- **Claude Code** — install via npx or manual clone
- **Claude Agent SDK** — place in `.claude/skills/` and add `"Skill"` to `allowed_tools`
- **Cursor, Gemini CLI, and other Agent Skills-compatible tools**

## Usage

1. Start a Claude Code session
2. Upload a script PDF, creative brief, or storyboard — or paste the text
3. Say something like: "Bid this script", "Bid this commercial", or "Break down this ad for production"
4. The skill will ask you for:
   - **City and country** of production
   - **Delivery format** (theatrical, streaming, broadcast, festival, TV commercial, social, digital)
   - **Primary release territory** (domestic, regional, global)
   - **Episode count and runtime** (if episodic)
   - For ads: **product/brand, ad format, target lengths, aspect ratios, talent usage scope, agency involvement**
5. It detects the production type and animation style, then asks you to confirm
6. For ads: it asks your **stakeholder role** (production company, agency, client, freelancer) to determine fee structure
7. It researches rates, builds the asset breakdown, and generates the bid spreadsheet

## File structure

```
production-bid/
├── SKILL.md                             # Main skill definition (workflow logic)
└── references/
    ├── bid-frameworks.md                # Manhour baselines (incl. per-discipline CGI
    │                                    # shot production), regional calibration,
    │                                    # live action departments, schedule frameworks,
    │                                    # contingency, union/guild flags
    ├── animation-pipelines.md           # Style detection signals, per-style asset
    │                                    # build pipelines, CGI shot production pipeline,
    │                                    # complexity multipliers
    ├── ad-commercial-frameworks.md      # Ad format definitions, talent buyout rates,
    │                                    # agency fees, deliverable multiplication,
    │                                    # AICP section mapping, ad schedules
    └── spreadsheet-style-guide.md       # Colors, fonts, number formats, layout
                                         # structure, quality checklist for .xlsx output
```

## How the workflow operates

```
Script/Brief In ──► Metadata Collection ──► Production Type Detection (HITL) ──►
               ──► Animation Style (HITL) ──► Asset Breakdown ──►
               ──► [If Ad: Stakeholder Role (HITL) ──► Ad Overlay:
                    Talent Buyout + Deliverable Matrix + Agency Fees] ──►
               ──► Shot Analysis ──► Rate Research (web search) ──►
               ──► Release Territory Calibration ──►
               ──► Manhour & Schedule Estimation ──► .xlsx Bid Output
```

**HITL** = Human-in-the-Loop checkpoint. The system makes its best guess from script cues, then waits for your explicit confirmation before proceeding. You always have the final say on production type and animation style.

## Key design decisions

- **Rates are never hallucinated.** Every rate is web-searched and sourced. When data is unavailable for a region, the bid flags it explicitly with a warning rather than silently estimating.
- **Release territory drives quality calibration.** If your release market demands higher technical standards than your production location's typical output, the bid accounts for supervision, additional QC, and possible outsourcing of pipeline stages.
- **Episodic budgets split amortized vs. per-episode costs.** Series assets (built once) are separated from recurring per-episode production costs.
- **Regional tables are fallbacks, not defaults.** The Rate Index and Manhour Adjustment tables exist for regions where web search yields no results. They're always flagged when used.
- **Ad support is an overlay, not a fork.** Animated ads still use the same character/set/prop pipeline as animated films. Live action ads still use the same department structure. The ad-specific step (4C) adds talent usage, deliverables, and agency fees on top — no duplication of core logic.
- **CGI shot production is broken out by discipline.** Layout, animation, FX/CFX, lighting, rendering, and compositing appear as separate line items in both the manhours and schedule tabs — never collapsed into a single "animation" line. This gives the client an accurate view of the pipeline and prevents underestimation.
- **Stakeholder role shapes the bid.** Whether you're a production company, agency, client, or freelancer determines what fee layers are included.

## Contributing

Issues and pull requests welcome. The skill is structured so that:

- **SKILL.md** controls the workflow logic and user interaction
- **references/bid-frameworks.md** contains all numerical baselines and rate tables
- **references/animation-pipelines.md** contains style detection and pipeline definitions
- **references/ad-commercial-frameworks.md** contains ad-specific cost categories and schedules

To test changes locally, copy your modified files to `~/.claude/skills/production-bid/` and run the skill against a test script.

## License

MIT
