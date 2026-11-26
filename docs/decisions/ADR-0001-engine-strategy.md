# ADR-0001: Benchmark engine options before committing

- **Status:** Accepted
- **Date:** 2026-11-26

## Context

Out on Parole is an existing C11 + raylib game with a custom renderer and implemented gameplay systems for a procedural city, vehicles, pedestrians, combat, police, jobs, missions, audio, and UI. Replacing the engine would discard working code and require gameplay and content migration.

The project targets Windows PC, balanced visual quality, and incremental evolution rather than an immediate full-scale rewrite.

## Decision

1. Keep C + raylib as the production engine while gathering baseline measurements.
2. Build a small Unreal Engine 5 comparison prototype with equivalent scope and asset quality.
3. Compare visual quality, CPU/GPU frame time, memory, iteration speed, build/package reliability, content workflow, and migration cost.
4. Select one production engine using the measured scorecard.
5. Do not maintain a permanent dual-engine architecture.

Raylib remains the default unless UE5 demonstrates a decisive, evidenced benefit that justifies the cost of migration.

## Consequences

- No large engine-specific feature expansion before the benchmark gate.
- The current gameplay systems remain usable during evaluation.
- The UE5 prototype is disposable and must not become a second production codebase.
- Engine selection is revisited only when new evidence materially changes the trade-off.

## Exit evidence

- Reproducible Windows benchmark builds for both candidates.
- Equivalent representative city-block scene and player/vehicle interactions.
- Recorded hardware, quality settings, frame-time and memory results.
- Short effort estimate for migrating existing gameplay and assets.
