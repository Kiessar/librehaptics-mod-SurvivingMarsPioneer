# Surviving Mars: Pioneer EventTap (clean-room LibreHaptics haptics)

Clean-room **0.1.0-beta** haptics mod for **Surviving Mars: Pioneer** (Steam appid 3558730, Unity Mono).
Generated with EventForge from the game's own decompiled code (`dump.cs` -> extracted events -> hook
selection -> generated BepInEx plugin); 8 hooks, 8 LHFX rules,
8 effect tags, original first-pass mapping (no vendor code or assets).

Speaks the **LibreHaptics LH Native ABI** (64-byte `LH_EventPacket` over UDP 127.0.0.1:19800
+ Windows SHM ring; `SendSetActiveGame("pc-SurvivingMarsPioneer")`); the release asset is the `LhNative` variant.
The LibreHaptics Player forwards the packets to the vest/haptics device.

## Install

- **LibreHaptics Player (MODS tab, catalogue):** install the release asset; it drops `SurvivingMarsPioneerEventTap.dll` into
  `BepInEx/plugins`.
- **Manual:** copy `SurvivingMarsPioneerEventTap.dll ` from the release zip into `<game>/BepInEx/plugins/`.
- **Requires** BepInEx 5.4.x x64 (Mono) installed in the game folder (the zip carries only the plugin DLL).

Config: `BepInEx/config/dev.chris.eventforge.survivingmarspioneer.cfg` (transport host/port/ActiveGame, capture). Runtime mapping override:
`<game>/BepInEx/config/EventForge/SurvivingMarsPioneerEventTap/mapping.json` (hot reload, no rebuild;
the same JSON is embedded in the DLL as `src/DefaultMapping.g.cs`).

## Effect tags (LHFX `metadata.id`, `.lhfxpack` override keys)

| effect tag | hooks (game events) | bus | intensity | fill/position | decay ms |
|---|---|---|---|---|---|
| `SMarsPioneerPlayerDamage` | `Entities.Player.Components.HealthComponent.TakeDamage` | CRITICAL_IMPACT | `0.75` | `front` | 220 |
| `SMarsPioneerDamageCue` | `Audio.SoundModels.Player.ProtagonistPlayerSoundModel.OnDamageTaken` | CRITICAL_IMPACT | `0.55` | `front` | 180 |
| `SMarsPioneerDeath` | `Entities.Player.PlayerModelBase.Kill` | PLAYER_VITALS | `0.60` | `both` | 700 |
| `SMarsPioneerEntityDamage` | `Entities.Components.EntityHealthComponent.TakeDamage` | CRITICAL_IMPACT | `0.45` | `front` | 180 |
| `SMarsPioneerDroneExplode` | `Entities.Drones.AutoDroneView.Explode` | ENVIRONMENT | `0.50` | `both` | 300 |
| `SMarsPioneerEnterRover` | `Entities.Vehicles.MiniRover.MiniRoverExteriorControl.EnterVehicle` | UI_FEEDBACK | `0.20` | `front` | 150 |
| `SMarsPioneerExitRover` | `Entities.Player.ProtagonistPlayerModel.ExitVehicle` | UI_FEEDBACK | `0.15` | `front` | 120 |
| `SMarsPioneerExtractorHit` | `Audio.SoundModels.Player.ExtractorSoundModel.OnHasHit` | UI_FEEDBACK | `0.25` | `front` | 140 |

## Mapping

`mapping.json` is the source of truth; table in `docs/MAPPING.md`, tuning state and open items in
`docs/TUNING.md`. Check offline:

    python -m lhmodengine validate mapping.json
    python -m lhmodengine dispatch mapping.json <Event> k=v --dry-run

## Build

    export EVENTFORGE_GAME_DIR="<game install dir>"
    ./scripts/build_release.sh 0.1.0-beta        # builds src/ (LhNative) -> dist/SurvivingMarsPioneerEventTap-0.1.0-beta.zip

`src/` is the generated plugin project (Plugin.cs, Defs.g.cs, Patches.g.cs, Runtime/); the mapping is
embedded with `python -m eventforge gen ... --default-mapping mapping.json`.

## Status

`0.1.0-beta`: built and installed offline, **playtest pending** (first in-game run = capture + tune).
`dev/` holds the extracted event list (`events.json`) and the extraction report.
