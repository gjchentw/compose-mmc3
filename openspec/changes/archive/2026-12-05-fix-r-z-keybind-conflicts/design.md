# Design

## Context

See proposal.md (Why) for the two conflicts. These facts shape the approach:

- **Pack settings file.** The pack carries exactly one client settings file, `pack/options.txt`, and `scripts/pack-inspect.py` rejects any other override (`game-requirements` "Client defaults", `mrpack-distribution` inspection). The file is partial: Minecraft fills every missing option with its default and writes the full file back on save.
- **Where the defaults are compiled.** Mod key defaults live in each mod's bytecode, not in the pack. A scan of all 50 pinned mods and their nested jars found these defaults on `R` and `Z`:

  | Key | Binding id | Mod | Context |
  |---|---|---|---|
  | `R` | `keybinds.combat_roll.roll` | Combat Roll 2.0.6 | In the world |
  | `R` | `iris.keybind.reload` | Iris 1.8.14 | In the world |
  | `R` | EMI view-recipes, stored in `emi.css` | EMI 1.1.24 | GUI screens only, while hovering an item |
  | `Z` | `gui.xaero_enlarge_map` | Xaero's Minimap 26.6.0 | In the world |
  | `Z` | `key.travelersbackpack.cycle_tool` | Traveler's Backpack 10.1.40 | In the world, while a backpack is worn |

  Each in-world id was confirmed twice: `bipush 82`/`bipush 90` before the key-binding constructor, and the `key_<id>` line the game wrote into a fresh profile's `options.txt`.
- **Launchers.** Modrinth App v0.24.0 and Prism Launcher 12.0.0 copy the pack's `options.txt` over the instance's copy on first install and on in-place update (read from their source code, not run).
- **Server.** The server already skips `options.txt` (`MODRINTH_OVERRIDES_EXCLUSIONS` in `compose.yaml`), so nothing on the server side changes.

## Goals / Non-Goals

**Goals:**

- On a fresh profile, no two in-world actions share `R` or `Z`.
- Keep the change inside the existing mechanism: two added lines in `pack/options.txt`, plus the docs that describe them.

**Non-Goals:**

- Auditing keys other than `R` and `Z`. The scan covered every default binding, so that list is available to a later change, but only the reported conflicts are fixed here.
- Preserving players' own settings across pack updates (see Risks).

## Decisions

### D1. Unbind Iris's shader reload; Combat Roll keeps `R`

Combat Roll is a combat action. Its documentation, the play guide and the existing spec all teach `R`. Shader reload is a tool for people editing shader packs. Players who switch or apply shader packs do it in Iris's shader pack screen (`O`), which does not need the reload key.

Alternatives considered:

- **Move Iris reload to a free key such as `J`.** Rejected: it spends a free key on a feature almost no player of this pack needs. Anyone who wants it can bind it in Controls.
- **Move Combat Roll.** Rejected: it breaks the spec's "Combat Roll SHALL stay on `R`" and what players already know.

### D2. Traveler's Backpack tool quick-swap moves to the grave accent; Xaero's enlarge-map keeps `Z`

Both are convenience features, so the "combat keeps its default" rule from D1 does not decide this one. `Z` to enlarge the minimap is a long-standing Xaero default that many players already use. Tool quick-swap is a niche action that only works while a backpack is worn. The grave accent key is not used by any default binding of any mod, in the world or in any screen, and it matches the rebinding found in the tester's profile after the session that found the conflict.

Alternatives considered:

- **Move Xaero's enlarge-map to `J` and keep tool quick-swap on `Z`.** Rejected: it changes a widely known minimap habit to protect a rarely used action.
- **Leave it, since the conflict only exists while a backpack is worn.** Rejected: wearing a backpack is the normal state in this pack, which teaches it in the first minutes.

### D3. Fix through `options.txt` only; EMI's `R` is left alone

EMI's view-recipes binding is checked only inside GUI screens while an item is hovered, and vanilla key bindings receive no presses while a screen is open. So it cannot fire together with Combat Roll.

Alternative considered: **ship `config/emi.css` to rebind EMI.** Rejected: it fixes no real conflict, and it would require relaxing the one-settings-file rule in `game-requirements` and `mrpack-distribution` and in `pack-inspect.py`.

### D4. Write only bindings that differ from mod defaults

`options.txt` gains exactly the two changed bindings. Combat Roll `R` and Xaero enlarge-map `Z` are not written. This matches the existing file, which does not pin Combat Roll's `R` either.

Alternative considered: **pin every binding the spec names.** Rejected. Its only benefit is guarding against a mod changing its default in a future version, and any mod bump already reruns L5, whose checklist names these keys.

### D5. Verify by spec scenarios and L5, with no new script

The checklist item "Fresh profile defaults & keybinds" is extended first. It fails on the current pack (RED): `R` reloads shaders, and `Z` opens the tool quick-swap while a backpack is worn. The `options.txt` change then makes it pass (GREEN). L1/L2 already prove the exported `options.txt` equals the committed file.

Alternative considered: **a static conflict check against a table of mod defaults.** Rejected. The table would have to be extracted from bytecode on every mod bump, and it would drift silently between bumps.

## Risks / Trade-offs

- **[An update replaces the player's whole `options.txt`.]** Both launchers copy the pack's partial file over the instance's copy on in-place update, so every other setting returns to its default. This is existing behavior that this change does not make worse. The install guide already sends updates to a new profile. → Left for a separate change. Options to evaluate there: stop shipping `options.txt` and use a defaults-only mechanism.
- **[Modrinth App "Sync game settings" restores old bindings.]** The sync is on by default for new app installs and new instances, and the app adds mod key bindings it finds to the synced set. A player with sync on may get their old synced `R`/`Z` bindings written over the pack's (inferred from code, not observed). → The play-guide troubleshooting step tells them to turn the sync off for the profile or rebind by hand.
- **[The grave accent key differs by keyboard layout.]** Minecraft binds it by physical position, the key left of `1` on a US layout; other layouts print another character on that key. → The key table describes it as the key left of `1`.
- **[A future mod bump changes a default or a binding id.]** The pack would then carry a line for an id that no longer exists, or miss a new conflict. → Every mod bump reruns L5, and the checklist names `R`, `Z` and the grave accent key explicitly.
- **[Shader authors lose reload on `R`.]** → They can bind it in Controls. The play guide does not need to cover it.

## Migration Plan

1. Merge to `main`. CI publishes a new pack version, because `options.txt` changed.
2. Players install the update (a new profile, per the install guide) and receive the new bindings. The server reinstalls the same mod set, and `options.txt` stays excluded there.
3. Rollback: revert the commit on `main`. The next publish restores the previous `options.txt`, and players update again.
