# Knockback 1944 — Game Design Document

**Working title:** Knockback 1944
**Status:** Draft v0.2 — mechanics & interactions; all §13 design questions resolved (2026-07-16)
**Engine:** Recoil (Spring RTS fork)
**Assets:** Spring: 1944 (WWII infantry, armour, weapons, terrain)
**Mode:** Single-player (v1); symmetric AI opponent

---

## 1. Vision

A WWII operational-command game in which **every soldier is individually simulated and rendered**, but the player never plays a god. The player occupies a *command node* somewhere in a divisional hierarchy and sees only what that node actually knows — a picture assembled, with delay and error, from the reports of subordinates over radio and runner.

It takes the AI ideas that make *Command Ops 2* deep — hierarchical command, order delay, per-echelon world-models, suppression, cohesion, autonomous subordinate AI with local belief — and renders them **concretely** on the Recoil engine instead of as abstract blobs on a 100 m grid.

The fantasy: *command is the fog.* You lose battles not only because the enemy is strong, but because your own organization is slow, partially blind, and imperfectly obedient.

### Design pillars

1. **You have a chair, not a camera.** You occupy a command node; the world you see is that node's belief, not ground truth.
2. **The fog is organizational, not just spatial.** What you know depends on who reported what, how long ago, and whether the message got through.
3. **Every soldier is real.** Units are individuals with position, suppression, morale, ammo — not strength points on a grid.
4. **Subordinates are autonomous.** Below your chair, the AI fights on your intent and its own local picture — including when it's cut off from you.
5. **Scale is honest.** Divisional scale is achieved by simulating concretely where it matters and abstractly where it doesn't — never by lying about ground truth.

---

## 2. The Chair Principle (core model)

The belief model is not a subsystem behind the UI. It **is** the UI.

- The player selects a **command node** (from squad up to division). That node's **belief store** drives *both* the minimap and the 3D world. Enemy units the node hasn't been told about are not drawn. Friendly subordinates appear at their *last reported* position/state, not their true one.
- **Fidelity scales inversely with echelon.** A division CO sees a dozen coarse, uncertain markers over a wide area. A squad leader sees nine soldiers and whatever is in their literal line of sight. What's on screen at any chair is therefore small and bounded.
- **Knowledge does not travel with the player (Pure model).** Hopping to a different chair shows *that* node's picture only. If you personally spot something while commanding a recon squad, division does **not** learn it by your hopping to HQ — it must be *reported up* through comms, with latency. You are not a person with memory; you are "whoever I am currently commanding."
  - Softening valve: while occupying a node, the player may **choose to originate a report**, which then propagates realistically (delay, possible loss) rather than instantly.

**Resolved (2a):** Hopping between chairs is **free and instant, no cost.** It's the player's choice how far up or down to micro, and self-imposed. Abuse is already contained: hopping only reveals what your *own* units already know (never enemy chairs, never un-observed ground), and **orders are node-local** — you can only issue orders from the occupied chair on that chair's knowledge, so out-of-game memory can't be acted on except via the realistic "originate a report" valve. Occupying a node means *being* that commander with their live local knowledge; comms latency gates what flows *between* nodes, not your ability to sit in a chair. (Consequence: a cut-off unit viewed from above reads as a stale, drifting ghost; hop down into it and you see its live picture — same unit, two truths.)

---

## 3. Force Structure & Scale

Target: a **reinforced infantry division per side** (~12,000–15,000 soldiers), full echelon depth.

```
Division (~15,000)
└─ Regiment / Brigade  ×3        (~3,000)
   └─ Battalion        ×3        (~800)
      └─ Company       ×3–4      (~150)
         └─ Platoon    ×3        (~40)
            └─ Squad    ×3–4     (~10)
               └─ Fireteam ×2    (~4)      [leaf grouping]
                  └─ Soldier                (individually simulated)
```

- **Command nodes** (the belief-holders): roughly ~1,500 per division. Lightweight data objects, not rendered.
- **Soldiers** (sensors/effectors): ~15,000 per division. Physical entities; see §8 for how they're simulated at scale.
- Non-infantry (armour, guns, vehicles) attach into the hierarchy as their own sub-nodes (a tank platoon is a node like an infantry platoon).

**Resolved (3a):** **Full operational canvas.** The distinction "full division vs. sector" is a false binary: *division-ness* lives in the cheap command/belief layer (runs at full scale always), while *concrete-ness* is bounded by sim-LOD (§8) to the fraction actually in contact — which is what a real division is anyway. The whole division is always on-map as ground truth; most of it is abstract until it nears contact (no "off-map reserves" — reserves are really out there, moving abstractly, promoting when committed).

- **Map cap: 20 km.** Operational canvas sized for a real division sector up to ~20 km frontage (Recoil/Spring practical map ceiling). Top echelons get real geographic room; recon and marches cost real time; the CO's fog is earned by distance.
- **Dependency:** a **map-tech spike** must confirm a ~20 km map with sim-LOD-bounded concrete load runs acceptably before full canvas is banked. Does not block the vertical slice (§12), which uses a small canvas regardless.

---

## 4. The Belief Model

Every command node maintains a **belief store**: its private world-model across **space and time**.

### 4.1 Contacts

A contact is a belief about an entity (usually enemy, also friendly subordinates):

| Field | Meaning |
|---|---|
| `entity_ref` | What this is believed to be (or `unknown`) |
| `position_est` | Estimated location (point + uncertainty radius) |
| `strength_est` | Estimated size/composition |
| `posture_est` | Moving / dug-in / firing / withdrawing |
| `last_observed` | Timestamp of the freshest observation feeding this belief |
| `confidence` | Decays over time; see below |
| `source` | Which subordinate/observation chain produced it |

### 4.2 Decay across time

A contact that isn't refreshed loses confidence and **spreads spatially**:

- `confidence` decays on a curve from `last_observed`.
- `position_est` uncertainty **grows** at the contact's assumed movement speed — a 10-minute-old infantry contact becomes a probability cloud roughly (10 min × infantry speed) in radius. This is what makes ghost markers drift and bloom on the map.
- Below a confidence floor, the contact fades to a "stale" marker, then drops.

### 4.3 Aggregation up the hierarchy

- A squad reports raw contacts. Its platoon **fuses** child squads' contacts (dedupe, reconcile conflicts) into a platoon picture. Company fuses platoons, and so on.
- Fusion is **lossy and lagged**: each level adds latency and abstraction, so the division's picture is coarser and older than any front-line squad's. This divergence is a feature, and it's visible when you hop chairs.

**Resolved (4a):** **Single-track, precision-weighted Bayesian fusion.** Each contact is a *track* carrying distributions (position = mean + uncertainty ellipse; strength/posture = estimate + confidence), not point values.

- **Associate, then fuse.** A new report is gated against existing tracks (distance + type + timing). Match → **blend** it in, weighted by the report's *precision* (recency **and** source reliability both feed precision). No match → new track. Nothing is overwritten; a fleeting glimpse only nudges, a close recon report pulls hard. This subsumes both recent-wins and confidence-wins.
- **Contradiction** ("area clear") *lowers* the confidence of tracks in that area rather than deleting them.
- **Decay and observation are one knob:** time inflates a track's uncertainty ellipse, observation shrinks it (see §4.2). Contacts "breathe."
- **Multiple hypotheses: architected-for, not built in v1.** Keep the association layer modular so ambiguous cases could later hold a bounded hypothesis set; full MHT across ~1,500 nodes is deferred.
- **Association errors are designed friction,** not bugs — wrongly merging/splitting units mirrors real command error, correctable by recon.

---

## 5. Information & Comms

The pipeline that fills belief stores:

```
Soldier LOS  →  Observation  →  Report (up)   →  Fusion at each echelon
Order (down) →  Transmission  →  Comprehension →  Execution
```

### 5.1 Sensing

- Soldiers generate observations from **line of sight** (Recoil's LOS, extended per-soldier). Spring's native fog is per-*team*; **per-node** knowledge is a custom layer derived from *which of a node's subordinates currently observe what*.

### 5.2 Reporting (bottom-up) and Orders (top-down)

Two channels, each a first-class, attackable thing:

- **Radio** — fast, but range-limited, bandwidth-limited, jam-able, and interceptable. Not every node has a set; loss of the radioman/vehicle severs it.
- **Runner** — a physical entity that must move through terrain to deliver a message. Slow; can be killed, delayed, or lost en route.

Every hop up or down the chain adds **latency** (compose + transmit + comprehend). This is the concrete mechanism behind "order delay."

### 5.3 Comms failure & isolation

When a node loses its link to higher command, it does **not** freeze — it falls back to standing orders + ROE + local belief (see §6.4). Restoring comms triggers a burst of catch-up reporting.

**Resolved (5a): Deferred — post-v1 roadmap item.** Radio direction-finding / SIGINT (an emission event per transmission → a coarse, symmetric DF sensor → a fuzzy "probably-an-HQ" contact in the belief model, §4) makes strong thematic sense: it's what gives runners and radio discipline a real reason to exist, since without it radio is nearly strictly better. But it isn't the core loop and the emission-tracking/DF sensor could get computationally expensive at divisional scale, so it's held as a **roadmap feature**, not core.

- When built, keep DF **coarse and laggy** (bearing-error location, identity inferred from traffic volume) — an invitation to recon/artillery, not a precise instant locator.
- Until then, runners are justified by range limits and jamming alone (§5.2).
- Deeper *traffic-analysis* (inferring boundaries/pending ops from transmission patterns) is a further, later extension.
- **v1 note:** radio being near-strictly-better without DF is an accepted temporary imbalance; revisit once DF lands.

---

## 6. Command & Orders

### 6.1 Intent, not micro (at high chairs)

At high echelons the player issues **intent** (objectives, axes, phase lines, timings, ROE), not unit-by-unit commands. Intent cascades down; each level translates it into orders for its children, **adding delay and its own interpretation** at every step.

### 6.2 Order delay model

Time-to-effect for an order = Σ over each echelon it passes through of `(compose + transmit + comprehend + react)`, modified by the receiving unit's cohesion and comms state. A division-level order to a specific squad is therefore *slow*; a squad leader reacting to what's in front of them is *fast*.

### 6.3 Forward planning

Orders can be **conditional and scheduled**: trigger on time ("H-hour + 20"), on event ("once Phase Line Blue is reached"), or on belief ("if enemy armour is contacted on the left"). This lets a commander pre-load a plan and let it unfold under fog — and watch it survive contact, or not.

### 6.4 Autonomy & ROE

Every node runs autonomously *within* its orders and **rules of engagement** (e.g. hold fire / defend / aggressive; hold ground / withdraw if pressed). The payoff case: a platoon that loses comms with company keeps fighting on its last orders and local picture. ROE is how the player tunes how much initiative subordinates take.

### 6.5 Micro at any chair

The player may drop to *any* node and drive it directly — including a single squad in 3D. Doing so does **not** bypass the fog (you still only know what that node knows) nor retroactively speed up orders that already arrived late. You are simply sitting in that commander's chair for a while; when you leave, the AI resumes on current orders + ROE.

### 6.6 Task organization (ad-hoc reorganization)

The command hierarchy is editable in play — CO2-style battlegroups/task forces — and because the hierarchy *is* the belief/comms graph, a reorg is just a **graph edit that rides the existing systems**:

- **A reorg is an order.** Issued from a chair, under the standard authority rule: you can only reorganize units beneath your current chair (division re-wires anything; a battalion only reshuffles within itself). It **propagates with comms delay** — nodes that haven't heard yet keep reporting/acting under the old structure (a runner arriving at the old HQ with a report for a reassigned platoon is correct behavior, not a bug). This refines §9's fog principle: **baseline TO&E is globally known; *deviations* propagate as orders with delay.**
- **Attachment friction.** A fresh cross-attachment takes a cohesion/comms-efficiency penalty that decays over hours as it settles in (uses the §7 cohesion track). Organic structure is efficient; task forces are flexible but frictional.
- **Handover packet.** Belief stores don't teleport: the new parent starts nearly blind about the attached unit unless the old parent transmits a **handover briefing** (batched belief transfer — unit status + relevant contacts) over comms, with normal latency/bandwidth cost.
- **Temporary nodes are real nodes.** Forming a task force creates a new command node requiring a **designated leader and actual comms equipment** (typically seeded from an existing HQ). It gets a belief store and is an occupiable chair. Natural constraint: no more task forces than you have HQs/radios to run them.
- **UI:** drag-and-drop on the ORBAT panel composes and issues the reorg order from the current chair.

---

## 7. Combat & Tactical Execution

Mostly Recoil-native physics (ballistics, cover, terrain), plus custom state on top.

### 7.1 Soldier state

Per soldier: position/stance (standing/crouch/prone), health/wounds, ammo, **suppression**, and contribution to squad cohesion.

### 7.2 Suppression

- Incoming fire raises a soldier's suppression; high suppression → goes prone, stops advancing, degraded/no return fire.
- Suppression **aggregates** into squad effectiveness: a squad under heavy fire slows, hugs cover, and stops making progress even without casualties. This is the tactical currency of fire-and-maneuver.

### 7.3 Cohesion & morale

- **Cohesion** is a squad/platoon integrity stat, degraded by casualties, sustained suppression, loss of the leader, and isolation from comms/adjacent units.
- Low cohesion → orders execute sloppily and slowly; past a threshold the unit **breaks** (goes to ground, withdraws, or routs). Recoverable with time, cover, leadership, and reorganization.
- Cohesion also feeds back into §6.2 (a shaky unit is slow to obey).

**Resolved (7a): Three coupled tracks**, deliberately layered onto different entities and timescales — collapsing them into one scalar is a category error (it can't distinguish "pinned but solid" from "unpressed but brittle").

| Track | Lives on | Timescale | Driven by | Recovers via | Effect |
|---|---|---|---|---|---|
| **Suppression** | the soldier (physical) | seconds–minutes | proximity of incoming fire | fire lifting | prone, can't advance, degraded return fire |
| **Cohesion** | the unit (squad/platoon↑) | minutes–hours | casualties, sustained suppression, leader loss, isolation | rest, reorg, leadership | sloppy/slow order execution; past threshold → **break/rout** |
| **Fatigue** | the unit | hours–days | marching, sustained combat, no rest | real rest | slows everything; **lowers the cohesion ceiling & recovery rate** |

- **Coupling is where the depth is:** fatigue caps cohesion ceiling/recovery; suppression+casualties+isolation+leader-loss drain cohesion; cohesion below threshold → **rout state** (recoverable); cohesion & fatigue feed back into order-delay/execution (§6.2) — shaky/tired units obey slowly.
- **Leadership** is a *modifier* on cohesion (presence raises ceiling & recovery; loss is a shock), not its own track. Stop at three — a fourth "will" track is diminishing returns for v1.
- **Cost:** full per-soldier suppression runs only for **concrete** units (§8); **abstract** units carry cohesion/fatigue as aggregate scalars and skip per-soldier suppression. Rich where visible, cheap elsewhere.

---

## 8. Simulation LOD (the load-bearing technical pillar)

Divisional individual simulation is impossible at uniform full fidelity on this engine (§8.3). Resolution: **ground truth always exists, at per-soldier granularity, but at variable fidelity.**

### 8.1 The Continuity Rule (hard design constraint)

> **Every soldier is a persistent entity at all times — identity, position, and state never cease to exist.** LOD may strip *fidelity* (physics, pathfinding, animation, rendering), never *structure*.

Two kinds of LOD; only one is permitted:

- **Aggregation-LOD — forbidden.** Collapsing a platoon into a strength number, then "decompressing" freshly-spawned soldiers on re-entry. Decompression re-rolls positions/composition → zoom out, zoom back in, and the force has silently reshuffled. Immersion-fatal; banned.
- **Detail-LOD — the design.** Abstract mode keeps the *same persistent individuals* and swaps only *how they're simulated*: coarse-tick movement and statistical fire resolution applied **to specific named soldiers** (casualties hit individuals, never counts). Re-entry is continuous *by construction* — same soldiers, same places; the only change while you looked away is the plausible passage of time.

### 8.2 The hydration model

- **Concrete tier** — soldiers near the player's 3D attention are real engine units: Recoil physics, pathfinding, ballistics, rendering. Budgeted to the low thousands (the engine's demonstrated envelope).
- **Abstract tier** — everyone else is a lightweight per-soldier record in the command-sim layer (identity, position, state), ticked coarsely and cheaply. **No engine unit exists for them.**
- **Promotion = hydration:** spawn an engine unit at the record's exact position/state. **Demotion = dehydration:** write engine-unit state back to the record, despawn. Nothing is ever created or destroyed except the engine-side *avatar*.

### 8.3 Engine reality check (verified against Recoil master + BAR sources, Jul 2026)

- **Hard cap:** `MAX_UNITS = 32,000` per game (compile-time, pinned by 16-bit ID space shared with features). Divisional totals fit, barely — but irrelevant, because:
- **Practical ceiling:** ~3,000 units lag-free (BAR's official FAQ figure); ~10,000 in record 40v40 event games, degraded. 15k–30k *active* engine units is 2–5× beyond anything demonstrated.
- **No dormant-unit mechanism.** `UnitHandler` runs update + collision + per-allyteam LOS status for every live unit every frame, no skip flag. Lua can cheaply disable weapons (`SetUnitUseWeapons`), sensors, and blocking — but not movement/update cost. → "30k throttled engine units" is **not viable**; the abstract tier must live outside the engine unit pool: **pure synced-Lua records** (unlimited, cheapest), with engine *features* + `SetFeatureMoveCtrl` (separate 32k pool, engine-side motion) as an optional middle tier if abstract soldiers ever need collision/rendering.
- **Pathfinding dominates sim cost** (multithreaded in Recoil; core synced sim single-threaded at hard-coded 30 Hz) — another reason abstract soldiers must not be pathing engine units.

### 8.4 Promotion triggers

Concrete simulation follows the **player's attention, not the fighting**: at high chairs the player watches belief markers, which render from abstract state; combat *outcomes* everywhere are the abstract resolver's job.

1. **Primary — chair-driven:** at a low chair in 3D, hydrate the viewed force + its sensor/engagement neighborhood; sustain while dwelling.
2. **Free-hop support (§2a):** just-in-time hydration — a hop promotes the target within a frame or two (cheap: records carry exact per-soldier state) — plus predictive pre-warm of the current chair's neighbors (parent / children / adjacent units).
3. **Optional outcome-critical valve:** an unwatched fight flagged high-variance-and-decisive may briefly hydrate, resolve at full fidelity, then dehydrate. Tunable; needed only insofar as the abstract resolver is imperfect.
4. **Regional "heat" = hysteresis only:** keeps just-quieted zones concrete a while longer so units don't flicker between tiers.

All under a **hard concrete budget** (sized to the ~3k envelope) with priority eviction: player attention → pre-warm → outcome-critical, evicting the coldest unwatched forces first.

### 8.5 The calibration risk (prototype first)

The trigger design is the easy 20%. The hard 80%: **the abstract fire/movement resolver must be statistically faithful to concrete Recoil combat**, or the game rots into "babysit every fight in person to get the good result." The abstract resolver is calibrated against batches of concrete engagements run in the engine. Abstract↔concrete outcome consistency, plus clean hydration at the seam, is exactly what the vertical slice's single promotion boundary (§12) must prove before anything else is built at scale.

---

## 9. Rendering & UI

- **View = the current node's belief.** Minimap and 3D both render the belief store. Enemy = contact markers (with uncertainty rings and staleness fade / drift). Friendlies = last-reported positions.
- **Two visual registers:** high chairs feel like a *situation map* (markers, arrows, phase lines over terrain); low chairs feel like a *3D tactical view* (real soldiers, real cover). Zooming down the hierarchy smoothly trades map-abstraction for physical concreteness.
- **Ghost vs. ground truth** is never shown to the player directly — the whole point is you *don't* get ground truth. (A debug/replay "omniscient" mode exists for development and after-action review.)
- **Order-giving** matches the chair: intent tools (objectives, axes, phase lines, ROE, scheduled/conditional triggers) at high chairs; direct movement/fire at low chairs.

**Resolved (9a):** **Structure is known, status is fogged.** The friendly org chart (baseline TO&E) is public knowledge across the division; each node's *current state* (strength, position, cohesion, comms, report age) is shown only as known to the current chair, with staleness. (Carve-out per §6.6: task-org *deviations* from baseline TO&E propagate as orders with delay.)

Five navigation surfaces, ordered by expected in-battle use:

1. **Clickable event log** — incoming reports at the current chair are links; click → hop to the reporting node. In battle, navigation is event-driven.
2. **Spatial** — double-click any subordinate marker in the current view to occupy it. Fog-consistent: the marker is where the *old* chair believed they were; arrival reveals live truth.
3. **Breadcrumb** — `Div ▸ Rgt ▸ Bn ▸ Co ▸ Plt` always on screen; click ancestors to jump up; sibling/child dropdowns per level.
4. **ORBAT panel** — collapsible full tree with fog-limited status columns; doubles as the "state of my organization" dashboard (at high echelons, that *is* the game). Type-ahead search for direct jumps. Drag-and-drop = task-org orders (§6.6).
5. **Bookmarks** — Ctrl+1–0 binds a chair, 1–0 jumps.

---

## 10. The Enemy (single-player)

The opposing division runs **the same** command-and-belief AI, uncontrolled and symmetric: its own division CO forms intent, cascades orders under its own fog and delay, and fights from its own belief stores. No omniscience, no cheating — the AI labors under the same organizational friction the player does. (This also becomes the substrate for future co-op / PvP.)

---

## 11. Technical Architecture

Two layers:

1. **Physical layer — Recoil/Spring.** Units, ballistics, terrain, pathfinding, LOS, rendering. Spring: 1944 assets. Implemented as unit defs + Lua gadgets for suppression/cohesion/stance state machines and formation movement.
2. **Command-sim layer (custom).** The belief graph, contacts + decay, comms channels + latency, order cascade, ROE/autonomy, and simulation-LOD promotion/demotion. Sits *above* the physical sim, reading LOS/contacts from it and writing orders down to it.

Known custom-build items (not native to Spring), roughly in risk order:

- Simulation LOD / interest management (§8) — **highest risk, prototype first**
- Per-node fog & belief stores (Spring fog is per-team) (§4)
- Comms graph with latency, jamming, runners (§5)
- Order cascade + delay + conditional/scheduled orders (§6)
- Suppression + cohesion + rout state machines (§7)
- ORBAT navigator + belief-driven rendering (§9)

**Resolved (11a):** **In-engine synced Lua for v1, behind a message-bus seam; external/native migration only as a profiled fallback.**

- **Why it's viable:** the command layer is **latency-tolerant by design** — order delay and report latency are features, so nothing needs a same-frame answer. Everything staggers/time-slices: belief nodes fuse ~1×/sec (≈100 node-updates/frame across ~3,000 nodes), abstract soldier records tick every ~2 s (≈400 cheap updates/frame across ~25k records), the enemy planner thinks in slow slices. Only the engine-facing layer (hydration, suppression state machines, LOS capture, unit orders) is frame-locked — and it must be Lua anyway, since that's where the engine APIs live.
- **The seam comes free:** the command sim communicates *only* via reports-up / orders-down — an async message bus by construction. That boundary is exactly the interface needed to move heavy modules (fusion, abstract resolver, enemy planner) out-of-process later, if profiling ever demands it. The fiction and the engineering align.
- **Why Lua-first:** S:1944 is a Lua game and every needed engine hook is a Lua API; instant iteration vs. native compile/ABI friction; save/load + replays come free with synced state; single-player avoids the hard determinism fights. The vertical slice (§12) doubles as the Lua performance trial.
- **Discipline:** flat preallocated data structures for record arrays (Lua GC churn is the killer at 25k records); *everything* staggered — no "update all nodes this frame" anywhere.

---

## 12. Vertical Slice (prove the fun cheaply)

Before divisional anything, build the **smallest thing that proves the thesis**: that node-limited belief + order delay + suppression is *fun*, and that simulation-LOD promotion works.

Proposed slice:

- **One reinforced platoon per side** (~40 soldiers), squad→platoon hierarchy only.
- Full **chair principle** (occupy platoon or a squad; view = belief).
- **Pure** knowledge model, radio + runner comms with latency.
- **Suppression + cohesion** on soldiers/squads.
- A **single promotion/demotion boundary** to validate §8 mechanics at toy scale.
- Symmetric AI opponent.

If the slice is fun, scale the *same* systems up the echelon stack toward division. If the "I saw it but HQ doesn't know yet" friction reads as compelling rather than annoying, the core bet is validated.

---

## 13. Consolidated open questions — **all resolved (v0.2, 2026-07-16)**

- ~~**2a** Cost/friction of hopping chairs?~~ → **Resolved:** free, no cost (orders stay node-local).
- ~~**3a** Full division on one huge map, vs. a division's ORBAT over a sector?~~ → **Resolved:** full canvas, 20 km map cap, gated by a map-tech spike.
- ~~**4a** Conflict reconciliation: recent-wins / confidence-wins / multiple-hypotheses?~~ → **Resolved:** single-track precision-weighted Bayesian fusion; MHT deferred.
- ~~**5a** Model radio interception / direction-finding as an enemy contact source?~~ → **Resolved:** deferred to post-v1 roadmap (coarse/symmetric when built).
- ~~**7a** Morale as one scalar or three coupled tracks (suppression/cohesion/fatigue)?~~ → **Resolved:** three coupled tracks, layered onto soldier (suppression) vs. unit (cohesion, fatigue).
- ~~**8a** Promotion trigger?~~ → **Resolved:** attention-primary hydration under the Continuity Rule (§8.1–8.4); engine research (§8.3) rules out full-concrete and throttled-engine-unit alternatives. Calibration risk (§8.5) is the vertical slice's first target.
- ~~**9a** ORBAT navigator design for ~1,500 nodes.~~ → **Resolved:** structure known / status fogged; five navigation surfaces (event log, spatial, breadcrumb, ORBAT panel, bookmarks); task organization added as §6.6.
- ~~**11a** Command-sim layer: in-engine Lua vs. external process?~~ → **Resolved:** Lua-first behind a message-bus seam; external migration only as a profiled fallback.

---

*Next: pick the sections to deepen first. Suggested order — §8 (simulation LOD, highest risk), then §4–5 (belief + comms, the thesis), then §12 (lock the vertical slice scope).*
