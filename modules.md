# Module Plan

## Project Structure

- `project.godot`: Godot 4.6 project settings and portrait viewport.
- `scenes/Main.tscn`: single entry scene.
- `data/balance.json`: all first-pass tuning values.
- `scripts/core/game_flow.gd`: game state, countdown, win/loss, frame update orchestration, module wiring.
- `scripts/core/start_flow_controller.gd`: start menu / match-ready visibility and selected-character handoff.
- `scripts/rooms/room_state.gd`: irregular room cells, build cells, bed, door, HP, occupant, and buildings.
- `scripts/actors/human_agent.gd`: player/AI human state, coins, room assignment, life state.
- `scripts/actors/human_room_selection_ai.gd`: countdown-phase AI room selection and path movement.
- `scripts/actors/human_build_ai.gd`: sleeping AI build and upgrade decisions.
- `scripts/actors/player_controller.gd`: visible 2D player avatar and movement.
- `scripts/actors/ghost_ai.gd`: ghost target choice, movement, scaling, healing, and drawing.
- `scripts/systems/economy_system.gd`: once-per-second human income.
- `scripts/systems/build_upgrade_system.gd`: costs, upgrades, build slots, building labels.
- `scripts/systems/player_action_system.gd`: player close-door, sleep, upgrade, build, and repair commands.
- `scripts/systems/rank_system.gd`: persistent win/loss-only ranked progression and promotion/demotion rules.
- `scripts/systems/combat_system.gd`: ghost damage, turret damage, repair, freeze effect, human death.
- `scripts/map/room_layout_builder.gd`: static room layout definitions, generated full-cell walls, door/entry/approach cells, bed cells, and default build cells.
- `scripts/map/map_navigation_rules.gd`: map cell lookup, corridor checks, door passability, and movement validation.
- `scripts/map/dorm_map.gd`: non-linear corridor cells, irregular room cells, build grid, and visual map rendering.
- `scripts/interactions/world_interaction_handler.gd`: world tap interpretation for pre-sleep and room-object selection.
- `scripts/dev/dev_mode_controller.gd`: dev resources, asset-check room setup, and dev display controls.
- `scripts/ui/start_menu.gd`: portrait lobby first screen with profile/rank/currency, season card, visual side/bottom buttons, mode tab, character tab, and selected-character signal.
- `scripts/ui/match_ready.gd`: fake match-ready screen before the run starts.
- `scripts/ui/hud_state_builder.gd`: prepares the HUD update dictionary from current game state.
- `scripts/ui/hud.gd`: portrait mobile HUD, floating joystick, camera drag/tap input, context button, action panel, avatar row, dev panel, restart.

## Scene Structure

`Main.tscn`

```text
Game : Node2D, scripts/core/game_flow.gd
├── Runtime-created DormMap
├── Runtime-created PlayerController
├── Runtime-created Camera2D
├── Runtime-created EconomySystem
├── Runtime-created BuildUpgradeSystem
├── Runtime-created CombatSystem
├── Runtime-created GhostAI
├── Runtime-created HUD
├── Runtime-created StartMenu
└── Runtime-created MatchReady
```

The scene is intentionally thin. Most nodes are created by `game_flow.gd` so the first demo can be iterated quickly without hand-maintaining many tiny scene files.

## Current Game Flow

1. `_ready()` loads balance, creates runtime modules, and shows `StartMenu`.
2. Start menu enters `MatchReady`; pressing ready calls `start_run()`.
3. `start_run()` creates 12 rooms from `RoomLayoutBuilder` and 8 humans from `data/balance.json`.
4. Camera follows the player through a large dorm map during the 20-second countdown.
5. Player taps Enter Room to close the door and claim an irregular room.
6. AI humans move toward and occupy remaining rooms.
7. If the player does not choose in time, the game auto-assigns a room first.
8. Countdown ends and `GhostAI.start_hunt()` begins.
9. Each frame updates economy, AI choices, ghost movement, and combat.
10. Combat checks human win by ghost HP and ghost win by all humans dead.

## Extension Points

- New room layouts: change the cell lists in `scripts/map/room_layout_builder.gd` or move layout data into JSON later.
- New HUD display fields: add the state in `scripts/ui/hud_state_builder.gd`, then render it in `scripts/ui/hud.gd`.
- New tap/select behavior: update `scripts/interactions/world_interaction_handler.gd`.
- New player commands: update `scripts/systems/player_action_system.gd`.
- New AI room-selection behavior: update `scripts/actors/human_room_selection_ai.gd`.
- New AI build behavior: update `scripts/actors/human_build_ai.gd`.
- New movement/collision rules: update `scripts/map/map_navigation_rules.gd`.
- New dev-only controls: update `scripts/dev/dev_mode_controller.gd`.
- New start/match-ready flow: update `scripts/core/start_flow_controller.gd`.
- New lobby visual entries: update `scripts/ui/start_menu.gd`; only touch `start_flow_controller.gd` when an entry changes the actual start/match-ready flow.
- Smarter ghost target AI: replace `GhostAI.choose_target()`.
- New buildings: add data under `buildings` in `balance.json`, then add effects in `combat_system.gd`.
- Rank tuning: edit `data/rank_config.json`, then verify `rank_system.gd` still loads and saves the local profile.
- Rank art: update `assets/original/ui/rank_cards.png` as a 9-row x 5-column atlas; `start_menu.gd` and `hud.gd` both read this atlas.
- New ghost types: add ghost profiles to `balance.json`, then let `GhostAI` load a profile.
- New start/menu characters: add generated sheets under `assets/original/characters/`, then update `start_menu.gd`, `match_ready.gd`, and `player_controller.gd` together.

## Not In First Demo

- Real networking.
- Shop, gacha, ads, rankings, meta progression.
- Full polished art/animation.
- Multiple maps.
