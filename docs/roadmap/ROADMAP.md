# Out on Parole — Implementation Roadmap

See [Technical Architecture](../architecture/TECHNICAL_ARCHITECTURE.md) for the complete architecture, design constraints, system contracts, performance targets, and exit criteria.

## Milestones

| Milestone | Focus | Gate |
|---|---|---|
| 0 | Repository, assets, reproducible Windows build, CI, baseline telemetry | Clean Windows build and repeatable scripted run |
| 1 | Raylib vs UE5 benchmark | Accepted engine decision record |
| 2 | Runtime hardening: events, entity handles, save schema, profiling, regression scenarios | No regressions; stable save/load |
| 3 | Visual/world quality: materials, city detail, foliage, lighting, weather | One polished district within performance budget |
| 4 | Simulation depth: vehicles, pedestrians, traffic, crime and police | Complete emergent crime-to-consequence loop |
| 5 | Content and polish: interiors, missions, economy, radio, UX | Replayable vertical slice |
| 6 | Windows release readiness | Clean-install and 30-minute playtest gates |

## Immediate sprint

1. Confirm clean Windows build dependencies and missing raw inputs.
2. Replace the macOS/Homebrew-specific Windows cross-compilation path with a reproducible Windows-native or CI workflow.
3. Add baseline scripted scenarios and profiling telemetry.
4. Capture a reference scene and record frame-time, memory, entity-count and draw-call measurements.
5. Build the UE5 comparison scene only after the raylib benchmark can be reproduced.

## Work sequencing rules

- Small, reviewable commits.
- Preserve the existing playable baseline.
- No feature expansion before build/test reliability.
- No increase to entity caps without profiling.
- Every gameplay change requires an acceptance criterion and regression scenario.
- No GTA proprietary assets, branding, maps, music, UI, characters, or code.
