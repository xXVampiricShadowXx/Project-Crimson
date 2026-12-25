# Project Crimson

**Project Crimson** is a 1:1 scale, hyperrealistic 3D tactical military simulation built in **Unreal Engine 5 (UE5)**. It focuses on real-world **US Special Operations Forces (SOF)** conducting night-time raids on Middle Eastern compounds, driven by fully autonomous, doctrine-accurate AI.

---

## Agent & Collaborator Onboarding Rules

If you are picking up this project, adhere strictly to these working constraints:

1. **No Code Yet:** The project is currently in the design and behavioral specification phase. Write all logic, systems, and architecture in **non-code, structured operational prose** (Markdown or HTML). Do not generate C++, Blueprints, or code-formatted pseudocode unless explicitly requested.
2. **Zero Choreography:** Never design map-specific triggers, scripted patrol splines, or hardcoded breach sequences. Every AI behavior must be systemic, dynamic, and map-agnostic so the exact same force can be dropped into any compound and operate cleanly.
3. **Uncompromising Realism:** Real-world CQB doctrine, weapons, equipment, lighting physics, and human friction take priority over "gamey" abstractions.
4. **Build Slice 2 into Slice 1's Foundation:** Even though Vertical Slice 1 only requires eliminating all combatants, Rules of Engagement (ROE), target classification, and HVT escalation states must be built into the core data model from day one.

---

## Core Design Pillars

* **1:1 Scale & High-Detail 3D:** Tight, authentic interior and courtyard geometry (50x50m to 200x200m compounds) with high-fidelity UE5 night lighting, NVGs, IR lasers, muzzle bloom, volumetric dust/smoke, and physicalized breaching.
* **Real-World SOF Doctrine:** Operators execute authentic tactics—outer cordon containment, interlocking sectors of fire, stacking, mechanical/ballistic/explosive breaching, slicing thresholds (pieing), limited penetration, dead-space clearing, and Sensitive Site Exploitation (SSE).
* **Full Autonomy First:** The immediate goal is a completely autonomous AI-vs.-AI operation requiring zero player intervention. (Player command, tactical pause, direct possession, and multiplayer are planned for later phases on top of this autonomous core.)
* **Strict 3D Perspective:** There is no top-down/orthographic blueprint camera. All observation and command happen in 3D perspective.

---

## Default Task Organization (24-Operator Raid Force)

A standard compound raid uses a realistic **24-operator US SOF task organization** as the doctrine-recommended default:

* **Assault Element Alpha (6 Operators):** Primary breach-and-clear team (point, breacher, assaulters, medic/SSE-capable lead).
* **Assault Element Bravo (6 Operators):** Secondary entry vector, interior room-clearing, and detainee/HVT security.
* **Cordon / Support-by-Fire Element Charlie (8 Operators):** Two 4-man teams locking down outer walls, alleyways, gates, exfil lanes, and elevated overwatch.
* **Command & Enablers (4 Operators):** Troop leadership, communications/ISR relay, EOD/specialist support, and medical/SSE readiness.

### Autonomous Defender Garrison
Defenders operate on an asymmetric, non-scripted doctrine rather than mindless rushing:
* **Escalation States:** *Security/Idle* → *Local Stand-To* → *Reinforce Chokes* → *Barricade / HVT Delay* → *Breakout / Exfil*.
* **Tactics:** Use interior hard cover, firing ports, choke holds, blind/suppressive bursts, and fallback routes. When an HVT is present, defenders prioritize routing the HVT to the strongest interior cover with dedicated bodyguards.

---

## Systemic Architecture (Non-Code Overview)

### 1. Map-Agnostic Spatial Graph
When any compound loads, the simulation scans geometry and minimal tags to build a live operational map:
* **Zones:** Exterior perimeter, courtyards, rooms, hallways, stairwells, rooftops.
* **Portals:** Doors (hinge side, lock state, breachability, width), windows, breachable wall panels, and gaps.
* **Tactical Anchors:** Auto-scored hard/soft cover points, firing arcs, fatal funnels, and elevated dominance nodes.
* **Power & Lighting Hooks:** Breaker boxes linked to exterior floodlights and interior lighting groups.

### 2. Three-Layer Autonomous AI Loop
* **Commander Layer (Intent & Deconfliction):** Assigns outer cordon before committing assault stacks; carves out **no-fire corridors** to prevent blue-on-blue; selects separate entry portals for Alpha and Bravo; releases **go-codes** strictly on readiness gates (staging, sector coverage, comms clear)—never blind timers; dynamically re-plans if a portal is blocked, mined, or pinned.
* **Element / Squad Layer (Drills & Shared Belief):** Executes stacking, breaching, utility deployment, clearing, and SSE holds. Operates on **shared belief memory** (last-known positions, gunfire bearings, confidence decay) communicated within realistic radio/audio limits—no omniscient wallhacks.
* **Operator Layer (Execution & Friction):** Manages stances, corner peeking, NVG/IR-laser/white-light toggling, reloads, weapon malfunctions, stamina/weight, plate impacts, and casualty dragging/medical aid.

### 3. Night-Raid Physics & Signatures
* **NVGs:** Depth-perception limits, light bloom from floodlights/muzzle flashes, and IR laser/strobe visibility.
* **Thermal:** Detects heat soak (bodies, engines, generators) through smoke and dust, but *not* through solid masonry.
* **Acoustics:** Suppressed subsonic vs. unsuppressed fire propagation and echo across connected rooms and courtyards.

---

## 3D Camera Stack

The camera rig is decoupled from the simulation so switching views never interrupts AI execution:

* **Tactical Free Cam (*Men of War* style):** Angled 3D orbit and pan camera anchored around squads, walls, and breach points.
* **Full Free Cam:** Unconstrained 3D fly/spectator camera with *Follow Operator*, *Track Contact*, and *Auto-Frame Breach* modes.
* **Cinematic Cam:** Combines **Helmet-Cam** (operator POV with NVG vignette, IR/white-light bloom, weapon cant, recoil, comms static) with **Dynamic Movie Shots** (over-the-shoulder, low-angle breach framing, exterior crane moves that automatically fall back to Helmet-Cam in tight interiors).
* **Future — TOC Cam Feed:** Multi-feed headquarters monitor view combining switchable helmet-cams with overhead drone/ISR feeds.
* **HUD Toggle:** A single keystroke strips all world-space callsigns, sector arcs, and debug telemetry for clean, film-style observation.

---

## Vertical Slice Roadmap & Acceptance Gates

### Vertical Slice 1: Compound A (Reliability & Doctrine Proof)
* **Scenario:** Night raid on a Middle Eastern compound. 24-operator US SOF AI vs. autonomous garrison.
* **Objective:** Eliminate all armed combatants.
* **Acceptance Criteria:**
  * Load, execute, reset, and re-run repeatedly (20+ runs) with **zero crashes, nav deadlocks, or blue-on-blue loops**.
  * Every run ends in a clean terminal state (Victory, Defeat, or clean Time/Ammo/Deadlock Abort).
  * Cordon holds deconflicted outer sectors; assault elements run synchronized go-codes and proper room-clearing; defenders use cover and react to noise, flashbangs, and power cuts.

### Vertical Slice 2: Compound B (ROE & Escalation Proof)
* **Scenario:** Night raid on a *different* compound using the exact same map-agnostic AI.
* **Primary Objective:** Capture the High-Value Target (HVT) alive.
* **Secondary Objective:** Eliminate all remaining armed combatants.
* **Acceptance Criteria:**
  * AI distinguishes between `Armed Combatant`, `HVT`, `Non-Combatant`, and `Detainee`.
  * Identifying the HVT shifts ROE toward flashbangs, controlled pairs, and an **Assault-to-SSE handoff** (securing and restraining the HVT while remaining elements finish the secondary clear).

### Post-Run Telemetry Log
Every autonomous run exports a structured summary recording: outcome, duration, ammunition and specialty usage, breach aborts, blue-on-blue incidents, friendly/enemy casualties, HVT status, and any deadlock flags.

---

## Full Game Vision (Post-Vertical Slice)

Once Slices 1 and 2 pass their acceptance gates, Project Crimson expands into two primary modes:

* **Story Campaign (Hand-Crafted):** Gritty, grounded narrative missions (*Call of Duty*-paced set pieces and continuity) set in bespoke compounds with persistent squad callsigns, injuries, and gear.
* **Sandbox / Skirmish Mode (Procedural):** Rule-governed, tile-based procedural compound generation paired with coherent defender capability archetypes. Players select their force composition (with a one-click **Doctrine Recommended** default) and choose to **Watch (AI vs. AI)**, **Command (vs. AI)**, or play **PvP**.

---

## Planned Documentation Structure

As the design expands, keep specifications organized in `docs/` using plain operational prose:

* `docs/01-spatial-graph.md` — Zone, portal, cover, and power/lighting indexing rules.
* `docs/02-doctrine-and-oob.md` — 24-operator task organization, equipment signatures, and defender archetypes.
* `docs/03-autonomous-ai-loop.md` — Commander, Element, and Operator decision flows and stalemate guards.
* `docs/04-vertical-slices.md` — Detailed Slice 1 / Slice 2 acceptance checklists and telemetry schema.
* `docs/05-camera-rig.md` — Camera behavior, cinematic fallback rules, and future TOC feed design.
