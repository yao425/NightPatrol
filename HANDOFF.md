# Nightmare Dorm Handoff

Last updated: 2026-06-14

## Project Goal

Portrait mobile 2D single-player fake-multiplayer dorm-defense demo inspired by the core loop of `猛鬼宿舍 / 躺平發育`, without copying names or art.

Core loop:

- Player and AI humans move freely before sleeping.
- Humans choose rooms, close doors, sleep on beds, and gain coins.
- Player taps bed / door / build cells to upgrade or build.
- Ghost hunts humans, attacks doors, enters breached rooms, and kills humans.
- Turrets shoot the ghost with projectile visuals.
- Humans win when ghost HP reaches 0. Ghost wins when all humans die.

## Current Playable State

- Godot 4.6 portrait mobile project, logical viewport `540x960`; this is the design coordinate space, not the phone's physical 1080x1920 pixels.
- Main scene is `scenes/Main.tscn`, project name is `噩夢旅舍 試玩版`.
- First screen is a custom start menu with mode and character tabs.
- Start menu leads into a fake match-ready screen; pressing ready starts the actual run.
- Current balance data has 12 rooms, 8 humans, 1 ghost, and a 20-second room-selection countdown.
- Player controls Human 0 unless a start-menu character skin is selected.
- The other 7 humans select rooms by simple AI. AI humans now walk to the room door, occupy/close the room, then path inside to the bed before sleeping.
- Player can pan/drag the map and use a floating joystick during room selection.
- After entry/sleeping, the player can upgrade bed/door and build or upgrade base buildings, black-tech buildings, and high-tech buildings. The bottom-right repair shortcut is separate from the repairer building.
- Beds produce coins. Consoles produce energy on humans. Base building costs still use coins, while black-tech and high-tech buildings use energy.
- Ghost targets living humans, attacks doors, enters breached/open rooms, retreats to spawn under low HP, heals at spawn, and auto-upgrades over time.
- Turret projectiles are visualized in `DormMap` with per-level projectile sprites; turret damage is resolved in `CombatSystem`.

## Important Files

- `project.godot`: Godot 4.6 settings, portrait logical viewport, handheld portrait orientation, main scene.
- `scenes/Main.tscn`: thin entry scene with one `Game` node.
- `data/balance.json`: room/human counts, dev flags, countdown, economy, bed/door/building/ghost tuning.
- `data/rank_config.json`: win/loss-only rank thresholds, promotion points, loss penalties, and drop rules.
- `scripts/core/game_flow.gd`: main orchestrator; creates modules, owns run state, frame updates, and win/loss checks.
- `scripts/core/start_flow_controller.gd`: coordinates start menu, fake match-ready screen, selected character, and run start visibility.
- `scripts/map/room_layout_builder.gd`: builds static room definitions, full-cell wall cells, bed cells, door/entry/approach cells, and default build cells.
- `scripts/map/map_navigation_rules.gd`: owns grid/cell passability, corridor checks, door passability, and room lookup queries.
- `scripts/interactions/world_interaction_handler.gd`: interprets world taps as sleep request or bed/door/build-slot selection.
- `scripts/ui/start_menu.gd`: first screen, mode tab, character tab, selected-character signal.
- `scripts/ui/match_ready.gd`: fake matchmaking / ready screen before gameplay starts.
- `scripts/ui/hud.gd`: in-game mobile HUD, joystick, map tap/drag routing, bottom action panel, avatar row, dev panel.
- `scripts/ui/hud_state_builder.gd`: converts game state into the dictionary consumed by `HUD.update_state()`.
- `scripts/map/dorm_map.gd`: map rendering, full-cell wall drawing, doors, build cells, sleeping humans, roaming humans, coin popups, projectiles.
- `scripts/rooms/room_state.gd`: room data, floor/wall/build/door cells, door/bed levels, building state, income/repair/freeze stats.
- `scripts/actors/human_agent.gd`: human/player data, coins, energy, room assignment, pathing state, sleeping/life state.
- `scripts/actors/human_room_selection_ai.gd`: countdown-phase AI room target/path selection, room entry, and AI walk-to-bed behavior.
- `scripts/actors/human_build_ai.gd`: sleeping AI upgrade/build decision loop.
- `scripts/actors/player_controller.gd`: visible player avatar, selected character skin, movement, facing rows, sleeping sprite.
- `scripts/actors/ghost_ai.gd`: ghost movement, target choice, pathing, door approach, room entry, retreat/heal, scaling, attack visuals.
- `scripts/systems/economy_system.gd`: income tick for bed coins and console energy.
- `scripts/systems/build_upgrade_system.gd`: upgrade/build costs, button labels, spend rules, risk text.
- `scripts/systems/player_action_system.gd`: executes player close-door, sleep, upgrade, build, and repair shortcut commands.
- `scripts/systems/rank_system.gd`: persistent local ranked progression based only on win/loss results.
- `scripts/systems/combat_system.gd`: door damage cadence, turret damage, repair, freeze slowdown, ghost kill handoff.
- `scripts/systems/audio_manager.gd`: runtime BGM/SFX loader. User WAVs from `C:\Users\user\Desktop\噩夢驚襲資源庫` are copied into `assets/original/audio/` using clean English aliases, with third-party fallback sounds still available.
- `scripts/dev/dev_mode_controller.gd`: dev mode resources, asset-check room setup, and dev-only bed/door/building display controls.
- `tools/process_user_character_assets.py`: crops/generated player and human sprites from source character sheets.
- `tools/build_vendor_demo_assets.py`: rebuilds vendor/generated demo assets in `assets/original/`.
- `docs/asset_credits.md`: third-party asset source/license notes. Read before publishing or redistributing.
- `assets/original/ui/rank_cards.png`: Godot-facing 9-row x 5-column rank card atlas used by the start menu and result panel.
- `source_assets/processed/rank_cards/`: preserved source pages for the rank card atlas.

## Runtime Shape

`scenes/Main.tscn`

```text
Game : Node2D, scripts/core/game_flow.gd
```

`game_flow.gd` creates the rest at runtime:

```text
DormMap
PlayerController
Camera2D
EconomySystem
BuildUpgradeSystem
CombatSystem
RankSystem
GhostAI
HUD
StartMenu
MatchReady
```

Non-node helpers created by `game_flow.gd`:

```text
RoomLayoutBuilder
HudStateBuilder
WorldInteractionHandler
PlayerActionSystem
HumanRoomSelectionAI
HumanBuildAI
MapNavigationRules
DevModeController
StartFlowController
```

Keep this scene thin unless there is a clear reason to move authored UI or map pieces into separate scenes.

## Current Run Flow

1. `_ready()` loads `data/balance.json`, creates modules, and shows `StartMenu`.
2. `StartMenu.start_requested` shows `MatchReady`.
3. `MatchReady.ready_finished` calls `start_run()`.
4. `start_run()` resets balance/dev flags, creates room definitions through `RoomLayoutBuilder`, creates room/human state, applies selected character, and starts countdown.
5. During countdown, player and AI humans move toward rooms. Player can enter an empty room manually.
6. If the player does not choose before countdown ends, the run auto-assigns an open room.
7. AI humans occupy remaining rooms, close their doors, walk inside to the bed, then switch to sleeping state.
8. Ghost hunt starts, economy/combat/AI update every frame.
9. Human win: ghost HP reaches 0. Ghost win: all humans die.

## Map / Door / Wall State

The map has already moved toward a cell-based room model:

- `room.floor_cells`: walkable interior cells.
- `room.wall_cells`: generated full-cell wall cells around room floors.
- `room.door_cell`: full grid cell used for door drawing and passability.
- `room.entry_cell`: interior cell adjacent to the door.
- `room.door_approach_cell`: corridor-side attack/approach cell.
- `room.build_cells`: buildable interior cells, excluding bed and door-blocking cells.

Rendering in `dorm_map.gd` already draws wall cells with `assets/original/tiles/wall_tile.png`, and doors use `assets/original/doors/door_levels.png`.

Room layout is still static, but rooms were recently made smaller and less uniform. `RoomLayoutBuilder.create_room_layout()` now mixes smaller rectangles, L/convex rooms, concave/U-like rooms, and E-like rooms. This is not procedural random generation yet.

Remaining caution: visuals, collision, ghost pathing, and interaction rules are tightly coupled. Do not make partial door/wall changes in only one layer. If a door or wall bug appears, inspect the screenshot/video first, then update these together:

- `RoomLayoutBuilder.create_room_layout()`
- `RoomLayoutBuilder._make_room()`
- `RoomLayoutBuilder._wall_cells_for_room()`
- `RoomLayoutBuilder._build_cells_for_room()`
- `MapNavigationRules.can_move_between_cells()`
- `MapNavigationRules.is_cell_walkable()`
- `MapNavigationRules.room_for_cell()`
- `MapNavigationRules.room_for_wall_cell()`
- `MapNavigationRules.room_for_door_cell()`
- `DormMap._draw_room()`
- `GhostAI._build_path()` and `_is_path_cell_walkable()`

## Balance / Dev Flags

Edit first-pass tuning in `data/balance.json`. This file is now valid UTF-8 JSON; keep it parseable after future tuning edits.

Current notable keys:

- `room_count`: 12
- `human_count`: 8
- `dev_mode`: false
- `asset_check_mode`: false
- `countdown_seconds`: 20
- `ghost_auto_upgrade_seconds`: 30
- `buildings`: `turret`, `repairer`, `freeze`, `console`
- LV1-LV5 turret ranges were increased to 4/5/6/7/8 cells. LV6-LV10 remain 7/8/9/10/11 cells.

Dev support exists in code:

- Toggle dev mode through the HUD dev button or `D` input path in `game_flow.gd`.
- Dev mode grants high resources and exposes bed/door/building level controls.
- `asset_check_mode` creates a controlled room view for visual checking, but it is off by default.

## Generated Character Assets

Current character sprite layout:

- `player_sheet.png`: 4 columns x 4 rows, 96x96 per frame.
- `human_sheet.png`: 8 humans, each with 4 rows x 4 columns.
- Row order per character:
  - Row 0: front / down
  - Row 1: back / up
  - Row 2: left
  - Row 3: right

Additional selected-character sheets now exist under `assets/original/characters/`, including white-ribbon, chubby-boy, twin-tail, and silver-girl variants used by `start_menu.gd`, `match_ready.gd`, and `player_controller.gd`.

## Ghosts / Skills

Current ghost roster is selected randomly in the match-ready flow:

- `殭屍王`: jump-style movement, higher baseline durability.
- `鬼新娘`: floating movement, skills `怨念` and `哭聲干擾`.
- `花子`: floating/wet horror movement, skills `水氣侵蝕`, `潮濕故障`, and delayed `瞬間移動`.

Hanako teleport is no longer instant. The current sequence is:

1. Portal grows at the door-side origin.
2. Hanako shrinks/fades out.
3. Origin portal fades/shrinks.
4. Destination portal appears inside the room.
5. Hanako grows/fades in.
6. Destination portal closes.

The related state machine lives in `scripts/actors/ghost_ai.gd` using `hanako_teleport_*` variables. During the teleport animation, normal ghost behavior is paused so she does not continue attacking while disappearing.

## Current Visual Asset State

Active generated gameplay assets include:

- Doors: `assets/original/doors/door_levels.png`, rebuilt by `tools/build_square_doors.py`. Doors are drawn slightly larger than one grid cell with extra socket/shadow/lip rendering in `DormMap` for weight.
- Turret bases: `assets/original/props/turret_bases.png`, rebuilt by `tools/build_turret_bases.py`.
- Turret barrels: `assets/original/props/turret_barrels.png`, rebuilt by `tools/build_turret_barrels.py`.
- Turret preview sheet: `assets/original/props/turret_preview_levels.png`, rebuilt by `tools/build_turret_preview.py`. HUD turret previews use this sheet instead of the old `building_levels.png` turret row.
- Turret projectiles: `assets/original/fx/turret_projectiles.png`, rebuilt by `tools/build_turret_projectiles.py`.
- Repairer art: the user-provided toolbox repairer was cropped to transparent source files under `source_assets/processed/repairer_toolbox/`, then written into `assets/original/props/building_levels.png` repairer row. Current repairer is intentionally one level only, costs 400, permanently stays after build, and repairs doors for 2.5% of max HP per second whenever the door is below full HP.
- Repair wrench effect: the user-provided three-angle green wrench image was cropped into `source_assets/processed/repair_wrench/` and packed into `assets/original/ui/repair_button.png` as a 3-frame 96x96 sheet. The HUD shortcut uses frame 1 via `AtlasTexture`; `DormMap` uses all 3 frames as a translucent door overlay whenever `RoomState.repair_door()` actually restores HP.
- Bottom-right repair shortcut: do not route this through the `repairer` building. It uses `repair_shortcut` balance (`repair_percent_per_second` 5, `duration_seconds` 5, `cooldown_seconds` 60), starts a timed self-repair effect on the current door, and uses the first frame of `assets/original/ui/repair_button.png` instead of the toolbox repairer art. HUD draws it as a round button with a radial cooldown overlay.
- Top HUD: the old black translucent top panel has been replaced by a transparent floating layout. Coins and energy are shown at top-left as icon + value, player/AI avatar buttons sit below, the player avatar is marked with `你`, settings sits at the top-right, and the ghost appearance countdown is centered below the avatar row during the countdown phase.

Turret rendering is layered in `scripts/map/dorm_map.gd`: fixed base + rotating barrel + recoil/flash/glow/projectile. The projectile visual speed was slowed by increasing projectile travel duration.

Current bed art is still a flat 64x64 top-down sprite drawn in a smaller cell rect. The user feels it reads like a flattened sticker. Suggested next fix: add bed contact shadow/frame/highlight in `DormMap._draw_bed()` first, then eventually split bed art into frame/mattress/blanket layers for real depth.

Side walking animation note:

- The user means the walk cycle must show foot alternation, not only multiple side-view frames.
- Bad result: same foot forward on every stride, making the character slide.
- Desired result: frame 1 one foot forward, frame 2 passing pose, frame 3 other foot forward, frame 4 passing pose/body bob.
- If improving this again, generate or hand-edit complete full-body frames only, verify frame 1 and frame 3 have opposite leading feet before importing, then mirror full-body frames for the other direction.

Useful preview:

- `tmp/current_character_rows_after_side_fix.png`

Rebuild command:

```powershell
$env:PYTHONDONTWRITEBYTECODE='1'; python tools\process_user_character_assets.py; python tools\build_vendor_demo_assets.py
```

Then import in Godot:

```powershell
& 'C:\Users\user\Desktop\Godot\Godot_v4.6.3-stable_win64_console.exe' --headless --path . --editor --quit
```

## Build Pages / New Items

- Build panel pages are now `基礎`, `投資`, `黑科技`, `高科技`, and `夢魘商店`.
- `投資` and `夢魘商店` are placeholders with no build items yet.
- `基礎` contains `砲台`, `維修器`, and `遊戲機`.
- `黑科技` contains `瞭望台`, `加速器`, `反鬼圈`, `鉔鬼台`, `分彈器`, `捕鬼器`, and `防護罩`; these use energy costs and their effects are wired in `RoomState` plus `CombatSystem`.
- `高科技` contains `鎮鬼器`, `反鬼刺`, `冰箱`, and `提款機`; these use energy costs. Current tuning: 鎮鬼器 64 energy, 30% skill-control chance for 3 seconds; 反鬼刺 64 energy, 1% ghost max HP reflected per second while the door is attacked; 冰箱 250 energy, 20% ghost attack-speed slow; 提款機 100 energy, turret money steal based on turret DPS.
- High-tech source crops live under `source_assets/processed/hightech_items/`; their 64x64 frames are packed into row 5 of `assets/original/props/building_levels.png`.
- The latest top-down black-tech crops live under `source_assets/processed/blacktech_topdown_items/`; their 64x64 frames are packed into row 4 of `assets/original/props/building_levels.png`.
- `捕鬼器` catches a retreating ghost for 2 seconds. `防護罩` triggers when door HP falls below 30%, blocks door damage for 3 seconds, and draws a blue door shield effect. Shield re-arms after the door recovers above 45% HP.
- `鉔鬼台` and `防護罩` now have 180 second room-local cooldowns. Door break shards are keyed by `door_breached_msec` even if a repairer restores HP in the same moment, so the break effect is not swallowed by simultaneous repair.
- Build/upgrade cost UI was adjusted in `scripts/ui/hud.gd`: build rows use a shared translucent row background around the preview, button text, and cost; build costs render with coin/energy icons plus `X amount`; bed/door upgrade buttons use the coin icon and `X amount` format.
- Current small UI fixes: occupied build cells no longer draw the green `+` hint; build tabs stay clickable even for placeholder pages such as `夢魘商店`; `鉔鬼台` effect text uses normal percent display; repairer display name is shortened to `維修器`.
- Mobile build-panel interaction: build tabs are sized to keep all five tabs inside the action panel, and the build list now supports touch/mouse drag scrolling by manually adjusting the `ScrollContainer` vertical scroll. If a newly added PNG is preloaded, run Godot `--import` once so the matching `.png.import` exists before headless validation.
- Ghost skill notices in `scripts/actors/ghost_ai.gd` were normalized to readable Chinese such as `鬼施放技能:怨念`, and the ghost portal label now reads `鬼門`. The HUD action panel keeps its pop-in tween and now also shrinks/fades out through `_play_action_panel_hide()` when selection is cleared by tapping blank space.
- Door/bed upgrade buttons cap the coin icon width to match the build-panel cost format. `鎮鬼器` and `提款機` no longer use circular glow rings; they use small pulse/slot glows in `DormMap`. Room items that previously scanned all rooms (`鎮鬼器`, `捕鬼器`, `鉔鬼台`) now require the ghost to be targeting, inside, or near the builder room before triggering.
- Crash fix: Godot `Button` does not support `icon_max_width`; upgrade buttons now use a cached 24x24 `ImageTexture` generated from `COIN_TEXTURE` via `_make_small_coin_texture()` instead.
- Upgrade action panels now center the single bed/door upgrade button vertically against the preview image by setting `action_buttons_box` to a fixed 112px height and `ALIGNMENT_CENTER` for non-build panels; build panels still use top alignment for scrollable item lists.
- Corridor floor art: user-provided wood floor source is preserved at `source_assets/processed/corridor_floor/corridor_floor_source.png`; active Godot atlas is `assets/original/tiles/corridor_floor.png` with four 64x64 variants. `DormMap` preloads this as `CORRIDOR_FLOOR_TEXTURE` and `_draw_hall_cell()` chooses a deterministic variant per corridor/door cell. The atlas variants now share softened edges, and corridor cell borders are not drawn on top of the wood floor because they read as bad crop/grid lines.
- Built build cells now show a separate `拆除` button. Demolish refunds half the build cost for level 1 buildings; for upgraded buildings it refunds half of the current level's relevant upgrade step cost, using the same currency as the building.
- Non-turret buildings with obvious glow now get a subtle in-map pulse/arc glow in `DormMap` so they read less like flat stickers.

## Asset / License Notes

Read `docs/asset_credits.md` before publishing, recording a public demo, or moving third-party assets.

Important publication note:

- `Pixel Door Animation` by Joao9396 is Creative Commons Attribution 4.0 and needs visible credit.
- Several itch.io assets allow use but should not be redistributed as raw asset packs.
- `assets/original/` is the Godot-facing output folder. Prefer changing generation tools and preserving output paths over manually moving active resources.

## Known Recent Fixes / State

- `game_flow.gd` was reduced to orchestration: world interaction, player actions, countdown room-selection AI, build AI, map navigation rules, dev tools, and start flow now live in dedicated helper scripts.
- HUD state dictionary construction was split out of `game_flow.gd` into `scripts/ui/hud_state_builder.gd`; keep display-only HUD payload changes there.
- Room layout generation was split out of `game_flow.gd` into `scripts/map/room_layout_builder.gd`; keep future static room geometry edits there.
- Bed levels no longer shrink as level increases.
- Ghost no longer appears to lock HP while retreating; turret DPS can apply from alive occupied rooms when the ghost is in range.
- Ghost level display is centralized through `ghost.get_display_level()`.
- Front, back, and side character walking frames come from generated sprite sheets.
- Start menu, fake match-ready flow, selectable player character visuals, full-cell wall tiles, repair shortcut, and action preview panel are present in the current code.
- Mobile sizing pass: `project.godot` locks handheld portrait orientation. `scripts/ui/hud.gd` and `scripts/ui/start_menu.gd` now keep `540x960` as a logical design size but recalculate key control positions from viewport size plus safe-area padding.
- AI humans no longer instantly sleep after reaching a door. `HumanRoomSelectionAI` now makes them close/occupy the room, path to the bed cell, then call `put_human_on_bed()`.
- AI room selection avoids rooms currently containing the unslept player, so an AI should not lock the player inside the same room before the player chooses/sleeps.
- Countdown now runs `EconomySystem.tick()`, so coins begin after a human lies down instead of waiting for the ghost hunt phase.
- `data/balance.json` was rewritten as valid UTF-8 JSON after earlier mojibake/quote corruption. Be careful not to reintroduce malformed strings.
- Turrets use layered base/barrel sprites in the map and a generated combined preview sheet in HUD. LV1-LV5 ranges are stronger than the original early tuning.
- Repairer tuning: the build-panel repairer is a one-level permanent building, costs 400, and repairs the door for 2.5% of max HP per second whenever the door is below full HP. Keep the bottom-right repair shortcut separate.
- Ranked progression now uses `data/rank_config.json` plus `scripts/systems/rank_system.gd`. It only counts ranked-mode, non-dev wins/losses, persists to `user://rank_profile.json`, appears on the start menu, and appends rank changes to the result panel.
- Rank difficulty now adds a cumulative `rank_score` to rank summaries. Ranked mode applies ghost scaling before `ghost.reset_ghost()`, while classic mode passes 0 rank score and stays the simple baseline: HP multiplier `1 + rank_score / 1000`, attack multiplier `1 + rank_score / 1800`, and skill-strength multiplier `1 + rank_score / 2500`. Dev and asset-check runs also pass 0 rank score. Skill scaling currently affects clear numeric ghost effects in `ghost_ai.gd` such as Bride timers/debuff, Hanako erosion/fault duration, Jintong clone strength, Yunv revive/invincible/paper-blade, and Long Tongue bind duration; cooldowns are intentionally not reduced yet.
- Rank badge/nameplate art from the three provided sheets was normalized into `assets/original/ui/rank_cards.png` with one row per major rank: 驚醒者, 守夜生, 鎮門人, 符火師, 夜巡使, 鎮煞師, 陰司判官, 無常行者, highest rank. Columns are V, IV, III, II, I. A quick preview lives at `tmp/rank_cards_preview.png`.
- `scripts/ui/start_menu.gd` now uses the provided lobby UI cutups as texture art plus transparent hotspot buttons. Generated art lives in `assets/original/ui/lobby_*.png`, with preserved transparent/source crops in `source_assets/processed/lobby_ui/`. The baked currency typo in the profile panel is covered and the live label writes `噩夢幣`; the profile name is also covered so no player-title text appears there. Only the red start title, mode/character tabs, and the two visible mode cards have hotspots. The left task/check-in buttons are hidden, the bottom shop uses the no-red-dot texture, and the right-side activity button is removed so announcement/settings sit horizontally at top-right. The first mode card selects `classic`, the second uses the ranked art now stored in `assets/original/ui/lobby_mode_duo.png` and selects `ranked`; mode cards keep their source aspect ratio and do not start matchmaking by themselves. Character tab disables mode-card hotspots so character-card selection is not blocked.
- The lobby profile panel asset has been cleaned in-place at `assets/original/ui/lobby_profile_panel.png`: it keeps the outer frame and heroine photo frame, but the rest of the card is pure black so runtime rank/currency overlays sit on a clean surface. The original pre-clean panel is preserved at `source_assets/processed/lobby_ui/lobby_profile_panel_original_before_clean.png`.
- `scripts/ui/match_ready.gd` now simulates matchmaking: the ghost card is hidden at first, then appears after a delay; the ghost display name is above the portrait, while the old name slot shows a fake player ID from `data/ai_player_names.json` instead of a numeric ID. The ghost also gets a delayed `已準備` state. AI member cards reveal with staggered timing and get their own delayed `已準備` state. Pressing ready marks only the player ready and waits until the ghost plus every AI is ready before emitting `ready_finished`.
- Result screens now use the user-provided full-page win/loss mockups loaded at runtime from `assets/original/ui/result_rank_win.png` and `assets/original/ui/result_rank_lose.png`, with source copies preserved under `source_assets/processed/lobby_ui/`. HUD overlays the value boxes, current-to-next rank badge/nameplate pair, progress, mode label (`classic` shows normal mode and does not add/subtract rank score), and transparent hotspots for `再來一局` and `返回主畫面`. The bottom rank delta text is intentionally hidden; rank-point change remains in the stat row. The left bottom badge/nameplate uses the post-match rank so promotions update immediately. `再來一局` routes back through the match-ready flow instead of calling `start_run()` directly. The result coin row now displays fixed nightmare-coin rewards from `game_flow.gd` (`120` win / `30` loss), not in-run bed coins.
- Result rank layout can be adjusted live with F2 while a result screen is visible. F2 toggles edit mode; drag the left/right badges, left/right nameplates, or progress bar; positions are stored in `user://result_layout_overrides.json` as design-space coordinates. The default result rank title/delta/progress text overlays are hidden so the progress bar area stays clean.
- Runtime audio is centralized in `scripts/systems/audio_manager.gd`. The current user WAVs live in `assets/original/audio/` as `main_menu_bgm.wav`, `gameplay_bgm.wav`, `ui_click.wav`, `door_upgrade.wav`, `build_upgrade.wav`, `ghost_spawn_upgrade.wav`, `ghost_attack_door.wav`, `prop_destroy.wav`, and `turret_fire.wav`. BGM defaults to 50% volume; SFX stays enabled at full volume. `StartMenu` and `HUD` settings panels both emit audio settings into `GameFlow`, which forwards them to `AudioManager`. `GameFlow` switches main-menu/gameplay BGM and triggers UI/action SFX; `CombatSystem` emits SFX for turret fire and ghost door attacks; `GhostAI.upgraded` triggers `ghost_upgrade`, which intentionally uses the same `ghost_spawn_upgrade.wav` as ghost appearance.
- The bottom collection button on the lobby now opens a full-screen collection overlay. Dream-ghost list/detail assets live under `assets/original/ui/collection_list.png`, `collection_detail.png`, and `collection_ghost_*.png`; the human list is `collection_human_list.png`. Source copies are preserved in `source_assets/processed/lobby_ui/`. It uses transparent hotzones for back, human/ghost tabs, list rows, detail previous/next, and return-to-list. The runtime typo-cover overlays for the baked `夢魔` text are disabled by request instead of stacking replacement text; human rows now open a runtime human detail panel.
- Lobby profile overrides now cover the cutup's baked coin/rank art: coin uses `assets/original/ui/coin.png`, while rank art uses dedicated lobby atlases. The right-side language button was removed; only announcement, activity, and settings remain.
- Lobby rank art is split into dedicated atlases: `assets/original/ui/rank_badges_atlas.png` for badges and `assets/original/ui/rank_nameplates_atlas.png` for nameplates. Both atlases were rebuilt from the clean user-provided badge/nameplate sheets preserved under `source_assets/processed/rank_cards/`, so do not return to slicing lobby rank art from the full `rank_cards.png` sheet.
- The lobby season card/carousel dots are currently removed. The left task button uses the no-red-dot version of `lobby_task_button.png`, and the currency block is fully covered before drawing the live coin/name/value to avoid duplicated baked text.

## Verification

Open in Godot 4.6 and press Run, or use the local console executable:

```powershell
& 'C:\Users\user\Desktop\Godot\Godot_v4.6.3-stable_win64_console.exe' --headless --path . --quit
```

For mobile layout checks, also run at least:

```powershell
& 'C:\Users\user\Desktop\Godot\Godot_v4.6.3-stable_win64_console.exe' --headless --resolution 540x960 --path . --quit
& 'C:\Users\user\Desktop\Godot\Godot_v4.6.3-stable_win64_console.exe' --headless --resolution 1080x1920 --path . --quit
& 'C:\Users\user\Desktop\Godot\Godot_v4.6.3-stable_win64_console.exe' --headless --resolution 360x800 --path . --quit
```

Known non-fatal shutdown warnings during short headless runs:

- RID allocations leaked at exit
- ObjectDB instances leaked at exit

Treat these as reportable but non-fatal unless a real script/runtime error appears before shutdown.

## Git / Workspace State

At the time of this handoff, `git status --short` reports the project contents as untracked. Do not assume there is a clean baseline commit.

Before large work:

1. Run `git status --short`.
2. Confirm whether the user wants a commit or a docs-only/code-only change.
3. Avoid moving generated or Godot-referenced assets unless the references are updated and verified.

## Next Good Tasks

- Finish door/wall visual and collision coherence if the user reports a specific map screenshot/video problem.
- Improve bed depth: short-term add shadow/frame/highlight in `DormMap._draw_bed()`, long-term split bed art into layers.
- If the user asks for random maps, use the current static shape cells as templates first rather than jumping directly to fully procedural generation.
- Do a balance pass after observing a full run: ghost HP/attack, turret scaling, bed income, repair/freeze value.
- Decide whether energy from consoles should gate a new action, be removed for now, or become a second currency in HUD.
- Split some runtime-created UI into scenes only if iteration becomes painful.
- Add a small automated smoke scene/script if this project starts receiving frequent gameplay edits.

## User Preferences / Cautions

- If a visual/gameplay issue is unclear, inspect the provided image/video/file first and ask before editing.
- Do not repeatedly guess on map, door, collision, or interaction problems.
- Avoid half-fixes that make visuals and collision disagree.
- Keep UI Chinese.
- Do not add network, gacha, ads, ranking, shop, or meta-progression systems yet.
- Prefer playable core loop over polish, but visual logic must be coherent.
