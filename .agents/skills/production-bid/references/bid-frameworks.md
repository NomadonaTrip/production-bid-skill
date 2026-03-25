# Bid Frameworks Reference

## Part 1: Regional Calibration System

**Always apply regional calibration before calculating costs.** Two variables differ by region:
1. **Rate Index** — cost per manhour relative to North America baseline (1.0)
2. **Manhour Adjustment** — additional hours needed due to pipeline maturity, revision cycles, and technical depth of local talent pool

The Manhour Adjustment is not a quality judgment — it reflects real structural factors: access to training, industry infrastructure, pipeline tool familiarity, and how established the local animation/film industry is. Studios in emerging markets frequently produce excellent work but may require more passes or have longer learning curves on specialized tools (e.g., Houdini FX, FACS rigging).

---

### Regional Reference Table

| Region | Key Hubs | Rate Index | Manhour Adjustment | Notes |
|--------|----------|-----------|-------------------|-------|
| **North America** | Los Angeles, New York, Toronto, Vancouver | 1.0 (baseline) | 1.0× | Union rates add ~30%; Toronto/Vancouver ~15% below LA |
| **Western Europe** | London, Paris, Berlin, Amsterdam | 0.85–1.10 | 1.0× | France CNC animation incentives; UK post-Brexit cost advantages |
| **Eastern Europe** | Warsaw, Prague, Kyiv, Bucharest | 0.35–0.55 | 1.05× | Technically strong; slight overhead for remote coordination |
| **Australia / NZ** | Sydney, Melbourne, Auckland | 0.75–0.90 | 1.0× | Screen Australia rebates apply |
| **Japan** | Tokyo, Osaka | 0.40–0.60 | 1.0× | Low animator rates; very high pipeline discipline |
| **South Korea** | Seoul, Busan | 0.35–0.50 | 1.0× | Premier anime outsourcing hub; high douga throughput |
| **China** | Shanghai, Beijing, Shenzhen | 0.25–0.45 | 1.05× | Massive capacity; quality variance; IP caution advised |
| **India** | Mumbai, Pune, Hyderabad, Bengaluru | 0.20–0.35 | 1.10× | Strong CGI/VFX sector; 2D pipeline less mature |
| **Southeast Asia** | Manila, Jakarta, Bangkok, Ho Chi Minh City | 0.15–0.30 | 1.10–1.20× | Philippines strongest for anime douga outsourcing |
| **Sub-Saharan Africa** | See sub-regional table below | See below | See below | |
| **North Africa / MENA** | Cairo, Casablanca, Dubai | 0.20–0.40 | 1.15× | Strong motion graphics; 3D CGI emerging |
| **Latin America** | São Paulo, Buenos Aires, Bogotá, Mexico City | 0.25–0.45 | 1.05× | Argentina strong in 2D and design; Mexico growing in CGI |

---

### Sub-Saharan Africa — Detailed Regional Breakdown

Sub-Saharan Africa is not a monolithic market. Treat each sub-region separately.

| Sub-Region | Key Production Hubs | Rate Index | Manhour Adjustment | Context |
|------------|--------------------|-----------|--------------------|---------|
| **South Africa** | Cape Town, Johannesburg | 0.25–0.40 | 1.10× | Most technically mature SSA market; strong live action and VFX pipeline; established commercial production infrastructure |
| **Nigeria** | Lagos | 0.15–0.25 | 1.25–1.40× | Fastest-growing creative economy in SSA; Nollywood live action base is world-class; animation emerging rapidly (Bino & Fino, Leti Arts); deep motion graphics talent |
| **Kenya** | Nairobi | 0.15–0.22 | 1.25–1.35× | Strong motion graphics and 2D digital; growing animation community; tech-forward city |
| **Ghana** | Accra | 0.12–0.20 | 1.30–1.45× | Exceptional illustrators and concept artists; pipeline/production management still developing |
| **Ethiopia** | Addis Ababa | 0.10–0.18 | 1.40–1.55× | Strong live action; animation nascent |
| **Tanzania / Uganda / Rwanda** | Dar es Salaam, Kampala, Kigali | 0.10–0.18 | 1.40–1.60× | Early-stage markets; Rwanda investing in creative economy; strong individual talent, limited studio infrastructure |

#### What the Manhour Adjustment Means for SSA

Higher manhour adjustments reflect: less familiarity with industry-standard pipeline tools (improving rapidly), more revision cycles to reach international broadcast standard, and infrastructure factors (power, render access, bandwidth).

**SSA competitive advantages** — not to be overlooked:
- Concept art, illustration, and character design quality is exceptionally high in Lagos, Nairobi, and Cape Town at very low rates
- Motion graphics and 2D digital animation routinely at par with Eastern Europe in quality
- Local storytelling authenticity is a value-add that cannot be sourced elsewhere
- South Africa's live action and VFX pipeline rivals mid-tier European markets

For international co-productions with SSA studios, budget a **co-production supervision** line:
- Senior supervising producer (embedded): $3,000–$6,000/week + travel + per diem
- This is often the highest single-role cost in an SSA animation project

---

### How to Apply Regional Calibration

```
Adjusted Manhours = Base Manhours × Manhour Adjustment
Cost = Adjusted Manhours × Local Hourly Rate

Local Hourly Rate = N. America Base Rate × Rate Index
  (use actual researched rates whenever available — always preferred)
```

State all assumptions and sources in the spreadsheet.

---

## Part 2: Animation Manhour Baselines

*All figures are North America baseline. Apply regional calibration from Part 1.*

---

### CGI / 3D Animation

#### Character (full hero build)

| Sub-Task | Base Manhours |
|----------|--------------|
| Concept Art (4-view + expressions) | 24 hrs |
| Modeling | 65 hrs |
| UV Unwrapping | 12 hrs |
| Rigging (body) | 35 hrs |
| Facial Rig (blend shapes / FACS) | 30 hrs |
| Texturing (all maps) | 28 hrs |
| Surfacing / Shading | 20 hrs |
| Lookdev + Approval | 12 hrs |
| Groom (hair/fur, if applicable) | 28 hrs |
| **TOTAL (no groom)** | **~226 hrs** |
| **TOTAL (with groom)** | **~254 hrs** |

Supporting character: × 0.6. Background character: × 0.25.

#### Environment / Hero Set (CGI)

| Sub-Task | Base Manhours |
|----------|--------------|
| Concept Art | 20 hrs |
| Modeling (hero elements + dressing) | 110 hrs |
| UV Unwrapping | 20 hrs |
| Texturing | 40 hrs |
| Surfacing / Shading | 28 hrs |
| Lighting Rig | 22 hrs |
| Lookdev | 14 hrs |
| **TOTAL** | **~254 hrs** |

Passing/background set: × 0.3.

#### Prop (CGI, hero prop)

| Sub-Task | Base Manhours |
|----------|--------------|
| Concept Art | 8 hrs |
| Modeling | 18 hrs |
| UV + Texturing | 12 hrs |
| Shading | 6 hrs |
| Rigging (if interactive) | 12 hrs |
| **TOTAL** | **~56 hrs** |

Background prop: 10 hrs total.

#### VFX Shot (CGI, per 5-second shot)

| Type | Base Manhours |
|------|--------------|
| Simple particle (dust, sparks) | 12 hrs |
| Fire / smoke simulation | 30 hrs |
| Water / fluid simulation | 60 hrs |
| Destruction / rigid body | 45 hrs |
| Crowd simulation (50 agents) | 40 hrs |

#### CGI Shot Production — Per-Discipline Manhours (per 5-second shot)

These are **shot production** hours — the work done after assets are built. Each discipline is a separate line item in the bid.

| Discipline | Simple Shot | Medium Shot | Complex Shot |
|-----------|------------|------------|-------------|
| **Layout** | 4–6 hrs | 6–10 hrs | 10–16 hrs |
| **Animation** | 8–16 hrs | 16–32 hrs | 32–60 hrs |
| **FX / CFX** | 0–4 hrs | 8–16 hrs | 16–40 hrs |
| **Lighting** | 4–6 hrs | 6–12 hrs | 12–20 hrs |
| **Rendering** | 2–4 hrs | 4–8 hrs | 8–16 hrs |
| **Compositing** | 4–8 hrs | 8–14 hrs | 14–24 hrs |

**Shot complexity definitions:**
- **Simple**: Static or slow camera, 1–2 characters, no FX, standard lighting
- **Medium**: Camera move, character interaction, cloth/hair sims, atmosphere
- **Complex**: Multi-character action, fluid/destruction FX, complex lighting setups, crowd elements

**Notes:**
- FX/CFX varies dramatically by shot — a dialogue shot with no sims may be 0 hrs; a shot with fluid simulation can exceed 60 hrs. Estimate per shot, not as an average.
- Rendering hours are **artist time** (setup, troubleshooting, pass management, farm monitoring), not render farm wall-clock time. Farm compute costs are a separate line item.
- These hours are **in addition to** asset build hours above. Asset builds feed into shot production.

---

### 2D Traditional / Digital Animation

#### Character Design Package

| Sub-Task | Base Manhours |
|----------|--------------|
| Concept + Turnaround (4-view) | 16 hrs |
| Expression Sheet | 9 hrs |
| Color Model | 6 hrs |
| **TOTAL** | **~31 hrs** |

#### Background / Location (hero location)

| Sub-Task | Base Manhours |
|----------|--------------|
| Rough Layout | 6 hrs |
| Clean Layout | 9 hrs |
| Background Painting | 28 hrs |
| **TOTAL** | **~43 hrs** |

#### Animation Rate — Finished Seconds Per Day (FSPD)

| Quality Tier | FSPD (N. America baseline) |
|-------------|---------------------------|
| Broadcast TV (limited animation) | 5–8 sec/day |
| Premium TV / Streaming | 2–4 sec/day |
| Theatrical | 0.5–1.5 sec/day |

`Total seconds ÷ FSPD × 8 hrs = animation manhours`

Add: clean-up (30–50% of rough time), effects animation (4–20 hrs/FX element), compositing (2–6 hrs/shot TV; 6–16 hrs/shot theatrical).

Apply Manhour Adjustment from Part 1 to the total animation manhour figure.

---

### Anime Pipeline

Anime is priced by the **cut** (カット), not the shot. Key animation (genga) and in-between animation (douga) are separately priced labor categories.

#### Per-Cut Manhour Estimates

| Cut Type | Key Animation (genga) | In-Between Animation (douga) | Compositing (satsuei) |
|----------|----------------------|-----------------------------|-----------------------|
| Simple (hold, pan, minimal movement) | 4–8 hrs | 2–4 hrs | 1–2 hrs |
| Medium (character action, dialogue) | 8–18 hrs | 4–10 hrs | 2–4 hrs |
| Complex (full body action, crowd) | 18–40 hrs | 10–20 hrs | 4–8 hrs |
| Sakuga (high-impact, fluid animation) | 30–80 hrs | 15–30 hrs | 6–12 hrs |

Sakuga cuts are exceptional moments of high-frame-rate animation — budget 2–6 per 24-min episode.

#### Character Design Package (Anime)

| Sub-Task | Base Manhours |
|----------|--------------|
| Character Design + Turnaround | 20 hrs |
| Expression Sheet | 10 hrs |
| Color Design (base + C1 shadow + highlight) | 8 hrs |
| Costume Variants | 6 hrs each |
| **TOTAL (base character)** | **~38 hrs** |

#### Background (Anime, per unique BG)

| Sub-Task | Base Manhours |
|----------|--------------|
| BG Design / Layout rough | 6 hrs |
| Finished BG Painting | 20–40 hrs |
| **TOTAL** | **~26–46 hrs** |

#### Animation Director (Sakkan) Correction Time

Budget 20–35% of genga time for animation director correction passes. Non-negotiable for on-model consistency.

#### Douga Outsourcing Rate Index

| Outsource Destination | Rate Index | Notes |
|----------------------|-----------|-------|
| South Korea | 0.35–0.50 | Highest reliability for anime douga |
| Philippines | 0.15–0.28 | Strong throughput, growing quality |
| Vietnam | 0.12–0.22 | Competitive, improving rapidly |
| China | 0.20–0.35 | Large capacity; IP caution advised |
| India | 0.18–0.30 | Growing in anime-adjacent work |

---

### Cutout / Limited Animation

#### Character Rig Build

| Sub-Task | Base Manhours |
|----------|--------------|
| Character Design | 14 hrs |
| Part Separation + Cleanup | 9 hrs |
| Rigging in Software | 15 hrs |
| Facial Swap Library | 6 hrs |
| Walk/Run Cycle | 7 hrs |
| **TOTAL** | **~51 hrs** |

Animation rate: 8–15 finished sec/day (TV), 4–8 (premium). Compositing: 1–3 hrs/shot.

---

### Stop Motion

#### Puppet Build

| Sub-Task | Base Manhours |
|----------|--------------|
| Armature fabrication | 60 hrs |
| Foam body / casting | 45 hrs |
| Surface / skin | 30 hrs |
| Costume / wardrobe | 40 hrs |
| Replacement face library (30 faces) | 60 hrs |
| Painting / finishing | 15 hrs |
| **TOTAL** | **~250 hrs** |

#### Set Build (Stop Motion)

| Sub-Task | Base Manhours |
|----------|--------------|
| Structural carpentry | 40 hrs |
| Surface texturing / painting | 28 hrs |
| Props + set dressing | 40 hrs |
| Lighting setup | 15 hrs |
| **TOTAL** | **~123 hrs** |

Animation rate: 2–4 finished sec/day. Wire/rig removal: 1–3 hrs/shot.

---

## Part 3: Live Action Bid Framework

Live action bids are organized **above the line** (creative/talent) and **below the line** (crew, equipment, logistics).

### Script Analysis for Live Action

From the script, extract:
- Total scene count and unique location count
- Estimated shoot days (see formula below)
- Cast size: stars, supporting, day players, extras
- Practical effects (pyro, rain, mechanical rigs)
- Stunt sequences
- VFX plate shots (flag for post budget)
- Night shoots (carry cost premium)
- Location types: controlled (studio/backlot) vs. practical

#### Shoot Day Estimation

```
Pages per day benchmarks:
Drama / dialogue-heavy:       2–4 pages/day
Action / stunt-heavy:         1–2 pages/day
Commercial / music video:     0.5–1 page/day
Documentary-style / improv:   4–8 pages/day

Estimated Shoot Days = Script Pages ÷ Pages Per Day
Add 10–15% buffer days for company moves, weather, and reshoots.
```

---

### Department Breakdown — Below the Line

#### Camera Department

| Role | Day Rate (N. America) |
|------|----------------------|
| Director of Photography | $1,200–$3,500/day |
| Camera Operator | $600–$1,200/day |
| 1st AC (Focus Puller) | $450–$900/day |
| 2nd AC (Clapper/Loader) | $300–$600/day |
| DIT (Digital Imaging Tech) | $500–$1,000/day |
| Camera PA | $150–$250/day |

Camera + lens package rental: $1,500–$8,000/day.

#### Art Department

| Role | Week Rate (N. America) |
|------|------------------------|
| Production Designer | $1,500–$4,000/week |
| Art Director | $1,200–$2,500/week |
| Set Decorator | $1,000–$2,000/week |
| Props Master | $900–$1,800/week |
| Props Buyer | $700–$1,400/week |
| Set Dressers (× 2–4) | $500–$900/week each |
| Construction Coordinator | $1,200–$2,200/week |

Set construction: $5,000–$150,000+ per built set.

#### Grip & Electric

| Role | Day Rate (N. America) |
|------|-----------------------|
| Gaffer | $700–$1,500/day |
| Key Grip | $600–$1,200/day |
| Best Boy Electric | $450–$900/day |
| Best Boy Grip | $450–$900/day |
| Electricians / Grips (× 2–6) | $300–$600/day each |

Lighting + grip equipment: $1,000–$6,000/day.

#### Sound Department

| Role | Day Rate (N. America) |
|------|-----------------------|
| Production Sound Mixer | $600–$1,400/day |
| Boom Operator | $350–$700/day |
| Sound Utility | $250–$450/day |

Sound kit: $300–$800/day.

#### Hair & Makeup

| Role | Day Rate (N. America) |
|------|-----------------------|
| Makeup Department Head | $500–$1,200/day |
| Key Hairstylist | $450–$1,000/day |
| Additional MUAs | $300–$700/day each |

SFX makeup (prosthetics, aging, wounds): $2,000–$20,000+ per appliance.

#### Wardrobe

| Role | Week Rate (N. America) |
|------|------------------------|
| Costume Designer | $1,200–$3,000/week |
| Costume Supervisor | $900–$1,800/week |
| Set Costumers (× 1–3) | $700–$1,400/week each |

Costume fabrication/purchase: estimate per script based on period and cast size.

#### Production Department

| Role | Week Rate (N. America) |
|------|------------------------|
| Line Producer / UPM | $2,000–$5,000/week |
| 1st AD | $1,500–$3,500/week |
| 2nd AD | $900–$1,800/week |
| Production Coordinator | $700–$1,400/week |
| Location Manager | $1,200–$2,500/week |
| Location Scout | $800–$1,600/week |

#### Stunts

| Item | Estimate |
|------|---------|
| Stunt Coordinator | $1,200–$3,000/day |
| Stunt Performers | $600–$1,500/day each |
| Stunt doubles (per principal) | $600–$1,200/day |
| Stunt rigging / equipment | Quote per gag |
| Insurance premium on stunt days | Add 15–25% to stunt sub-budget |

Flag every stunt sequence in the script. Each gag requires its own sub-budget.

#### Practical Special Effects (On-Set)

| Type | Typical Range |
|------|--------------|
| Rain tower setup | $2,000–$8,000/day |
| Fire / pyrotechnics (per setup) | $3,000–$20,000 |
| Wind / atmosphere | $1,000–$4,000/day |
| Mechanical rigs (cars, wire work) | $5,000–$50,000+ per gag |
| SFX Supervisor | $1,200–$2,500/day |

#### Catering & Craft Services

- Catering: $35–$65 per person/day
- Craft services: $8–$15 per person/day
- Multiply by total crew + cast headcount

#### Transportation

- Picture cars: $300–$1,500/day per vehicle
- Grip/electric truck: $400–$1,200/day
- Production vans: $200–$600/day
- Star trailers / honeywagons: $400–$1,000/day per unit
- Transportation Coordinator + drivers: $800–$2,000/day total

#### Location & Studio Fees

- Stage rental: $2,000–$25,000/day (size and market dependent)
- Practical location fees: $500–$10,000/day (highly variable)
- Permits: $250–$5,000 per permit/day

---

### Above the Line (Live Action)

| Item | Estimate Range |
|------|---------------|
| Director | $5,000–$100,000+/week (profile-dependent) |
| Executive Producers | 3–5% of budget (negotiated) |
| Writer / Script | Negotiated; WGA minimums if applicable |
| Lead cast | $5,000–$500,000+/week |
| Supporting cast | $500–$10,000/day |
| Day players | $500–$2,500/day |
| Extras / Background | $100–$200/day each |
| Casting Director | $500–$2,000/week |

For union productions: apply SAG-AFTRA, DGA, and WGA minimums. Always flag union vs. non-union.

---

### Post Production (Live Action)

| Item | Estimate |
|------|---------|
| Editor | $1,500–$4,000/week |
| Assistant Editor | $800–$1,600/week |
| Editing suite (if external) | $300–$1,500/day |
| VFX (use CGI pipeline rates from Part 2) | Per shot |
| Color Grading (DI) | $5,000–$60,000 depending on runtime + facility |
| Sound Design | $2,000–$15,000 per 30 minutes |
| ADR | $500–$3,000/session + talent fees |
| Original Score | $5,000–$150,000+ depending on composer |
| Music Licensing (sync) | $500–$50,000+ per track |
| Deliverables / QC / Mastering | $2,000–$15,000 depending on platform specs |

---

### Live Action Schedule Framework

| Phase | Duration |
|-------|---------|
| Development / Script | Variable |
| Pre-production | 4–12 weeks |
| Principal Photography | Estimated shoot days + 20% buffer |
| Post (cut to picture lock) | 8–24 weeks |
| VFX post (if applicable) | Overlaps edit; add 4–16 weeks |
| Sound + Music | 4–8 weeks (final phase) |
| Delivery / QC | 2–4 weeks |

---

## Part 4: Animation Schedule Frameworks

### CGI / 3D — Schedule with Shot Production Disciplines

For CGI projects, **always break shot production into its constituent disciplines** in the schedule. Do not use a single "Production Animation" line — this hides the pipeline from the client and leads to inaccurate timelines.

#### Feature Animation (CGI)

| Phase | Duration |
|-------|---------|
| Script + Storyboard | 2–4 months |
| Design (characters, sets, props) | 4–8 months |
| Asset Build (model, rig, texture, shade, lookdev) | 6–12 months |
| **Shot Production:** | |
| — Layout | 2–4 months |
| — Animation | 4–10 months |
| — FX / CFX | 2–6 months |
| — Lighting | 2–4 months |
| — Rendering | 1–3 months |
| — Compositing | 2–4 months |
| Post (sound, music, grade, delivery) | 3–6 months |
| **Typical total** | **18–48 months** |

#### Episodic Animation, CGI (30-min episode)

| Phase | Duration |
|-------|---------|
| Series Design (pilot only) | 3–6 months |
| Per-Episode Storyboard | 2–4 weeks |
| **Per-Episode Shot Production:** | |
| — Layout | 1–2 weeks |
| — Animation | 3–6 weeks |
| — FX / CFX | 2–4 weeks |
| — Lighting | 1–3 weeks |
| — Rendering | 1–2 weeks |
| — Compositing | 2–3 weeks |
| Per-Episode Post (sound, music, mix) | 2–4 weeks |
| **Per-episode (steady state)** | **12–24 weeks** |

Episodic productions stagger episodes 4–6 weeks apart. A 13-episode season runs multiple episodes in parallel.

#### CGI Commercial / Ad (30-second spot)

| Phase | Duration |
|-------|---------|
| Design + Style Frames | 1–2 weeks |
| Asset Build | 2–4 weeks |
| **Shot Production:** | |
| — Layout | 1–2 weeks |
| — Animation | 2–4 weeks |
| — FX / CFX | 1–3 weeks |
| — Lighting | 1–2 weeks |
| — Rendering | 0.5–1 week |
| — Compositing | 1–2 weeks |
| Post (sound, music, finishing) | 1–2 weeks |
| **Typical total** | **6–12 weeks** |

#### Pipeline Overlap (CGI)

Shot production disciplines overlap across shots — shot 1 may be in lighting while shot 5 is still in layout. The total calendar time is NOT the sum of all discipline durations. Typical pipeline parallelism compresses total shot production by 40–60%.

In the Schedule tab, show each discipline as its own row with active-week cells overlapping to reflect this parallelism. This gives the client an accurate picture of the pipeline and reveals where departments run concurrently.

### Non-CGI Animation Schedule Frameworks

For 2D, anime, cutout, stop motion, and motion graphics — these styles do not have the same multi-discipline shot production pipeline as CGI. Use a simpler phase breakdown appropriate to the style:

#### Feature Animation (non-CGI)

| Phase | Duration |
|-------|---------|
| Script + Storyboard | 2–4 months |
| Design (characters, sets, props) | 4–8 months |
| Asset Build | 4–8 months |
| Production Animation | 8–18 months |
| Post (comp, sound, music, grade) | 3–6 months |
| **Typical total** | **18–48 months** |

#### Episodic Animation, non-CGI (30-min episode)

| Phase | Duration |
|-------|---------|
| Series Design (pilot only) | 3–6 months |
| Per-Episode Storyboard | 2–4 weeks |
| Per-Episode Animation | 8–16 weeks |
| Per-Episode Post | 2–4 weeks |
| **Per-episode (steady state)** | **12–24 weeks** |

Episodic productions stagger episodes 4–6 weeks apart. A 13-episode season runs multiple episodes in parallel.

#### Amortized vs. Per-Episode Costs

Always split episodic budgets into:
- **Series assets** (built once) — amortized across all episodes
- **Per-episode assets** — episode-specific sets, props, guest characters
- **Per-episode production** — animation, voice, score, post

---

## Part 5: Contingency & Overhead

Apply to all production types:

| Item | Percentage |
|------|-----------|
| Revision rounds (2–3 per asset type) | 15–25% |
| Production management / coordination | 10–15% |
| Studio overhead (facilities, software licenses) | 10–20% |
| Contingency | 10–15% |
| **Total buffer** | **~45–75% on top of base** |

---

## Part 6: Union / Guild Flags by Country

| Country / Region | Relevant Union |
|-----------------|----------------|
| Canada | IATSE (various locals), ACTRA, NABET, DGC |
| USA | IATSE, SAG-AFTRA, Teamsters, DGA, WGA |
| UK | BECTU, Equity |
| Australia | MEAA |
| France | SPIAC-CGT |
| Japan | JAniCA, JPPA |
| South Africa | SASFED, SAGA |
| Nigeria | AGN (Actors Guild of Nigeria), TAMPAN |

Union rates typically run 20–40% above non-union market rates. Always web-search current minimum rates for the relevant guild — rates change annually.
