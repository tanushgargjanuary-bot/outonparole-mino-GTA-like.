# Out on Parole — Technical Architecture & Development Roadmap

**Status:** Accepted development strategy  
**Date:** 2026-11-26  
**Primary platform:** Windows PC  
**Engine strategy:** Benchmark current C + raylib against Unreal Engine 5; retain raylib by default unless a measured prototype proves migration is worth its cost.  
**Visual target:** Balanced realism, with performance and coherent art direction treated as first-class requirements.  
**Scope:** Evolution of the existing game, preserving its identity and working systems.

---

## 1. Product direction

Out on Parole will evolve from a compact open-world crime game into a deeper, more immersive sandbox. GTA VI is a quality reference for world believability, presentation, systemic gameplay, and interaction density—not a literal production-size target or an asset target.

The project will prioritise:
1. A coherent, distinctive city that feels inhabited.
2. Responsive on-foot and vehicle controls.
3. Interconnected civilian, traffic, crime, and police systems.
4. Activities and missions that use the same simulation rules as free roam.
5. Strong performance and stability on Windows PCs.

No feature is approved solely because it sounds impressive. It must improve the playable experience and integrate with existing systems.

## 2. Confirmed constraints and baseline

The fork currently contains the same initial source snapshot as upstream. The codebase is C11 + raylib with a custom renderer, procedural city generation, custom vehicle physics, pedestrian simulation, combat, police logic, jobs/missions, HUD, effects, and audio.

Current architectural anchors:
- `src/main.c`: fixed-step game loop, input abstraction, scripted input/recording.
- `src/game.h`: shared game types and subsystem contracts.
- `src/world.c`: procedural city, geometry, textures, traffic/walking graphs, collision.
- `src/render.c`: custom OpenGL shader pipeline, shadows, lighting, post-processing.
- `src/car.c`: vehicle dynamics, collision, traffic AI and population.
- `src/ped.c`: player and civilian movement, state machines, animation and crowds.
- `src/cops.c`: crime scoring, witnesses, wanted levels, police pursuit and helicopter.
- `src/jobs.c`, `src/missions.c`: activities and mission flow.
- `src/fx.c`, `src/audio.c`, `src/hud.c`: feedback and presentation.
- `Makefile`: current build and distribution pipeline.

Important baseline limits to verify by measurement:
- Entity capacities and update costs (`MAX_PEDS`, `MAX_CARS`, cop/witness caps).
- World geometry and draw-call/batching behaviour.
- Asset pipeline dependence on external `raw/` inputs.
- Windows build path currently relies on a macOS/Homebrew cross-compilation setup; replace with a reproducible Windows-native or CI build.
- Current game uses a compact custom renderer and procedural content. A full engine rewrite would discard substantial working code.

## 3. Engine decision: benchmark, then commit

### Default: continue with C + raylib

Keep the existing engine as the production path during the benchmark. It already has domain-specific systems and a custom 3D renderer. Do not migrate based on screenshots or feature-list comparisons.

### UE5 evaluation prototype

Build a small, isolated vertical slice in Unreal Engine 5. It must reproduce the same test scene and interactions as the raylib benchmark:
- One compact city block with road, sidewalk, buildings, lights, and a small set of props.
- One controllable character with camera and basic locomotion.
- One drivable vehicle with basic collision.
- A small civilian/traffic simulation.
- Day/night lighting and a representative weather effect.
- Packaged Windows build.

Use equivalent asset quality, camera, resolution, and target hardware. Compare total development effort, frame time, memory, visual quality, iteration speed, packaging complexity, and ability to integrate existing gameplay systems.

### Decision gate

Continue raylib if it can deliver the target look and content density within the available performance and development budgets. Migrate only if UE5 demonstrates a decisive net gain and a credible migration plan exists for gameplay, assets, and data.

Do not attempt to run both engines as a permanent dual-engine game. The benchmark is temporary and disposable.

## 4. Target technical architecture (raylib path)

Use a modular, data-oriented C architecture. Keep C as the primary language unless a measured need justifies adding a tool or library. Avoid a premature ECS rewrite.

### Layering

**Platform layer**
- Window, input, file system, timing, audio device, controller support.
- Windows-first build, with platform-specific code isolated.

**Core runtime**
- Fixed 60 Hz simulation tick.
- Variable-rate rendering with interpolation where safe.
- Deterministic random seed and scriptable input for repeatable tests.
- Save/load, config, logging, profiling and debug overlays.

**World layer**
- World seed and authored world data.
- Spatial queries, collision, roads, lanes, pedestrian graph, districts and navigation.
- Static geometry separated from dynamic entities.
- Streaming-ready region/chunk ownership; implement streaming only when measured world scale requires it.

**Simulation layer**
- Player controller and animation state.
- Vehicles and traffic.
- Pedestrians and civilian behaviour.
- Crime, witnesses, police response and wanted level.
- Interactions, shops, jobs, missions, economy and persistence.
- Shared event interface for gunshots, crashes, theft, witness reports, damage, arrests and mission triggers.

**Presentation layer**
- Renderer, materials, lighting, shadows, fog, weather, post-process.
- Character and vehicle rendering.
- Effects, decals, audio, radio, UI and camera.
- Presentation reads simulation state; it must not become the owner of gameplay rules.

**Content/tooling layer**
- Asset import/validation and manifest generation.
- Data-driven vehicle, pedestrian, weapon, shop and mission definitions.
- World authoring tools and debug visualisation.
- Build and packaging scripts.

### Proposed source layout (incremental, not a mass file move)

```
src/
  core/       timing, events, config, save, profiling
  platform/   windows, input, filesystem, audio-device glue
  world/      regions, roads, collision, districts, navigation
  gameplay/   player, vehicles, peds, combat, crime, police
  content/    asset manifests, data loading, definitions
  render/     renderer, materials, lighting, weather, camera
  ui/         HUD, map, menus
  audio/      mixer, ambience, radio, spatial audio
  tools/      debug UI, capture, validation
tests/
  unit/
  integration/
  scenarios/
assets/
  source/
  runtime/
data/
  vehicles/
  pedestrians/
  weapons/
  missions/
  world/
docs/
  architecture/
  decisions/
  roadmap/
```

Do not move existing files just to match this diagram. First establish clear module boundaries and tests; move files in small commits when useful.

## 5. Core system contracts

### Simulation and events
- Keep gameplay on fixed simulation steps.
- Introduce typed events for cross-system communication. Example: `CrimeEvent`, `WitnessReportEvent`, `VehicleDamageEvent`, `WorldInteractionEvent`.
- Events carry source, location, timestamp/tick, severity and stable entity identifiers.
- Avoid global cross-module writes. Subsystems publish events; the owning system applies state changes.
- Keep a bounded event queue with overflow diagnostics.

### Entities and performance
- Retain fixed-capacity pools initially; they fit the current small game and simplify ownership.
- Add stable generation-counted handles before supporting more persistent entities.
- Add spatial buckets/grid for local neighbour, collision, perception and audio queries where profiling shows repeated full scans are expensive.
- Use simulation LOD: full AI near player, simplified updates at medium range, low-frequency/background state at distance, despawn/recreate only for non-persistent ambient actors.
- Separate persistent world actors from temporary ambient population.

### World and streaming
- Preserve current procedural city as a valid fallback and test scene.
- Add region metadata: district, road network, spawn zones, ambient profiles, density and world bounds.
- Use deterministic region seeds so generation is reproducible.
- Do not add large-world streaming until memory, draw-distance, or content authoring measurements justify it.

### Rendering
- Preserve the custom renderer while measuring it.
- Introduce explicit material definitions rather than relying only on packed vertex colour conventions.
- Improve visual quality in this order: material response and roughness; texture resolution/variation; lighting and shadow stability; environment composition; foliage/props; weather and wet surfaces; selective post-processing.
- Use instancing/batching and frustum/distance culling before expensive visual effects.
- Use a scalable quality preset system: Low, Medium, High. Defaults should target stable performance, not maximum settings.
- Avoid expensive screen-space effects until GPU timings show headroom.

### Vehicles
- Keep current physics and handling as baseline.
- Define vehicle tuning as data: mass, torque curve, gear ratios, braking, steering, grip, suspension, drag, damage zones.
- Improve tactile handling, suspension response, braking/traction and vehicle audio before adding a large catalogue.
- Add damage states with visible and handling consequences.
- Keep police, traffic and player vehicles on a shared vehicle model.

### Pedestrians and civilian AI
- Use explicit behaviour states and reusable decision functions.
- Separate perception, decision, navigation and animation.
- Add daily schedule archetypes only after pathfinding and crowd update costs are measurable.
- NPC reactions should be caused by events and context: noise, visible crimes, collisions, threats, emergency vehicles.
- Keep identity and persistence bounded: important named actors persist; ambient crowds can be pooled.

### Crime and police
- Turn crime reporting into a traceable event pipeline:
  action -> perception -> witness/recording -> report delay -> police dispatch -> search/pursuit -> arrest/escape -> cooldown and consequences.
- Track confidence and information quality, not just a global wanted score.
- Differentiate visual identification, vehicle identification, last-known location and reported suspect details.
- Ensure line-of-sight, sound propagation, occlusion and witness behaviour can be tested separately.
- Police response must use shared traffic/navigation systems and must not spawn unfairly in the player's view.

### Missions and activities
- Express mission steps as data/state graphs where practical.
- Reuse the same interaction, crime, vehicle and world event systems as free roam.
- Add optional approaches and failure recovery incrementally.
- Save mission progress only at defined checkpoints.
- Keep mission scripting separate from UI presentation.

### Save and persistence
- Version save data from the first implementation.
- Save stable entity IDs and authoritative game state, not raw C structs.
- Include migration/version checks and corruption-safe backups.
- Persist player state, money, owned vehicles, key world changes, mission flags and selected important NPC state.
- Do not persist ephemeral particles or ambient crowd positions.

## 6. Quality and performance targets

These are provisional acceptance targets for a representative Windows baseline PC. Confirm after collecting real hardware measurements.

- 1080p, Medium preset: target stable 60 FPS; minimum acceptable average 50 FPS with no recurring severe frame-time spikes.
- 1% low target: 45 FPS or better in the agreed benchmark scene.
- Fixed simulation step: 60 Hz, with no unbounded catch-up spiral.
- No crash, memory leak, NaN physics state, or save corruption in a 30-minute stress scenario.
- Track CPU frame time, GPU frame time, memory, entity counts, draw calls, visible triangles and event-queue overflow.
- Establish a reference machine profile and record results for every performance-sensitive release.

Do not claim a specific GPU/CPU minimum until benchmarks are collected.

## 7. Implementation roadmap

### Phase 0 — Repository and build foundation
Deliverables:
- Confirm the fork, branch policy and upstream remote.
- Preserve upstream baseline tag/branch.
- Document asset provenance, licences and missing `raw/` inputs.
- Make a clean, reproducible Windows build.
- Add GitHub Actions build + smoke test.
- Add debug HUD: frame time, CPU/GPU timings where available, entity counts, draw calls, memory and seed.
- Capture a known baseline scene and scripted run.

Exit criteria:
- New clone can build on Windows from documented steps, given documented dependencies/assets.
- Game launches; scripted scenario produces stable, repeatable results.
- Baseline performance report is checked into docs.

### Phase 1 — Engine benchmark and decision record
Deliverables:
- Raylib performance/visual prototype with representative scene.
- UE5 equivalent prototype.
- Comparison scorecard and short migration estimate.
- Architecture Decision Record (ADR) selecting the production engine.

Exit criteria:
- Decision is evidence-based and signed off before major engine-specific investment.
- If raylib wins or is sufficiently capable, close the UE5 spike and continue.
- If UE5 wins decisively, stop raylib feature work and write a staged migration plan before porting content.

### Phase 2 — Technical hardening
Deliverables:
- Typed event bus and stable entity handles.
- Spatial partitioning for high-frequency local queries where profiling justifies it.
- Data definitions for cars, weapons and mission parameters.
- Configurable quality presets.
- Versioned save/load.
- Automated regression scenarios for driving, crime, police pursuit and missions.

Exit criteria:
- No gameplay regressions in the scripted test suite.
- Save/load survives version and corruption tests.
- Performance remains within budget.

### Phase 3 — Visual and world quality
Deliverables:
- Material system and better surface response.
- Improved building/facade and prop variety.
- Better vegetation, street furniture, signs and district identity.
- Improved shadows, ambient occlusion only if affordable, fog and colour grading.
- Weather: begin with clear, overcast and rain; wet-road response later.
- Improved day/night transitions, window lights and headlights.

Exit criteria:
- A polished representative district looks coherent at street level and from the driving camera.
- Visual improvements maintain target frame times on the reference PC.

### Phase 4 — Gameplay and simulation depth
Deliverables:
- Refined player movement and animation transitions.
- Vehicle handling and damage pass.
- Better pedestrian reactions and crowd variation.
- Improved traffic yielding, congestion and emergency response.
- Crime evidence and witness/reporting pipeline.
- Police search states and more legible pursuit escalation.
- More varied missions and activities built on common systems.

Exit criteria:
- At least one complete emergent loop works: crime -> witness -> report -> response -> pursuit/search -> escape/arrest -> persistent consequence.
- Free-roam systems interact predictably and can be tested independently.

### Phase 5 — Content, interiors and polish
Deliverables:
- A small number of high-quality enterable interiors before broad interior count.
- A distinct district with landmarks and activity density.
- Mission variety, economy sinks/rewards, shops and vehicle services.
- Better radio, ambient audio, traffic sound and location-based ambience.
- UI, map, interaction feedback, settings, accessibility and onboarding polish.

Exit criteria:
- A complete vertical slice has a clear gameplay loop and replay value.
- Content uses consistent art direction and verified asset provenance.

### Phase 6 — Release readiness
Deliverables:
- Installer/portable Windows distribution.
- First-run asset/config setup.
- Crash logs and diagnostics.
- Performance presets and hardware validation.
- Credits, asset notices and licence compliance.
- Release checklist and known-issues list.

Exit criteria:
- Clean install works on a Windows machine without development tools.
- 30-minute playtest passes.
- No critical crash, progression blocker, or data-loss issue remains.

## 8. First implementation sprint

Do these in order. Avoid adding new gameplay features until the build and baseline are reliable.

1. Create `docs/architecture/TECHNICAL_ARCHITECTURE.md` (this document) and `docs/roadmap/ROADMAP.md`.
2. Add `docs/decisions/ADR-0001-engine-strategy.md` recording benchmark-first, raylib default.
3. Record upstream baseline commit and fork origin.
4. Inspect and repair Windows build pipeline. Current Makefile's Windows path invokes Apple clang/Homebrew tooling and is not a portable Windows-native developer workflow.
5. Add a Windows CI workflow.
6. Add deterministic scenario capture and baseline performance report.
7. Produce a small UE5 benchmark scene only after the raylib scene and metrics are reproducible.

## 9. Engineering rules

- Small, reviewable changes; no giant rewrite.
- One subsystem owner per piece of authoritative state.
- No new dependency without a concrete requirement and maintenance rationale.
- No broad increase to entity caps before profiling.
- No cosmetic effect before a stable baseline.
- Keep debug controls and scripted scenarios available in development builds.
- Every feature has acceptance criteria and a regression test.
- Preserve gameplay behaviour unless a change is deliberate and documented.
- Do not copy GTA assets, branding, characters, maps, music, UI, or proprietary code. Build an original setting and identity.

## 10. Licensing and repository handling

The fork is currently visible as public in GitHub metadata. Setting it to private is a separate repository settings operation; it has not been changed by this plan.

Private visibility is not a licence and does not grant rights to use or redistribute upstream code or assets. The upstream README credits Quaternius assets as CC0, a vehicle pack as CC BY 4.0, and several audio sources. Preserve required attribution and inspect each asset's source terms. The upstream repository has no declared repository-level licence in its current README snapshot. Keep the fork private for development if desired, but obtain clarification/permission from the original author before distributing a derivative, and do not remove required third-party notices.

---

## Definition of success

Out on Parole succeeds when a player can explore a distinctive city, drive vehicles that feel convincing, interact with civilians, create trouble, experience a fair and reactive police response, and discover activities without the world feeling like a static backdrop. Visual fidelity supports that experience; it does not substitute for it.
