# GitHub Copilot Instructions

## Project Overview

This is a **Final Fantasy-style top-down RPG** built with **Python** and **Pygame-CE**. The game features overworld exploration, random turn-based encounters, towns with shops/NPCs, and a story about a White Knight vs. Black Knight in a post-pandemic world.

## Tech Stack

- **Language:** Python 3
- **Engine:** `pygame-ce` (actively maintained Pygame fork)
- **Maps:** Tiled Map Editor → `.tmx` files loaded via `pytmx` + `pyscroll`
- **Data:** JSON files for items, spells, enemies, dialog, shops
- **Resolution:** 256×224 native (SNES-like), scaled 3× to 768×672 window
- **Audio:** Pygame mixer, OGG/WAV files

## Architecture

### Core Pattern: State Machine

The game loop delegates to the current state. States manage their own input, update, and rendering.

```
States: Title → Overworld ↔ Battle
                         ↔ Town → Shop / Dialog / Inn
                         ↔ PauseMenu (inventory, equipment, stats, save)
        Battle → Victory → Overworld
               → Defeat → Game Over → Title
```

### Project Structure

```
top-down-rpg-02/
├── run.py                  # Entry point
├── requirements.txt        # pygame-ce, pytmx, pyscroll
├── settings.py             # Constants (resolution, FPS, colors, paths)
├── src/
│   ├── game.py             # Game class: loop, state manager
│   ├── states/
│   │   ├── base_state.py   # Abstract state
│   │   ├── title.py
│   │   ├── overworld.py
│   │   ├── battle.py
│   │   ├── town.py
│   │   ├── shop.py
│   │   ├── dialog.py
│   │   ├── pause_menu.py
│   │   └── game_over.py
│   ├── entities/
│   │   ├── player.py
│   │   ├── npc.py
│   │   └── enemy.py
│   ├── systems/
│   │   ├── battle_engine.py
│   │   ├── magic.py
│   │   ├── inventory.py
│   │   ├── encounter.py
│   │   ├── camera.py
│   │   ├── save_load.py
│   │   └── quest_flags.py
│   ├── ui/
│   │   ├── text_box.py
│   │   ├── menu.py
│   │   ├── hud.py
│   │   └── battle_hud.py
│   └── utils/
│       ├── spritesheet.py
│       ├── animation.py
│       └── tilemap.py
├── assets/
│   ├── maps/               # .tmx files
│   ├── tilesets/
│   ├── sprites/
│   ├── ui/
│   ├── music/              # OGG
│   └── sfx/                # WAV
└── data/
    ├── items.json
    ├── spells.json
    ├── enemies.json
    ├── encounters.json
    ├── shops.json
    ├── dialog.json
    └── levels.json
```

## Coding Conventions

- Follow **PEP 8** style (4-space indentation, snake_case for variables/functions, PascalCase for classes).
- All game constants (resolution, FPS, tile size, colors) live in `settings.py`; do not hard-code magic numbers elsewhere.
- States inherit from `base_state.py` and implement `enter()`, `exit()`, `update(dt)`, `draw(surface)`, and `handle_input(event)`.
- Game data (enemies, items, spells, dialog) is defined in JSON under `data/`; Python code loads and references it — do not hard-code game content in source files.
- Use `pytmx` + `pyscroll` for all tilemap work; do not implement custom tile rendering from scratch.
- Delta-time (`dt`) is passed to every `update()` call; use it for frame-rate-independent movement.

## Damage & Game Formulas

- **Physical:** `damage = (attacker.STR * attack_power / 2) - (target.DEF * armor_defense / 4)`
- **Magical:** `damage = (caster.MAG * spell_power) - (target.MDF * resist / 4)`
- **Critical:** 2× damage, chance = `LCK / 256`
- **Variance:** ±10% random modifier on all damage

## Stats

HP, MP, STR, DEF, MAG, MDF, SPD, LCK, Level, EXP

## Elements

Fire, Ice, Lightning, Earth, Wind, Water, Holy, Dark — enemies have 0.5×/1×/2× multipliers.

## Status Effects

Poison (tick damage), Blind (−50% hit), Silence (no spells), Sleep (skip turns, wake on hit), Haste (+50% SPD), Slow (−50% SPD), Protect (+50% DEF), Shell (+50% MDF)

## Key Design Notes

- The save/load system serializes player stats, inventory, map position, and quest flags to a JSON file.
- Quest progression is tracked via boolean flags in `quest_flags.py` (e.g., `defeated_wolf_alpha`, `found_subterra`).
- The hidden **Subterra** city in the Stormcrag Mountains is an optional secret area containing the best gear in the game (Exo Weapon, Exo Armor).
- Boss encounters are scripted (not random) and have unique multi-phase AI patterns.
- The game targets a SNES-era aesthetic: 16×16 tiles, 32×32–48×48 character sprites, chiptune audio.
