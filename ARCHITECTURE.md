# Tu Tien Idle 2.0 — Technical Architecture

**Status:** Initial guardrails only. This is not permission to implement unapproved gameplay systems.

## Target
- Engine: Godot 4.8.
- Language: GDScript unless the Commander approves otherwise.
- Platforms: itch.io HTML5 (primary), Windows (secondary).
- Reference layout: 1280×720, responsive to other viewport sizes.
- The first milestone should be a small playable vertical slice, not the full game.

## Proposed first playable slice (proposal)
A single cultivation hub scene with:
- A visible cultivator and cultivation environment.
- Qi accumulation and a readable production rate.
- Realm/stage progress and breakthrough UI, using only confirmed formulas.
- Active cultivation and Momentum, implementing only confirmed behavior.
- Technique and cave upgrade UI only after their costs and purchase rules are approved.
- Save/load sufficient for a basic play session.

This list is a scope proposal. Unconfirmed prices, decay timing, grace periods, breakthrough requirements, offline rules, and new mechanics must remain configurable/test-only or unimplemented until approved.

## Suggested source layout
```
project.godot
scenes/
  main/
    Main.tscn
scripts/
  core/
  cultivation/
  progression/
  ui/
  save/
assets/
  characters/
  environments/
  effects/
  ui/
tests/
docs/
```
Create folders when the first real files need them; do not add empty scaffolding for speculative systems.

## Architectural boundaries
- Keep gameplay calculations separate from UI presentation.
- Centralize confirmed production calculations in one tested module.
- Keep save/load serialization separate from gameplay state mutation.
- UI reads state and sends explicit commands; it should not duplicate game formulas.
- Avoid global singletons unless a concrete cross-scene need exists.
- Avoid adding systems (combat, pets, farming, alchemy, exploration) to the first slice without an approved Issue.

## Data and persistence
- Save schema must be versioned before meaningful player data is shipped.
- Handle missing/corrupt save data without crashing.
- HTML5 persistence must be tested in the actual browser/export target; editor-only success is insufficient.
- Offline progress requires an approved rule for elapsed time, caps, clock manipulation, and platform behavior before implementation.

## Testing gates
1. Static checks / parse: project opens and scripts parse in Godot 4.8.
2. Unit or headless tests for deterministic formulas where feasible.
3. Manual gameplay smoke test for the main loop.
4. Save/load round trip.
5. HTML5 export and browser smoke test.
6. Windows export smoke test.

Record exact commands, engine version, environment, and results. Mark any unavailable test as **UNTESTED**.
