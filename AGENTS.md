# AGENTS.md — AI Agent Instructions

## Repository Summary

**top-down-rpg-02** is a Final Fantasy-style top-down RPG written in Python using **Pygame-CE**. It features overworld exploration, random turn-based combat, towns/shops/NPCs, and a post-pandemic fantasy story. Full architecture and design details are in [`PLAN.md`](./PLAN.md).

## Tech Stack

| Tool | Purpose |
|------|---------|
| Python 3 | Primary language |
| pygame-ce | Game engine |
| pytmx | Tiled `.tmx` map loading |
| pyscroll | Scrolling camera / map rendering |
| JSON | Data-driven content (enemies, items, spells, dialog) |

## Project Layout

```
run.py                  Entry point
requirements.txt        Dependencies
settings.py             All constants (resolution, FPS, colors, paths)
src/
  game.py               Main game loop and state manager
  states/               Game states (title, overworld, battle, town, …)
  entities/             Player, NPC, Enemy classes
  systems/              Battle engine, magic, inventory, encounter, save/load, quest flags
  ui/                   Reusable UI widgets (text box, menu, HUD)
  utils/                Spritesheets, animation, tilemap helpers
assets/                 Maps (.tmx), tilesets, sprites, music (OGG), sfx (WAV)
data/                   JSON content files (items, spells, enemies, encounters, shops, dialog, levels)
PLAN.md                 Full design document and phased implementation plan
```

## Development Phases

The project is built in six incremental phases (see `PLAN.md` for details):

1. **Phase 1** — Core engine & overworld movement
2. **Phase 2** — Battle system
3. **Phase 3** — Magic & inventory
4. **Phase 4** — Towns, NPCs & shops
5. **Phase 5** — Content, story & save system
6. **Phase 6** — Audio, polish & final

## Coding Guidelines

- **Style:** PEP 8. Snake_case for functions/variables, PascalCase for classes.
- **Constants:** All magic numbers (tile size, resolution, FPS, colors) go in `settings.py`.
- **States:** All states inherit from `src/states/base_state.py` and implement `enter()`, `exit()`, `update(dt)`, `draw(surface)`, `handle_input(event)`.
- **Data:** Game content (enemies, items, spells, dialog) lives in `data/*.json`. Do not hard-code content in Python source.
- **Delta time:** Always use `dt` passed to `update()` for frame-rate-independent logic.
- **Maps:** Use `pytmx` + `pyscroll`; do not implement custom tile rendering.

## Running the Game

```bash
pip install -r requirements.txt
python run.py
```

## Adding New Content

| Content type | Where to add it |
|---|---|
| New enemy | `data/enemies.json` |
| New item | `data/items.json` |
| New spell | `data/spells.json` |
| New NPC dialog | `data/dialog.json` |
| Shop inventory | `data/shops.json` |
| Encounter tables | `data/encounters.json` |
| XP/level tables | `data/levels.json` |
| New map | Tiled editor → export as `.tmx` to `assets/maps/` |

## Key Systems

### State Machine

```
Title → Overworld ↔ Battle
                 ↔ Town → Shop / Dialog / Inn
                 ↔ PauseMenu
Battle → Victory → Overworld
       → Defeat  → GameOver → Title
```

### Damage Formulas

- Physical: `(attacker.STR * attack_power / 2) - (target.DEF * armor_defense / 4)`
- Magical: `(caster.MAG * spell_power) - (target.MDF * resist / 4)`
- Critical: 2× damage, `LCK / 256` chance
- Variance: ±10%

### Stats

`HP`, `MP`, `STR`, `DEF`, `MAG`, `MDF`, `SPD`, `LCK`, `Level`, `EXP`

### Elements

Fire, Ice, Lightning, Earth, Wind, Water, Holy, Dark (0.5×/1×/2× multipliers)

### Quest Flags

Boolean flags in `src/systems/quest_flags.py` track story progression. NPCs and events check these flags to change behavior. Important flags include:

- `defeated_wolf_alpha` — completed Act 1 boss
- `found_subterra` — discovered the hidden underground city
- `obtained_exo_weapon` / `obtained_exo_armor` — secret best gear

## Notes for AI Agents

- Always consult `PLAN.md` for the authoritative design before implementing new features.
- When implementing a new phase, complete its verification checklist before moving on.
- Keep game content in JSON files; Python code should load and reference data, not hard-code it.
- The **Subterra** secret area must remain undiscoverable unless the player interacts with the hidden wall in the Stormcrag Mountains — no NPC should hint at it directly.
- Boss encounters are **scripted** (not random); they are triggered by stepping on a specific map tile or event.
- Save files are JSON; keep the schema backward-compatible when adding new fields (use `dict.get()` with defaults when loading).
