# TU TIEN IDLE 2.0 — GAME RULES

## 1. Project Identity
- Project: Tu Tiên Idle 2.0
- Genre: Xianxia RPG + Incremental / Idle
- Target platforms: itch.io HTML5 and Windows
- Engine: Godot (version to be confirmed)
- Visual direction: Fantasy anime 2D RPG.
- Main goal: Build an immersive cultivation world with meaningful progression and engaging gameplay.

## 2. Development Rules
1. Do not modify confirmed gameplay rules without approval from the Commander.
2. Do not remove existing systems without approval.
3. Every new feature must have a clear gameplay purpose.
4. Avoid unnecessary complexity.
5. Keep the project playable after every major development milestone.
6. Test changes before merging them into the main branch.

## 3. Cultivation Rules
- Initial cultivation method: Active cultivation.
- Initial spirit root: Fixed.
- Realm progression must be balanced.
- Realm breakthroughs and cultivation resource production are separate mechanics.

## 4. Qi and Breakthrough Rules
- When advancing a cultivation stage, current cultivation Qi is multiplied by 1.25.
- The Qi required for a breakthrough is calculated separately.
- Never confuse the current Qi multiplier with the breakthrough requirement formula.

## 5. Cultivation Production
Existing production formula:

base = (1 + 1.25 × (technique_level - 1) + 0.55 × (cave_level - 1))
       × (1 + 0.35 × (root_grade - 1))
       × cultivation_efficiency

active_rate = base × momentum × pill_multiplier

- Realm stage does not directly multiply production.
- Displayed production rate is rounded to one decimal place.

## 6. Momentum / Vận Công
- Hard cap: x3.0.
- Each successful training action increases momentum by x0.05.
- Momentum decays over time without training.
- Soft cap and decay behavior must be preserved unless explicitly redesigned and approved.

## 7. Reincarnation / Trùng Tu
Existing confirmed rule:
- Preserve all owned assets.
- Preserve all items.
- Preserve all upgrades.
- Reset cultivation realm.
- Reset current Qi.
- Reset current-life cultivation progress.

Keep the rule simple. Do not introduce complicated item classifications or conversion rules without approval.

## 8. Project Collaboration
- Gemini, Claude and ChatGPT must follow this document.
- AI agents must identify assumptions instead of inventing rules.
- Conflicting proposals must be reported to the Commander.
- No AI may independently redefine confirmed mechanics.

## 9. Unconfirmed for Version 2.0
The following require further design decisions:
- Combat and exploration systems.
- Spirit pets.
- Immortal Tree.
- Spiritual farming.
- Alchemy.
- Enlightenment system.
- Equipment and item progression.
- UI and visual architecture.
- HTML5 save implementation.

## 10. Final Authority
The Commander has final approval over all gameplay, design and architecture decisions.

This document is the shared baseline for all AI contributors. Changes must be recorded and approved.
