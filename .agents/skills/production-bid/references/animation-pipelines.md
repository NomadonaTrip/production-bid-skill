# Animation Pipelines Reference

## Style Detection Signals

Use these script and brief cues to classify animation style before confirming with the user.

| Style | Key Signals |
|-------|-------------|
| **CGI / 3D** | "3D world", volumetric lighting, crowd simulations, physically accurate environments, references to rendering or shaders |
| **2D Traditional / Digital** | Hand-drawn language, "animated" in classic sense, cel-style, frame-by-frame, references Miyazaki/Disney/Don Bluth aesthetics |
| **Anime** | Japanese animation conventions, genga/douga language, speed lines, exaggerated emotion, references to specific anime titles or genres (shonen, shojo, mecha, isekai), Japanese production terminology |
| **Cutout / Limited Animation** | South Park-style, paper puppet language, minimal movement, character parts described as rigid |
| **Stop Motion** | Puppet, claymation, tactile materials (fabric, clay, wire), references Laika/Aardman |
| **Motion Graphics / Kinetic** | Logo, text, abstract shape-based — common in explainer/brand video |
| **Hybrid 2D/3D** | BG environments in 3D, characters in 2D, common in modern TV animation |
| **Mixed Media** | Live action plates + animation, rotoscope, or photo-composite elements |

---

## Per-Style Asset Build Pipelines

Each entry below defines the **sub-tasks** required to build one asset of that type. Manhour estimates per sub-task are in `references/bid-frameworks.md`.

---

### CGI / 3D Animation

#### Character Build Pipeline
1. **Concept Art** — turnaround sheets (front/side/back/3/4), expression sheet, color palette
2. **Modeling** — base mesh construction (body, face, clothing, accessories)
3. **UV Unwrapping** — UV layout for all mesh components
4. **Rigging** — skeletal rig, facial blend shapes / FACS rig, corrective shapes
5. **Texturing** — diffuse, specular, roughness, normal maps
6. **Surfacing / Shading** — material assignments, shader development (SSS for skin, fabric weave, etc.)
7. **Lookdev** — lighting test renders, turntable review, approval pass
8. **Groom** (if applicable) — hair/fur simulation setup (XGen, Ornatrix, etc.)
9. **Cloth Simulation Setup** (if applicable)

#### Set / Environment Build Pipeline
1. **Concept Art** — establishing art, color/mood boards, detail callouts
2. **Modeling** — environment geo (hero elements + set dressing)
3. **UV Unwrapping**
4. **Texturing** — surface maps (diffuse, normal, roughness, AO)
5. **Surfacing / Shading** — material assignments
6. **Lighting Setup** — HDRI, practical lights, hero lighting rig
7. **Lookdev** — test renders with hero characters placed in set
8. **Crowd Population** (if applicable) — scatter assets, variation setup

#### Prop Build Pipeline
1. **Concept Art** (hero props only)
2. **Modeling**
3. **UV + Texturing**
4. **Shading**
5. **Rigging** (interactive props only)

#### VFX Build Pipeline (CGI)
1. **R&D / Development** — test simulations, technique sign-off
2. **Simulation** — fluid, cloth, destruction, particles
3. **Rendering** — separate passes (beauty, matte, AO, depth)
4. **Compositing** — integration with character/environment renders

#### CGI Shot Production Pipeline (per shot)

After assets are built, every CGI shot passes through these disciplines in sequence. Each discipline is a separate department with its own crew. Shots flow through the pipeline in a waterfall — shot 1 may be in lighting while shot 5 is still in layout.

**Always break these out as separate line items in the schedule and manhours tabs.** Do not collapse them into a single "animation" or "production" line.

1. **Layout** — Camera placement and lens selection, character staging and rough blocking, set dressing placement, establishing shot composition and timing
2. **Animation** — Character performance (body mechanics, acting, weight), facial animation and lip sync, secondary motion, animation director review and corrections
3. **FX / CFX** — Character FX: cloth simulation, hair/fur dynamics, muscle/skin deformation; Environmental FX: particles, smoke, fire, water, destruction; Simulation caching and art-direction passes
4. **Lighting** — Per-shot light rigs (key, fill, rim, practicals), shadow tuning and atmosphere, light linking (which lights affect which objects), look consistency across sequence
5. **Rendering** — Final frame rendering: beauty pass, utility passes (depth, motion vectors, cryptomatte, AO), render troubleshooting (noise, artifacts, memory), render farm queue management
6. **Compositing** — Multi-pass assembly, color correction and grading per shot, lens effects (DOF, bloom, flares, grain), sequence-level consistency QC, final pixel delivery

---

### 2D Traditional / Digital Animation

#### Character Build Pipeline
1. **Concept Art** — turnaround (front/side/back/3/4), expression sheet, color model
2. **Model Pack** — finalized model sheets, on-model guide
3. **Color Model** — approved palette, highlight/shadow specification
4. **Scene Planning** — size comparisons, field guides

#### BG / Set Pipeline
1. **Rough Layout** — scene composition sketch
2. **Clean Layout** — finalized field/camera pan layout
3. **Background Painting** — fully rendered background art

#### Prop Pipeline
1. **Prop Design** — on-model drawings
2. **Color Model**

#### Animation Pipeline (per shot)
1. **Layout / Pose** — key poses approved
2. **Rough Animation** — full action, timing pass
3. **Clean-Up** — clean lines on all frames
4. **Ink & Paint** (if digital: digital paint / fill)
5. **Effects Animation** — hand-drawn FX (fire, smoke, water, impact)
6. **Compositing** — BG + character layers, camera moves, color grade

---

### Cutout / Limited Animation (Digital)

#### Character Build Pipeline
1. **Character Design** — full color model, turnaround
2. **Part Separation** — split character into animatable layers (head, eyes, mouth, arms, hands, body, legs)
3. **Rigging in Software** — Harmony, After Effects, or Spine puppet rig
4. **Facial Swap Library** — mouth shapes (phonemes), eye blinks, eyebrow positions
5. **Walk/Run Cycle** — built as reusable asset

#### BG Pipeline
1. **BG Concept**
2. **BG Illustration** — flat color or textured, in cutout style
3. **Layer Separation** — foreground/midground/background for parallax

#### Animation Pipeline (per shot)
1. **Blocking** — key poses
2. **Breakdowns** — in-betweens for puppet
3. **Facial Sync** — lip sync swap pass
4. **Compositing** — layer assembly, camera, grade

---

### Stop Motion

#### Puppet / Character Build Pipeline
1. **Character Design** — sculpture maquette concept
2. **Armature Fabrication** — ball-and-socket or wire skeleton
3. **Foam Body** — carved foam latex or silicone body casting
4. **Skin / Surface** — latex, silicone, or fabric over foam
5. **Costume / Wardrobe** — hand-sewn miniature clothing
6. **Replacement Faces** (if used) — 3D printed or sculpted face swap library
7. **Head/Face Painting** — final painted surface

#### Set Build Pipeline
1. **Set Design** — scale drawings and material callouts
2. **Structural Build** — carpentry, foam core, or laser-cut base
3. **Surface Dressing** — texture, paint, miniature props
4. **Lighting Design** — practical miniature lights, shadow flagging

#### Puppet Maintenance
- Budget for ongoing puppet maintenance throughout production (torn fabric, armature repairs)
- Rule of thumb: 10–15% of puppet fabrication cost as maintenance buffer

#### Animation Pipeline (per shot)
1. **Shot Setup** — camera placement, lighting finalize
2. **Frame-by-Frame Capture** — Dragonframe or equivalent
3. **Digital Clean-Up** — wire/rig removal
4. **Compositing** — grade, VFX additions if any

---

### Anime (Japanese-Style Animation)

Anime has a distinct industrial pipeline unlike Western 2D animation. It separates **key animation** (genga) from **in-between animation** (douga) as distinct, separately-priced labor categories. Much in-betweening is outsourced — often offshore to South Korea, China, Philippines, or Vietnam.

#### Character Design Package
1. **Character Design** (キャラクターデザイン) — on-model sheets, front/side/back, proportion guide
2. **Expression Sheet** — key emotional states
3. **Costume Variants** — alternate outfits if applicable
4. **Color Design** (色彩設定) — base color, shadow color (C1/C2 shadow), highlight spec
5. **Character Reference Package** — compiled model book for animators

#### Background / Art Direction
1. **Image Board** (イメージボード) — visual tone reference
2. **Background Design / Layout** (美術設定) — location design sheets
3. **Background Painting** (背景) — finished production backgrounds per scene

#### Animation Pipeline (per cut / per scene)
Anime is measured in **cuts** (カット), not shots. Each cut goes through:

1. **Storyboard** (絵コンテ / ekonte) — director-drawn panel-by-panel breakdown
2. **Layout** (レイアウト) — rough positioning of characters + BG, camera field
3. **Key Animation** (原画 / genga) — key poses, breakdowns, timing marks drawn by key animator
4. **Animation Check** (作監修正 / sakkan) — animation director corrects key animation for on-model consistency
5. **In-Between Animation** (動画 / douga) — in-betweener draws all frames between keys
6. **Douga Check** — QC pass on in-betweens
7. **Scanning / Capture** (if paper-based) or **Digital Clean-Up** (if digital)
8. **Ink & Paint / Digital Color** (色塗り) — digital painting per frame per layer
9. **Compositing** (撮影 / satsuei) — layer comp, camera moves, effects, color grade

#### Effects Animation (エフェクト)
Hand-drawn effects are a distinct specialty:
- Energy beams, explosions, water, fire, smoke, impact frames (sakuga-style)
- Priced separately from character animation
- Estimate 4–16 hrs per FX cut depending on complexity

#### Role Structure (Anime-specific)
| Role | Japanese Term | Function |
|------|--------------|----------|
| Series Director | 監督 (Kantoku) | Creative lead |
| Character Designer | キャラクターデザイン | Designs + oversees characters |
| Animation Director | 作画監督 (Sakkan) | Corrects key animation for consistency |
| Key Animator | 原画マン (Genga-man) | Draws key frames |
| In-Between Animator | 動画マン (Douga-man) | Draws in-betweens |
| Background Director | 美術監督 | Art direction |
| Color Designer | 色彩設計 | Color palette authority |
| Photography Director | 撮影監督 | Compositing lead |

#### Outsourcing Model
Anime productions routinely outsource to reduce cost:
- **In-betweening** → South Korea, China, Philippines, Vietnam (see regional rates in bid-frameworks.md)
- **Background painting** → In-house or offshore
- **Digital color / ink & paint** → Often offshore
Flag the outsourcing destination in the bid — it significantly affects cost and schedule.

---

### Hybrid 2D/3D

Treat as CGI for environments and stop motion/2D for character pipeline, then add:
- **Style integration pass** — matching 2D character line weight / shading to 3D environments
- **Compositing overhead** — plan for heavier comp work due to mixed rendering pipelines

---

### Motion Graphics / Kinetic Typography

The dominant animation style for commercial/ad work, explainer videos, and branded content. Shape-driven, text-driven, or data-driven — minimal or no character animation.

#### Style Detection Signals
- Logo animation, brand identity motion, kinetic text
- Abstract shapes, geometric patterns, data visualization
- Explainer / educational content with diagrams
- Product feature callouts with animated icons
- No characters or very simple iconographic figures

#### Asset Build Pipeline

**Design System / Style Frame**
1. **Style Frame Design** — 2–4 key frames establishing visual language, color palette, typography
2. **Icon / Illustration Library** — custom icons, illustrated elements
3. **Typography Selection & Motion Rules** — font choices, animation behavior per text level

**Element Build Pipeline**
1. **Icon / Graphic Design** — vector illustrations, product diagrams
2. **Layout Design** — composition per scene, grid system
3. **Color & Typography Spec** — approved palette, font hierarchy

**Animation Pipeline (per scene)**
1. **Storyboard / Animatic** — timing pass with placeholder graphics
2. **Design Build** — finalized graphics per scene
3. **Animation** — keyframed motion (After Effects, Cinema 4D, Blender)
4. **Sound Design Sync** — motion tied to audio hits
5. **Compositing / Export** — final render, format variants

#### Manhour Estimates (per 30-second spot, N. America baseline)

| Sub-Task | Base Manhours |
|----------|--------------|
| Style frame design (2–4 frames) | 12–20 hrs |
| Storyboard / animatic | 8–16 hrs |
| Icon / illustration library (10–20 elements) | 16–30 hrs |
| Scene design (per scene, 4–8 scenes typical) | 4–8 hrs each |
| Animation (per scene) | 6–12 hrs each |
| Sound design sync | 4–8 hrs |
| Compositing / final render | 4–8 hrs |
| **TOTAL (30s spot, 6 scenes)** | **~80–160 hrs** |

Supporting character (simple figure/icon with motion): 8–16 hrs build + rig.

#### Tools
- After Effects (dominant), Cinema 4D, Blender, Cavalry, Rive
- Figma / Illustrator for design, imported to motion tools

---

## Complexity Multipliers

Apply these multipliers to base manhour estimates from `bid-frameworks.md`:

| Complexity Factor | Multiplier |
|-------------------|-----------|
| Hero character (>50% screen time) | 1.5× |
| Background character | 0.4× |
| Water / fluid simulation | 2.0× on FX tasks |
| Crowd (>50 agents) | 1.8× on crowd tasks |
| Hyper-realistic texture requirements | 1.3× on texturing/surfacing |
| Non-standard aspect ratio or stereo 3D | 1.2× on comp tasks |
| First-time style (no existing pipeline) | 1.4× across all tasks |
