# Spec Delta

## MODIFIED Requirements

### Requirement: Key bindings do not conflict
Traveler's Backpack SHALL stay on `B`, Xaero's Minimap new-waypoint binding SHALL be moved to `N` instead of its default `B`, Xaero's World Map SHALL stay on `M`, and Combat Roll SHALL stay on `R`. Iris's shader reload SHALL be unbound instead of its default `R`. Xaero's Minimap enlarge-map SHALL stay on `Z`, and Traveler's Backpack tool quick-swap SHALL be moved to the grave accent key instead of its default `Z`. These bindings SHALL survive the first launch of a fresh profile.

#### Scenario: Fresh profile keybinds
- **WHEN** a new player opens their backpack with `B`, opens the world map with `M`, adds a waypoint with `N`, and rolls with `R`
- **THEN** each key triggers only its assigned action with no conflict

#### Scenario: Roll does not reload shaders
- **WHEN** a player on a fresh profile presses `R` in the world
- **THEN** Combat Roll performs a roll and Iris does not reload shaders or post a shader-reload chat message

#### Scenario: Minimap enlarge while wearing a backpack
- **WHEN** a player on a fresh profile wears a Traveler's Backpack and holds `Z`, then presses the grave accent key
- **THEN** `Z` enlarges only Xaero's Minimap and does not open the backpack tool quick-swap, and the grave accent key opens the backpack tool quick-swap

#### Scenario: Binding written back
- **WHEN** a fresh profile has been played and closed
- **THEN** its `options.txt` still binds Xaero's Minimap new waypoint to `N` and Traveler's Backpack tool quick-swap to the grave accent key, and leaves Iris's shader reload unbound

### Requirement: Game troubleshooting
The play guide SHALL tell players what to do when the game crashes while loading, when the frame rate is low (including when shaders are enabled via Iris), when spells or RPG abilities do not cast, and when a key still triggers two actions after a pack update.

#### Scenario: Low frame rate
- **WHEN** a player's frame rate is low with the pack's defaults
- **THEN** the play guide tells them to disable Iris shaders if enabled, and lower the render distance to 8 and the simulation distance to 5

#### Scenario: Crash while loading
- **WHEN** the game crashes while loading
- **THEN** the play guide tells the player to verify Java 21, set maximum memory to the recommended 6 GB, and update their graphics driver

#### Scenario: Key conflict after an update
- **WHEN** a key still triggers two actions after a player updates the pack
- **THEN** the play guide tells them to compare their bindings under Options → Controls → Key Binds with the key table, and that Modrinth App's game settings sync can bring back old bindings, so they turn the sync off for the profile or rebind by hand
