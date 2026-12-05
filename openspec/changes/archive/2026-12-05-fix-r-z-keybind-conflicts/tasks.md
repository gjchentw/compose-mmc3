# Tasks

## 1. Acceptance Check First (RED)

- [x] 1.1 Extend the "Fresh profile defaults & keybinds" item in `docs/acceptance-checklist.md`:
  - `R` performs Combat Roll with no shader-reload chat message.
  - Holding `Z` while wearing a Traveler's Backpack enlarges only Xaero's Minimap and does not open the backpack tool quick-swap.
  - The grave accent key (left of `1`) opens the backpack tool quick-swap.

  Record in this task that the current pack fails the extended item: the 2026-12-05 portablemc session on a fresh profile logged five shader-reload chat messages from `R` presses. Confirm the item names every binding in the `game-requirements` "Key bindings do not conflict" delta. (verify: L1)
  - RED, recorded 2026-12-05: the current pack (`2026.11.26-7caddcd`) fails the extended item. A fresh portablemc profile logged `[CHAT]` shader-reload messages at 11:41:19, 11:41:20, 11:43:44 and twice at 11:43:45 from `R` presses. The bytecode scan of the pinned jars shows `iris.keybind.reload` defaulting to `R` and `key.travelersbackpack.cycle_tool` defaulting to `Z`. The pack's `options.txt` overrides neither; the tester's profile showed both rebound by hand after the session.
  - Coverage: the item names `B`, `N`, `M`, `R` (roll, no Iris shader reload), `Z` (Xaero enlarge only) and the grave accent key (tool quick-swap), which are all the bindings in the delta.

## 2. Pack Key Bindings (GREEN)

- [x] 2.1 Change the pack's key bindings:
  - Re-confirm from the pinned jars (Iris 1.8.14, Traveler's Backpack 10.1.40) that the binding ids `iris.keybind.reload` and `key.travelersbackpack.cycle_tool` exist and default to `R` and `Z`.
  - Add `key_iris.keybind.reload:key.keyboard.unknown` and `key_key.travelersbackpack.cycle_tool:key.keyboard.grave.accent` to `pack/options.txt`.

  Verify that `packwiz refresh` leaves `pack/` unchanged, that export and the exact 50-mod inspection pass (the exported `options.txt` equals the committed one), and that the publish dry-run passes. Then remove the locally exported `dist/`. (verify: L1, L2)

## 3. Player Documentation

- [x] 3.1 Update `docs/play-guide.md`:
  - Add two rows to the key table: `Z` (hold to enlarge the minimap, Xaero's Minimap) and the grave accent key (the key left of `1`; backpack tool quick-swap, moved from `Z` to avoid the minimap conflict).
  - Extend the troubleshooting step about key conflicts: after an update, compare Options → Controls → Key Binds with the key table. Modrinth App's game settings sync can bring back old bindings; turn the sync off for the profile or rebind by hand.

  Mirror both edits in `docs/play-guide.zh-TW.md`. Verify that every key in both tables and steps matches the `game-requirements` delta, and run `scripts/lint.sh`. (verify: L1)

## 4. Release Verification

- [x] 4.1 Export the pack and run L3 and L4 on the staging stack (`scripts/smoke.sh`, `scripts/persist-test.sh`, `scripts/restore-drill.sh` with `COMPOSE_FILE=compose.yaml:compose.staging.yaml`). Confirm a clean working tree afterwards, with no `dist/` or runtime data staged. (verify: L1, L2, L3, L4)
- [x] 4.2 On staging, at least two players run the full `docs/acceptance-checklist.md`, including the extended keybind item, with fresh profiles in both Modrinth App and Prism Launcher. (verify: L5, confirmed by human)
  - L5 passed, as the human confirmed on 2026-12-05. The run took place outside this session, and its details (players, launchers, staging host) were not recorded here.
  - Supporting pre-check, not a substitute for L5: a fresh portablemc profile with candidate pack `2026.12.05-18a1a24` joined the local staging stack. After the game was closed, its written-back `options.txt` bound Combat Roll to `R`, Xaero enlarge-map to `Z`, tool quick-swap to the grave accent key, backpack to `B`, new waypoint to `N` and world map to `M`, and left Iris shader reload unbound. No two bound keys collided, and the client log had no shader-reload chat message.

## Workflow follow-up

- Open the pull request with the verification outputs. The human merges, and CI publishes the new pack version.
- After the production deployment, rerun the gameplay acceptance items on production, as "Gameplay acceptance checklist" requires.
- After the human approves, archive `fix-r-z-keybind-conflicts` with `openspec archive fix-r-z-keybind-conflicts` in its own commit.
