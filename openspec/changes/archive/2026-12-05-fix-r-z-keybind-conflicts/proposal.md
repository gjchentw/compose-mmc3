# Proposal

## Why

A local client test of the pack (portablemc, 2026-12-05) found two in-world key conflicts that the pack's `options.txt` does not resolve:

- **`R`**: Combat Roll's roll and Iris's shader reload (`iris.keybind.reload`) both default to `R`. Every roll also reloads the shader pipeline; the client log recorded five "shaders reloaded" chat messages in one short session.
- **`Z`**: Xaero's Minimap enlarge-map (`gui.xaero_enlarge_map`) and Traveler's Backpack tool quick-swap (`key.travelersbackpack.cycle_tool`) both default to `Z`. They collide while a backpack is worn.

A bytecode scan of all 50 mods (and their nested jars) found no other default binding on `R` or `Z`. The current requirement "Key bindings do not conflict" covers only the `B` conflict, so these two shipped unnoticed.

## What Changes

- `pack/options.txt` gains two lines: Iris's shader reload is unbound (`key_iris.keybind.reload:key.keyboard.unknown`), and Traveler's Backpack tool quick-swap moves to the grave accent key (`key_key.travelersbackpack.cycle_tool:key.keyboard.grave.accent`).
- Combat Roll stays on `R` and Xaero's Minimap enlarge-map stays on `Z`, both at their mod defaults; they are not written into `options.txt`.
- The play guide (English and Traditional Chinese) adds `Z` and `` ` `` to its key table. Its key-conflict troubleshooting step tells players to check the new bindings after an update and warns that Modrinth App's "Sync game settings" can carry old bindings back.
- The acceptance checklist's "Fresh profile defaults & keybinds" item checks that `R` rolls without reloading shaders, `Z` enlarges the minimap while a backpack is worn, and `` ` `` opens the backpack tool quick-swap.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

- `game-requirements`: "Key bindings do not conflict" adds Iris's shader reload (unbound), Traveler's Backpack tool quick-swap (moved to `` ` ``), and Xaero's Minimap enlarge-map (stays on `Z`). "Game troubleshooting" adds what to do when a key conflict remains after updating the pack.

## Impact

- **Pack**: `pack/options.txt` changes, so the exported `.mrpack` and its version change on the next publish. The mod set, mod versions, sides and the server are unchanged.
- **Players**: both supported launchers replace the whole `options.txt` with the pack's copy on install and on an in-place update (Modrinth App v0.24.0 and Prism Launcher 12.0.0, from their source code). New and updating players therefore receive the new bindings. Modrinth App's "Sync game settings" may write a player's previously synced key bindings over them.
- **Docs**: `docs/play-guide.md`, `docs/play-guide.zh-TW.md`, `docs/acceptance-checklist.md`.
- **Scripts and CI**: none. `scripts/pack-inspect.py` already requires the exported `options.txt` to equal the committed one.

## Out of Scope

- EMI's `R` (view recipes) is not changed. It works only inside GUI screens while hovering an item, and vanilla key bindings receive no presses while a screen is open, so it does not collide with Combat Roll. The pack keeps `options.txt` as its only client settings file, and no `emi.css` is shipped.
- Updates replacing a player's whole `options.txt` and resetting their other settings is existing launcher behavior. It is recorded as a risk in `design.md` and left for a separate change.
- Pinning bindings that are already at their mod defaults (Combat Roll `R`, Xaero enlarge-map `Z`) in `options.txt`.
- Any change to the mod set, mod versions, the server, the stack, `mrpack-distribution`, `compose-services`, or `public-server-info`.
- An automated keybind-conflict check. Conflicts come from defaults compiled into the mods, which the pack does not see. L5 acceptance covers them.
