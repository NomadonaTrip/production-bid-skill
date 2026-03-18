# production-bid

An [Agent Skill](https://agentskills.io) for bidding film and animation productions from a script.

Works with Claude Code, Cursor, Gemini CLI, and any agent that supports the Agent Skills open standard.

Upload or paste a production script and get a structured cost estimate: asset breakdowns, manhour calculations, department budgets, production schedules, and a formatted `.xlsx` bid document — all calibrated to your production location and release market.

## What it does

1. **Reads your script** (PDF or pasted text) and extracts every asset: characters, sets, props, vehicles, VFX, crowds
2. **Detects production type** (animation, live action, hybrid) and confirms with you before proceeding
3. **Classifies animation style** (CGI, 2D, anime, stop motion, cutout, hybrid, mixed media, motion graphics) if applicable
4. **Breaks down the full pipeline** into sub-tasks with manhour estimates per asset, using style-specific pipelines
5. **Researches real labor rates** for your city and country via web search — flags gaps instead of guessing
6. **Calibrates for release territory** — a project produced in Lagos for African broadcast is bid differently than one produced in Lagos for Netflix global
7. **Generates a multi-tab `.xlsx` bid** with summary, asset breakdown, shot list, manhours, and a week-by-week schedule

## Supported production types

| Type | Coverage |
|------|----------|
| **CGI / 3D Animation** | Full pipeline: concept, modeling, rigging, texturing, surfacing, lookdev, groom |
| **2D Traditional / Digital** | Character design, background painting, animation rate (FSPD), clean-up, compositing |
| **Anime** | Japanese pipeline: genga/douga/sakkan, per-cut estimation, outsourcing rate tables |
| **Cutout / Limited** | Puppet rig builds, swap libraries, Harmony/Spine/AE pipelines |
| **Stop Motion** | Puppet fabrication, set construction, maintenance budgets, frame capture rates |
| **Live Action** | Department-by-department breakdown (camera, art, G&E, sound, stunts, etc.), shoot day estimation |
| **Hybrid / VFX-Heavy** | Mixed routing — animation pipeline for animated segments, department breakdown for live action |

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
npx skills add anthropics/production-bid
```

> Replace `anthropics/production-bid` with your actual `owner/repo` once published.

You can also target a specific agent or install globally:

```bash
# Install globally (available across all projects)
npx skills add NomadonaTrip/production-bid --global

# List skills in the repo without installing
npx skills add NomadonaTrip/production-bid --list
```

### Option 2: Manual clone

Clone the repo and copy the skill directory into your agent's skills location:

```bash
git clone https://github.com/NomadonaTrip/production-bid.git
cp -r production-bid/production-bid/ ~/.claude/skills/production-bid/
```

### Verify

After install, the skill appears in your Claude Code skill list. It triggers automatically on phrases like "bid this script", "production budget", "animation budget", or "how much will this cost to produce". You can also invoke it directly with `/production-bid`.

### Compatibility

This skill follows the [Agent Skills specification](https://agentskills.io/specification) and works with any compatible agent. It has been tested with Claude Code.

## Usage

1. Start a Claude Code session
2. Upload a script PDF or paste the script text
3. Say something like: "Bid this script" or "Break down this script for production"
4. The skill will ask you for:
   - **City and country** of production
   - **Delivery format** (theatrical, streaming, broadcast, festival)
   - **Primary release territory** (domestic, regional, global)
   - **Episode count and runtime** (if episodic)
5. It detects the production type and animation style, then asks you to confirm
6. It researches rates, builds the asset breakdown, and generates the bid spreadsheet

## File structure

```
production-bid/
├── SKILL.md                             # Main skill definition (9-step workflow)
└── references/
    ├── bid-frameworks.md                # Manhour baselines, regional calibration,
    │                                    # live action departments, schedule frameworks,
    │                                    # contingency, union/guild flags
    └── animation-pipelines.md           # Style detection signals, per-style asset
                                         # build pipelines, complexity multipliers
```

## How the workflow operates

```
Script In ──► Metadata Collection ──► Production Type Detection (HITL) ──►
          ──► Animation Style (HITL) ──► Asset Breakdown ──► Shot Analysis ──►
          ──► Rate Research (web search) ──► Release Territory Calibration ──►
          ──► Manhour & Schedule Estimation ──► .xlsx Bid Output
```

**HITL** = Human-in-the-Loop checkpoint. The system makes its best guess from script cues, then waits for your explicit confirmation before proceeding. You always have the final say on production type and animation style.

## Key design decisions

- **Rates are never hallucinated.** Every rate is web-searched and sourced. When data is unavailable for a region, the bid flags it explicitly with a warning rather than silently estimating.
- **Release territory drives quality calibration.** If your release market demands higher technical standards than your production location's typical output, the bid accounts for supervision, additional QC, and possible outsourcing of pipeline stages.
- **Episodic budgets split amortized vs. per-episode costs.** Series assets (built once) are separated from recurring per-episode production costs.
- **Regional tables are fallbacks, not defaults.** The Rate Index and Manhour Adjustment tables exist for regions where web search yields no results. They're always flagged when used.

## Contributing

Issues and pull requests welcome. The skill is structured so that:

- **SKILL.md** controls the workflow logic and user interaction
- **references/bid-frameworks.md** contains all numerical baselines and rate tables
- **references/animation-pipelines.md** contains style detection and pipeline definitions

To test changes locally, copy your modified files to `~/.claude/skills/production-bid/` and run the skill against a test script.

## License

MIT
