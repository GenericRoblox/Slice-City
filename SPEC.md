# SPEC.md
## MOPED MAYHEM: Pizza Rush
### Game Design & Technical Specification Document

| | |
|---|---|
| **Document Version** | 1.0 |
| **Status** | Draft — Pre-Production |
| **Genre** | 3D Arcade Action / Delivery Simulation |
| **Platform** | Web (Desktop Browser, Mobile Browser) |
| **Target Engine** | Three.js + Ammo.js |
| **Target Frame Rate** | 60 FPS desktop / 30–60 FPS mobile (adaptive) |

---

## Table of Contents

1. [Game Overview](#1-game-overview)
2. [Architecture & Tech Stack](#2-architecture--tech-stack)
3. [Physics & Handling Specifications](#3-physics--handling-specifications)
4. [Obstacle & Hazard Catalog](#4-obstacle--hazard-catalog)
5. [Mission Types & Progression Framework](#5-mission-types--progression-framework)
6. [Visual & Audio Direction](#6-visual--audio-direction)
7. [Cartoony UI/UX Wireframe Guidelines](#7-cartoony-uiux-wireframe-guidelines)
8. [Appendix: Data Schemas](#8-appendix-data-schemas)

---

## 1. Game Overview

### 1.1 Premise
You are a courier for **Slice Squad Pizza**, the fastest (and most chaotic) delivery service in town. Armed with a beat-up but nimble moped, you weave through a low-poly city full of hazards, rival couriers, and physics-driven mayhem to deliver hot pizzas before the clock — and the box's heat meter — run out.

### 1.2 Core Pillars

| Pillar | Description |
|---|---|
| **Readable Chaos** | Every hazard and collision must be instantly understandable through color, silhouette, and audio cues — even at speed. |
| **Physical Comedy** | Crashes, tip-overs, and near-misses should feel funny and satisfying, not punishing. Failure states are slapstick, not grim. |
| **Momentum Mastery** | Skilled play is about maintaining speed and flow through traffic, not stopping and starting. Risk/reward favors aggressive, confident riding. |
| **Bite-Sized Runs** | Missions run 60–180 seconds. Fast to fail, fast to retry, fast to improve. |

### 1.3 Core Gameplay Loop

```
[Mission Select] → [Pickup Pizza] → [Navigate City / Dodge Hazards / Handle Rivals]
        ↑                                             │
        │                                             ▼
[Upgrade / Cosmetic Shop] ← [Tip & Score Payout] ← [Delivery / Mission Resolution]
```

1. Player selects a mission from the district map.
2. Player rides to the restaurant/pickup marker; pizza is strapped to the moped's delivery box.
3. Player races to the delivery marker within a time limit while the **Pizza Heat Meter** decays and the **Damage Meter** accumulates from collisions.
4. Mission resolves as **Delivered (Perfect / Good / Cold)**, **Failed (Time Out)**, or **Failed (Pizza Destroyed)**.
5. Player earns Coins + Reputation Stars, spendable on moped upgrades and cosmetics.

### 1.4 Target Audience
Casual and arcade racing fans (comparable tonal reference points: skateboarding/delivery arcade games, low-poly party games). Sessions designed for 5–15 minute play windows on both desktop and mobile browsers.

### 1.5 Win / Loss Conditions Summary

| Outcome | Trigger |
|---|---|
| **Perfect Delivery** | Arrive with >90% pizza quality and >50% time remaining |
| **Good Delivery** | Arrive with pizza quality above minimum threshold before timer expires |
| **Cold Delivery** | Arrive after Heat Meter has fully decayed (reduced payout) |
| **Failed — Time Out** | Timer reaches zero before arrival |
| **Failed — Pizza Destroyed** | Damage Meter fills to 100% (excessive collisions/tip-overs) |
| **Failed — Rival Success** | (Chase/Escape modes only) rival achieves their objective first |

---

## 2. Architecture & Tech Stack

### 2.1 Core Stack

| Layer | Technology | Purpose |
|---|---|---|
| Rendering | **Three.js** (r1xx, WebGL2 renderer) | Scene graph, camera, lighting, materials, post-processing |
| Physics | **Ammo.js** (Bullet port, WASM build) | Rigid bodies, raycast vehicle controller, collision detection/response |
| Audio | **Web Audio API** (via Howler.js wrapper, optional) | Spatial audio, looping engine sounds, SFX pooling |
| Input | Custom Input Manager | Keyboard, touch/virtual joystick, gamepad (stretch) |
| UI | HTML/CSS overlay (DOM) + Canvas HUD elements | Menus, HUD, cartoony animated UI |
| State/Data | Lightweight JS state machine + JSON mission/config files | Game state, mission definitions, save data |
| Build | Vite (or equivalent ES module bundler) | Dev server, bundling, asset hashing |
| Persistence | `localStorage` / `IndexedDB` | Save progress, upgrades, settings |

### 2.2 High-Level System Architecture

```
┌───────────────────────────────────────────────────────────────┐
│                         App Shell (main.js)                     │
│  ┌───────────────┐  ┌───────────────┐  ┌──────────────────┐   │
│  │ Game State FSM │  │ Scene Manager │  │  Asset Loader     │   │
│  │ (Menu/Load/    │  │ (Three.js     │  │  (GLTF/DRACO,     │   │
│  │  Play/Pause/   │  │  scenes per   │  │   textures, audio)│   │
│  │  Results)      │  │  district)    │  │                    │   │
│  └───────┬───────┘  └───────┬───────┘  └─────────┬──────────┘   │
│          │                  │                     │              │
│  ┌───────▼──────────────────▼─────────────────────▼──────────┐  │
│  │                     Core Game Loop (rAF)                    │  │
│  │  Input → Physics Step (Ammo) → Sync Transforms (Three) →     │  │
│  │  Gameplay Systems (Missions/AI/Hazards) → Render → HUD       │  │
│  └───────────────────────────────────────────────────────────┘  │
│                                                                   │
│  ┌───────────────┐ ┌──────────────┐ ┌───────────────────────┐   │
│  │ Vehicle Ctrl   │ │ AI/Nav System│ │ Mission/Objective Mgr │   │
│  │ (Moped physics)│ │ (Rivals/Peds)│ │ (Timers, triggers)    │   │
│  └───────────────┘ └──────────────┘ └───────────────────────┘   │
│  ┌───────────────┐ ┌──────────────┐ ┌───────────────────────┐   │
│  │ Hazard System  │ │ Audio Mgr    │ │ UI/HUD Manager (DOM)  │   │
│  │ (spawn/react)  │ │ (loops/SFX)  │ │                       │   │
│  └───────────────┘ └──────────────┘ └───────────────────────┘   │
└───────────────────────────────────────────────────────────────┘
```

### 2.3 Module Breakdown

| Module | Responsibility |
|---|---|
| `PhysicsWorld` | Wraps Ammo.js world init, gravity, broadphase, solver config, fixed-timestep stepping |
| `VehicleController` | Raycast vehicle setup, wheel/suspension tuning, input → force mapping, lean/tip logic |
| `EntityFactory` | Spawns/pools physics-backed entities (obstacles, pickups, NPCs) from JSON definitions |
| `AISystem` | Rival moped/thief AI (steering behaviors, pathfinding via navmesh), pedestrian evasion AI |
| `MissionManager` | Loads mission JSON, tracks objectives/timers/state transitions, mission-type strategy pattern |
| `HazardSystem` | Per-frame hazard collision checks, applies physics/gameplay effects, triggers VFX/SFX |
| `DamageAndHeatSystem` | Tracks Damage Meter and Pizza Heat Meter, computes delivery quality score |
| `CameraRig` | Chase camera with spring-arm follow, collision avoidance, speed-based FOV kick |
| `AudioManager` | Categorized channels (engine, sfx, ambient, ui), spatial audio via `AudioListener` |
| `InputManager` | Unified abstraction over keyboard/touch/gamepad → normalized `{throttle, steer, brake}` |
| `UIManager` | DOM-based screen stack (Menu/HUD/Pause/Results), event-driven updates from game state |
| `SaveManager` | Reads/writes progress, currency, unlocks to `localStorage`/`IndexedDB` |

### 2.4 Controls Specification

| Action | Desktop | Mobile |
|---|---|---|
| Throttle | `W` / `↑` | Right-side virtual pedal button (hold) |
| Brake / Reverse | `S` / `↓` | Left-side virtual pedal button (hold) |
| Steer Left/Right | `A`/`D` or `←`/`→` | Virtual joystick (left thumb zone) horizontal axis |
| Lean/Drift Assist | `Shift` (hold) | Second joystick tilt threshold or dedicated "Drift" button |
| Horn (crowd-clearing) | `Space` | On-screen Horn button |
| Pause | `Esc` | Pause icon (top corner, always visible) |
| Camera Look-Back | `C` (hold) | Swipe-down gesture on HUD |

**Input Design Notes:**
- Mobile joystick uses a dead-zone of 12% radius and analog steering (not binary), matching desktop analog gamepad feel.
- Touch controls auto-detect screen size/orientation; recommend forced landscape lock on mobile.
- All inputs pass through `InputManager.getNormalizedInput()` returning `{throttle: -1..1, steer: -1..1, drift: bool, horn: bool}` so `VehicleController` is input-source-agnostic.

### 2.5 Performance & LOD Strategy

| Concern | Mitigation |
|---|---|
| Draw calls | Instanced meshes for repeated props (traffic cones, trees, mailboxes) via `THREE.InstancedMesh` |
| Physics cost | Simplified collision proxies (boxes/cylinders/compound shapes) never using visual mesh geometry directly |
| City streaming | District-based chunk loading/unloading around player position (radius-based activation) |
| Mobile scaling | Dynamic resolution scaling + shadow map quality tiers + capped particle counts |
| Ammo.js overhead | Fixed 60Hz physics timestep decoupled from render rate; sleep inactive rigid bodies |

---

## 3. Physics & Handling Specifications

### 3.1 Moped Physics Model

The moped uses **Ammo.js `btRaycastVehicle`** as the base, extended with custom logic for two-wheeled balance (since `btRaycastVehicle` is natively tuned for 4-wheel vehicles). A hybrid approach:

- **Longitudinal/Suspension/Steering**: handled by `btRaycastVehicle` with 2 active wheel rays (front/rear) plus 2 invisible "training" stabilizer rays for lateral balance assist at low speed.
- **Lean & Tip-Over**: handled by a custom torque-based lean controller layered on top, applying counter-torque around the vehicle's forward axis based on steering input, speed, and lateral G-force.

### 3.2 Moped Rigid Body Parameters (Baseline Tier)

| Parameter | Value | Notes |
|---|---|---|
| Chassis Mass | 180 kg | Rider + moped combined |
| Chassis Collision Shape | Compound (box body + cylinder engine block) | Lightweight for fast raycasts |
| Center of Mass Offset | -0.15m below visual center | Lowers CoM for stability, raised for "unstable" upgrade tiers |
| Wheelbase | 1.3 m | Front-to-rear axle distance |
| Max Engine Force | 3200 N (base tier) | Scales with engine upgrades |
| Max Brake Force | 4500 N | |
| Max Steering Angle | 32° | Reduced dynamically at high speed (speed-sensitive steering) |
| Suspension Rest Length | 0.28 m | |
| Suspension Stiffness | 22 | Tuned bouncy but not floaty |
| Suspension Damping (Compression) | 3.4 | |
| Suspension Damping (Relaxation) | 4.2 | |
| Max Suspension Travel | 0.18 m | |
| Wheel Friction (`frictionSlip`) | 1.8 (dry), 0.4 (oil), 1.1 (dirt) | Modified per surface type at runtime |
| Roll Influence | 0.12 | Kept low to reduce unwanted body roll artifacts from raycast vehicle |

### 3.3 Lean & Balance System (Custom Layer)

**Lean Angle Model:**
```
targetLean = clamp(steerInput * leanSensitivity * (speed / maxSpeed), -maxLeanAngle, maxLeanAngle)
currentLean = lerp(currentLean, targetLean, leanInterpSpeed * deltaTime)
appliedTorque = (targetLean - currentLean) * leanTorqueGain
```

| Parameter | Value |
|---|---|
| `maxLeanAngle` | 35° |
| `leanSensitivity` | 0.8 |
| `leanInterpSpeed` | 6.0 |
| `leanTorqueGain` | 900 |
| **Tip-Over Threshold** | Lean angle exceeds `maxLeanAngle` for >0.4s **or** an external impulse rotates chassis roll past 55° |
| **Tip-Over Recovery** | Auto-respawn upright after 1.8s "wipeout" animation state; brief invulnerability (0.5s) on recovery |

**Balance Assist (Low Speed):** Below 3 m/s, an artificial upward stabilizing torque is blended in (weighted 100%→0% between 0–3 m/s) to prevent unfair tip-overs while stationary/starting — arcade-friendly, not simulation-accurate.

### 3.4 Collision Response Matrix

| Collision Type | Physics Response | Gameplay Effect |
|---|---|---|
| **Minor scrape** (cone, mailbox, small prop) | Small impulse deflection, no tip risk | −2% Damage Meter, minor speed loss (~10%) |
| **Vehicle-to-vehicle (traffic car)** | Full rigid body impulse response, chassis rotation impulse applied | −20% Damage Meter, forced deceleration, possible knockdown if impact angle >45° or speed >8 m/s |
| **Vehicle-to-boulder (static)** | Hard stop / bounce-back impulse, high restitution on boulder collider | −30% Damage Meter, near-total speed loss, high tip-over chance |
| **Vehicle-to-boulder (falling)** | Direct downward impulse applied at contact point + torque | Instant knockdown, −35% Damage Meter |
| **Pedestrian collision** | Ragdoll-style pedestrian knockback (soft body proxy or scripted stumble animation), moped decelerates | −15% Damage Meter, reputation penalty (mission-dependent), comedic yelp SFX |
| **Curb / pothole edge** | Vertical impulse spike from suspension compression | Brief airtime, −5% Damage Meter if landing angle >20° from level |
| **Ramp** | Standard suspension launch (no special-cased impulse — physics-driven) | Airtime bonus scoring, no damage on clean landing |

### 3.5 Surface & Drag Modifiers

| Surface | Friction Multiplier | Steering Response | Notes |
|---|---|---|---|
| Dry Asphalt | 1.0x (baseline) | Normal | Default road surface |
| Oil Slick | 0.22x | Reduced 60%, delayed lean response | Triggers forced drift arc; duration-based (0.6–1.2s depending on entry speed) |
| Bumpy/Broken Road | 0.85x + vertical noise impulse | Slight jitter | Procedural suspension noise applied via Perlin-noise-driven micro-impulses |
| Wet Puddle (optional biome hazard) | 0.6x | Reduced 25% | Splash VFX + brief screen droplet overlay |
| Dirt Shoulder / Grass | 0.7x | Reduced 15%, higher rolling resistance | Slows top speed by ~20% |
| Sidewalk Ramp Curb | 1.0x | Normal | Geometry-only hazard, no friction change |

### 3.6 Tire Deflation (Nail Hazard) Sub-System

On nail contact: 
1. Flag afflicted wheel(s) as `deflated = true`.
2. Apply a friction penalty (`frictionSlip *= 0.5`) and a steering-input null-zone increase (dead zone widened to simulate wobble) for that wheel only.
3. Max speed cap reduced to 60% for the duration.
4. Effect lasts until mission end or player rides over a **Repair Pit-Stop** trigger (found on some routes), whichever comes first.
5. Visual: wheel mesh swapped to flattened variant; sparking/wobble VFX loop while active.

---

## 4. Obstacle & Hazard Catalog

All hazards are defined as data-driven entries (see [Appendix 8.1](#81-hazard-json-schema)) so designers can place/tune them per-mission without code changes.

| Hazard | Trigger Type | Physics Impact | Gameplay/Damage Effect | VFX | SFX |
|---|---|---|---|---|---|
| **Oil Slick** | Trigger volume (flat decal) | `frictionSlip` reduced to 0.22x for duration on slick; involuntary drift torque applied | No direct damage; risk of chain collision from loss of control | Dark rainbow-sheen decal, tire smear trail, spray particles | Tire squeal (pitch-shifted low) |
| **Pothole** | Trigger volume + geometry dip | Vertical suspension compression spike; brief downward impulse | −5% Damage if hit >6 m/s; minor speed loss | Dust puff, small debris kickup | Dull "thunk" + suspension creak |
| **Raccoon / Animal** | Dynamic NPC (simple flee AI) | Small rigid body; on contact applies minor deflect impulse to moped, animal scurries away (no ragdoll) | −3% Damage, brief screen shake | Fur puff particle, startled hop animation | Comedic squeak/chitter |
| **Nail Strip / Loose Nails** | Trigger volume | Triggers Tire Deflation Sub-System (3.6) | Reduced max speed + steering wobble until repaired | Sparse glint sprite on road, spark VFX on contact | Sharp "pop" + hiss (deflating tire loop) |
| **Ramp** | Static mesh + collider (angled) | Standard raycast vehicle suspension launch; no scripted impulse | Airtime scoring bonus; risk of rough landing damage if landing angle >20° | Motion trail during air, dust burst on landing | Engine rev pitch-up during air, landing thud |
| **Boulder (Static)** | Static rigid body, high mass | Hard collision stop; high restitution bounce-back | −30% Damage, near-total speed loss, high tip-over probability | Rock chip particles, dust cloud | Heavy crunch impact |
| **Boulder (Falling)** | Scripted/triggered dynamic rigid body dropped from height (rockslide zones) | Downward impulse + torque on contact; telegraphed by shadow decal + rumble warning 1s prior | −35% Damage, instant knockdown | Warning shadow, dust plume on landing, screen shake | Rumble build-up, crash impact, shatter debris |
| **Stray Tire** | Dynamic rigid body (rolling, low mass) | Light deflect impulse; tire itself can be knocked into rival AI (environmental weapon potential) | −5% Damage | Rolling motion blur, bounce dust | Rubber bounce/thud |
| **Bumpy Terrain (Zone)** | Trigger volume applying continuous surface modifier | `frictionSlip *= 0.85` + procedural vertical micro-impulses (Perlin noise driven) | No direct damage; increases fumble/tip-over risk if combined with turns | Screen shake (subtle), dust trail | Rattling suspension loop |
| **Pedestrian** | Dynamic NPC with navmesh pathing + evasion AI | On near-approach, pedestrian sidesteps (evasion cone check); on direct contact, scripted stumble + soft knockback impulse | −15% Damage, reputation penalty in Reputation-sensitive missions | Surprise icon (cartoon "!" bubble), stumble animation | Yelp, dropped grocery bag sound (comedic) |
| **Fallen Tree** | Static rigid body, large collision box, blocks lane | Hard stop collision similar to boulder but lower mass (partial push possible at high speed with upgrade) | −25% Damage; full lane blockage forces reroute | Leaf particle burst, splinter chips | Wood crunch/crack |
| **Runaway Shopping Cart** | Dynamic rigid body, scripted rolling path (from a side alley) | Light-medium impulse on contact; cart itself can be launched/knocked aside | −8% Damage | Sparks if metal-on-metal grind, spinning wheel VFX | Rattling cart, metallic clang |
| **Traffic Cone** | Dynamic light rigid body (easily displaced) | Minimal impulse; cone flies/tumbles on contact | −2% Damage (near-negligible) | Cone tumble/bounce, small dust | Light plastic "bonk" |

### 4.1 Hazard Density & Placement Rules

- Hazards are placed via **spline-based route markers** with a minimum spacing rule (no two "hard" hazards — boulder, fallen tree, falling boulder — within 15m of each other) to preserve fairness.
- **Telegraphing requirement:** any hazard capable of >20% Damage Meter loss must have a visual/audio warning cue at least 0.75s before the reactive window (e.g., falling boulder shadow, pedestrian "about to cross" animation beat).
- Hazard spawn tables scale by district difficulty tier (see Section 5.4).

---

## 5. Mission Types & Progression Framework

### 5.1 Mission Type Definitions

#### A. Basic Delivery
- **Objective:** Navigate from pickup to drop-off within time limit `T`.
- **Fail conditions:** Timer expiry, Pizza Destroyed.
- **Scoring:** Time remaining + Pizza Quality (Heat Meter) + style bonus (near-misses, ramp airtime, drift chains).
- **AI Present:** Ambient traffic and pedestrians only (no rival driver).

#### B. Escape Delivery
- **Objective:** Reach drop-off while being actively pursued by an **aggressive Rival Moped AI** that attempts to ram/sideswipe the player to spill/destroy the pizza.
- **Rival Behavior:** Pursuit steering behavior with predictive intercept targeting; periodically executes "ram attack" maneuvers when within striking distance and angle.
- **Fail conditions:** Timer expiry, Pizza Destroyed, **or** Damage Meter forced to 100% by rival ram (rival contact deals bonus Damage multiplier ×1.5 vs. environmental hazards).
- **Unique HUD element:** Rival proximity indicator (radar blip + audio cue "engine gaining" sting).

#### C. Chase Delivery
- **Objective:** A thief NPC moped has stolen the order; player must catch and "bump" the thief (soft ram, 3 hits required, tracked via Thief Health bar) to recover the pizza box, then deliver it to the original drop-off within the remaining time.
- **Thief AI Behavior:** Evasive steering (flees, uses hazards defensively, cuts through alley shortcuts), speed slightly below player's max to keep chases winnable but tense.
- **Two-Phase Timer:** Phase 1 (Recovery) timer separate from/rolls into Phase 2 (Delivery) timer — recovering quickly banks bonus delivery time.
- **Fail conditions:** Phase 1 timer expiry (thief escapes), Phase 2 timer expiry, Pizza Destroyed post-recovery.

#### D. Race Delivery
- **Objective:** Beat a **Competing Delivery Driver AI** (rival company mascot, e.g., "Bolt Burger Co.") to the same destination — first to arrive wins the mission; both racers navigate the same hazard field.
- **Rival Behavior:** Racing-line pathfinding AI with rubber-banding (mild catch-up assist if player pulls far ahead, to preserve tension) tuned to a target win-rate.
- **Fail conditions:** Rival arrives first, Timer expiry (hard cap, independent of rival), Pizza Destroyed.
- **Unique HUD element:** Position indicator ("1st"/"2nd") + gap-time delta readout.

### 5.2 Mission Data Flow

```
MissionManager.loadMission(missionID)
   → parses JSON: {type, route, timeLimit, hazardSet, aiConfig, rewardTable}
   → instantiates strategy object: BasicDeliveryStrategy | EscapeStrategy | ChaseStrategy | RaceStrategy
   → strategy.onStart() → strategy.onTick(dt) → strategy.onEnd(result)
   → MissionManager emits result to UIManager + SaveManager
```

Each mission type is implemented as an interchangeable **strategy object** conforming to a shared interface (`onStart`, `onTick`, `onHazardEvent`, `onEnd`), allowing designers to compose hybrid mission types later (e.g., "Escape + Race") without refactoring core systems.

### 5.3 Scoring & Reward Formula

```
BaseReward = MissionPayout (fixed per mission difficulty tier)
QualityMultiplier = (PizzaHeatRemaining% * 0.6) + (DamageMeterInverse% * 0.4)
StyleBonus = (NearMissCount * 5) + (AirtimeSeconds * 10) + (DriftChainBonus)
FinalPayout = round(BaseReward * QualityMultiplier + StyleBonus)
ReputationStars = 1–3, thresholded on FinalPayout% of max possible
```

### 5.4 Progression & Difficulty Scaling

| Progression Axis | Early Game (Districts 1–2) | Mid Game (Districts 3–4) | Late Game (Districts 5+) |
|---|---|---|---|
| Traffic Density | Low (sparse cars, few peds) | Medium | High, includes double-parked cars narrowing lanes |
| Hazard Frequency | 1 hazard per ~40m route | 1 per ~25m | 1 per ~15m, hazards begin combining (e.g., oil slick on a ramp approach) |
| Time Limits | Generous (~130% of ideal route time) | Standard (~115%) | Tight (~100–105%) |
| Rival AI Aggression (Escape/Race) | Passive, low ram frequency | Moderate, timed ram windows | High, uses hazards tactically against player |
| Mission Type Mix | Basic Delivery only | Basic + Escape + Race introduced | All types + **hybrid missions** (e.g., Race with Escape-tier rival aggression) |
| Weather/Environmental Variants | None | Wet roads (rain) introduced | Night missions (reduced visibility, headlight cone mechanic) |
| Moped Tier Requirement | Starter Moped sufficient | Mid-tier engine/suspension upgrade recommended | Top-tier build recommended for time budgets |

### 5.5 District/Meta Progression Structure

- City is divided into **5–7 unlockable Districts**, each a self-contained low-poly zone with its own visual theme (Downtown, Suburbs, Industrial, Waterfront, Old Town, etc.).
- Districts unlock via cumulative **Reputation Stars** earned from completed missions (not raw currency), encouraging quality-of-delivery play over grinding.
- Each district contains a mix of mission types plus one **District Boss Delivery** — a high-difficulty hybrid mission (e.g., Chase + tight timer) that awards a unique cosmetic moped skin.

---

## 6. Visual & Audio Direction

### 6.1 Visual Art Direction

| Element | Direction |
|---|---|
| **Overall Style** | Low-poly, flat-shaded or lightly gradient-toned surfaces; chunky, rounded geometry (no sharp realism) |
| **Color Palette** | Saturated, high-contrast primary/secondary palette — think candy-bright reds/yellows for the pizza brand, cool blues/teals for city structures, to keep player readability against hazard colors |
| **Hazard Color Coding** | Hazards use a consistent **warning-orange/yellow** accenting (oil slick sheen, nail glints, cone bodies, warning shadows) so players learn to visually parse "danger" at a glance regardless of hazard type |
| **Lighting** | Baked/stylized lighting with soft ambient occlusion; single dominant sun-angle per district for consistent shadow-based depth cues (shadows double as gameplay tell for falling hazards) |
| **City Layout** | Modular block-based low-poly kit (roads, sidewalks, building shells) enabling procedural or hand-placed route composition; clear sight-lines down delivery routes (avoid blind corners near hard hazards) |
| **Moped & Character Design** | Chunky, toy-like proportions (oversized helmet, small frame) for charm and easy at-a-distance readability |
| **Particle Effects** | Crash: chunky low-poly debris burst + star/spark cartoon icons; Skid: soft smoke trail with color tint matching surface (black=asphalt, brown=dirt); Speed: motion streak lines at high velocity |

### 6.2 Particle Effect Catalog

| Event | Particle System | Duration |
|---|---|---|
| Tire skid (drift/oil) | Ground-hugging smoke ribbon, surface-tinted | Continuous while sliding |
| Crash impact | Radial debris burst + cartoon "impact star" sprite | 0.4s burst |
| Tip-over/wipeout | Dust cloud + spinning "stars/birds" icon above rider | 1.8s (matches wipeout animation) |
| Ramp launch | Speed-line trail + brief motion blur on landing dust | Airtime duration + 0.3s landing |
| Near-miss (style bonus) | Quick white flash outline on the passed hazard + "+5" floating text | 0.5s |
| Pizza box damage tick | Small steam/heat puff diminishing as Heat Meter drops | Continuous, intensity scales with heat |

### 6.3 Audio Direction

| Category | Content | Trigger Logic |
|---|---|---|
| **Engine Loop** | Layered pitch-shifted loop (idle → mid → high RPM samples cross-faded by speed %) | Continuous; blend weight driven by `speed / maxSpeed` each frame |
| **Tire Screech** | Short screech sample, pitch varies with turn sharpness | Fires when `|steerInput| > 0.6 && speed > thresholdSpeed`, debounced to avoid spam |
| **Crash Impact** | Layered thud + debris rattle, intensity-scaled (light/medium/heavy variants) | Fires on collision event from `HazardSystem`/`PhysicsWorld` contact callback, variant selected by impulse magnitude |
| **Ambient City** | Looping traffic hum, distant chatter, birds (per-district variants) | Always-on background bed, ducked slightly during crash SFX |
| **UI SFX** | Button bounce "pop," menu transition "whoosh," success "cha-ching," fail "womp-womp" | Fired directly from `UIManager` on discrete UI events |
| **Rival Proximity Stinger** | Rising tension sting/engine rev | Fires when rival distance crosses proximity thresholds (far→near→critical) in Escape/Race/Chase modes |
| **Voice Barks (light)** | Player courier grunts on impact, rival taunt bark on overtake | Fires on collision/overtake events, cooldown-gated to avoid repetition fatigue |

**Audio Manager Notes:**
- All SFX pooled/pre-loaded to avoid runtime decode hitches.
- Spatial audio (`THREE.PositionalAudio`) used for in-world events (other vehicles, hazards); UI/engine sounds routed through non-positional master bus.
- Master bus structure: `Engine`, `SFX`, `Ambient`, `UI`, `Music` — each independently volume-controlled from Settings menu.

---

## 7. Cartoony UI/UX Wireframe Guidelines

### 7.1 Screen Flow

```
┌────────────┐     ┌────────────────┐     ┌───────────────┐
│ Main Menu   │ ──▶ │ Mission Select  │ ──▶ │  Pre-Mission   │
│ (Play/Shop/ │     │ (District Map)  │     │  Briefing Card │
│  Settings)  │     └────────────────┘     └───────┬───────┘
└─────┬──────┘                                     ▼
      │                                     ┌───────────────┐
      ▼                                     │  Gameplay HUD  │
┌────────────┐                              │  (in-mission)  │
│ Upgrade/    │ ◀── Coins & Stars earned ──  └───────┬───────┘
│ Cosmetic    │                                      │ pause
│ Shop        │                              ┌───────▼───────┐
└────────────┘                              │  Pause Menu    │
                                             │ (Resume/Retry/ │
                                             │  Quit/Settings)│
                                             └───────┬───────┘
                                                      │ mission end
                                             ┌───────▼───────┐
                                             │ Results Screen │
                                             │ (Complete/     │
                                             │  Failed)       │
                                             └───────────────┘
```

### 7.2 Screen-by-Screen Specification

#### Main Menu
- Large animated title logo with subtle "squash & stretch" idle bounce loop.
- Primary buttons: **PLAY**, **SHOP**, **SETTINGS**, stacked vertically, oversized and thumb-friendly for mobile parity.
- Background: looping low-poly city flythrough (non-interactive render, camera on a spline).
- Currency display (Coins, Reputation Stars) pinned top-right at all times post-first-play.

#### Mission Select (District Map)
- Stylized isometric or top-down illustrated map of unlocked districts as a "board game trail" of mission nodes.
- Locked districts shown greyed-out with a padlock icon + star requirement badge.
- Each mission node icon reflects its type (clock icon = Basic, lightning-bolt-behind-moped = Escape, magnifying-glass = Chase, checkered-flag = Race).
- Tapping/clicking a node opens the **Pre-Mission Briefing Card** (modal): mission type, route preview thumbnail, time limit, hazard preview icons, reward range, Start button.

#### HUD (In-Mission)
| Element | Placement | Behavior |
|---|---|---|
| **Mini-map** | Top-left, circular, rotates with player heading | Shows route line, upcoming hazard blips (color-coded by severity), rival/thief position marker when relevant |
| **Pizza Heat Meter** | Top-center, thermometer-style bar with steam icon | Depletes over time; flashes red + steam-to-frost visual swap when critically low |
| **Damage Meter** | Top-center (paired with Heat Meter), cracked-box icon fill | Fills as damage accrues; box art visually cracks/dents in stages (25/50/75/100%) |
| **Timer** | Top-right, large bold countdown digits | Pulses red + audio tick accelerates under 10 seconds remaining |
| **Speedometer** | Bottom-right, circular dial, cartoon needle | Analog needle sweep, bold speed number below |
| **Objective Ticker** | Bottom-center, small text banner | Contextual text updates ("Catch the thief!", "150m to drop-off") |
| **Rival/Thief Indicator** | Attached to mini-map edge (off-screen arrow) | Arrow points toward rival if off-screen, pulses faster as they close distance |
| **Touch Controls (mobile only)** | Bottom-left joystick, bottom-right throttle/brake pedals, horn button center-bottom | Semi-transparent until touched, opacity increases on active input |

#### Pause Menu
- Simple centered modal over blurred/frozen game frame.
- Buttons: **Resume**, **Retry Mission**, **Settings**, **Quit to Menu**.
- Bouncy scale-in entrance animation (~0.2s ease-out-back).

#### Mission Complete Screen
- Celebratory burst animation (confetti/pizza-slice particle shower).
- Star rating reveal (1–3 stars) with staggered pop-in + "ding" SFX per star.
- Breakdown list: Base Payout, Quality Multiplier, Style Bonus, Total Coins — each line animates in sequentially (count-up number tween).
- Buttons: **Next Mission**, **Retry for Better Score**, **Return to Map**.

#### Mission Failed Screen
- Comedic "splat"/wipeout illustration (pizza box flung open, slices scattered) rather than grim failure imagery — keeps tone light.
- Fail reason clearly stated ("Out of Time!", "Pizza Destroyed!", "Rival Won the Race!").
- Buttons: **Retry**, **Return to Map**. Reduced/no payout, small "better luck" consolation coin trickle optional.

### 7.3 Visual Style Guidelines for UI Components

| Component | Guideline |
|---|---|
| **Typography** | Rounded, heavyweight display font for headers/scores (bubble-letter feel); clean rounded-sans for body/instructional text. Maintain strong stroke/outline on HUD text for legibility over busy 3D backgrounds. |
| **Color Palette (UI)** | Primary brand red/tomato + cheese-yellow accent, white/cream card backgrounds, success states in bright green, warnings/danger in warning-orange (matching in-world hazard coding for consistency) |
| **Buttons** | Rounded rectangle or pill-shaped, thick drop-shadow ("juicy" 3D-press style), bouncy scale-up (1.0→1.08) on hover/focus and scale-down (0.95) + squash on press, with a satisfying "pop" SFX |
| **Icons** | Flat, thick-outlined, single-accent-color icon set matching low-poly game aesthetic — avoid photorealistic or thin-line icon styles |
| **Motion/Animation Principles** | Favor squash-and-stretch and overshoot easing (`easeOutBack`/spring physics) for all UI transitions; avoid linear/mechanical tweens to preserve cartoony tone |
| **Feedback States** | Every interactive element needs distinct hover, pressed, and disabled states; disabled state uses desaturated color + reduced opacity, never just a color swap alone (accessibility) |
| **Accessibility** | Minimum touch target 44×44px on mobile; colorblind-safe hazard iconography (shape + color, not color alone); adjustable HUD scale option in Settings |

---

## 8. Appendix: Data Schemas

### 8.1 Hazard JSON Schema (example)
```json
{
  "id": "oil_slick_01",
  "type": "oil_slick",
  "position": [12.4, 0.02, -88.1],
  "rotationY": 0.35,
  "scale": [3.0, 1.0, 5.5],
  "params": {
    "frictionMultiplier": 0.22,
    "forcedDriftTorque": 140,
    "durationOnSurface": "dynamic"
  },
  "telegraph": { "type": "decal_visible", "warningTime": 0 }
}
```

### 8.2 Mission JSON Schema (example)
```json
{
  "missionId": "district2_escape_07",
  "type": "EscapeDelivery",
  "district": "Industrial",
  "timeLimitSeconds": 95,
  "route": { "pickup": "restaurant_04", "dropoff": "customer_12" },
  "hazardSetRef": "district2_medium_hazards",
  "rivalConfig": {
    "aiProfile": "aggressive_rammer",
    "maxSpeedMultiplier": 1.05,
    "ramCooldownSeconds": 4.5
  },
  "rewardTable": { "basePayout": 220, "maxStyleBonus": 80 }
}
```

### 8.3 Moped Upgrade Tier Schema (example)
```json
{
  "mopedId": "starter_scooter",
  "tier": 1,
  "stats": {
    "maxEngineForce": 3200,
    "maxSpeed": 18.5,
    "suspensionStiffness": 22,
    "damageResistance": 1.0,
    "leanStability": 1.0
  },
  "unlockCost": { "coins": 0, "reputationStars": 0 }
}
```

---

*End of SPEC.md — Ready for Pre-Production Review*
