# Surviving Mars: Pioneer EventTap — tuning state (0.1.0-beta)

## Status

- **Built and installed offline, not yet playtested.** No in-game capture exists yet, so every
  intensity/decay/cooldown number in `mapping.json` is a first-pass design value (own design, clean-room).
- First playtest run: start the LibreHaptics Player (LH Native, UDP 19800) and the game, play 2-3 min,
  then read `<game>/BepInEx/eventforge/*events.jsonl` / `BepInEx/LogOutput.log` to see which hooks fired.

## Target

- **Surviving Mars: Pioneer** Steam appid 3558730, `SurvivingMarsPioneer.exe`, folder `Surviving Mars Pioneer`, Unity Mono,
  BepInEx 5.4.x x64, `SurvivingMarsPioneerEventTap.dll`.
- Plugin guid `dev.chris.eventforge.surviving_mars_pioneer`, active game `pc-SurvivingMarsPioneer`, variant `LhNative`.
- 8 hooks / 8 rules / 8 effect tags.

## Hooks (from `src/generation.json`)

| event id | category | score |
|---|---|---|
| `Entities.Components.EntityHealthComponent.TakeDamage` | damage | 0.99 |
| `Entities.Player.Components.HealthComponent.TakeDamage` | damage | 0.99 |
| `Audio.SoundModels.Player.ProtagonistPlayerSoundModel.OnDamageTaken` | damage | 0.77 |
| `Entities.Drones.AutoDroneView.Explode` | impact | 0.75 |
| `Entities.Player.PlayerModelBase.Kill` | death | 0.7 |
| `Audio.SoundModels.Player.ExtractorSoundModel.OnHasHit` | damage | 0.69 |
| `Entities.Player.ProtagonistPlayerModel.ExitVehicle` | impact | 0.51 |
| `Entities.Vehicles.MiniRover.MiniRoverExteriorControl.EnterVehicle` | impact | 0.45 |

## Rebuild / re-tune

- Mapping only (no rebuild): edit `mapping.json` and copy it to
  `<game>/BepInEx/config/EventForge/SurvivingMarsPioneerEventTap/mapping.json` (hot reload).
- Ship a changed default mapping: embed it (`eventforge gen ... --default-mapping mapping.json` or update
  `src/DefaultMapping.g.cs` + `src/mapping.default.json`), then
  `EVENTFORGE_GAME_DIR=<game dir> ./scripts/build_release.sh <version>`.
- A hook that never fires while the game clearly does the action is a wrong hook, not a tuning problem:
  pick another candidate from `dev/events.json` and regenerate.

## Open items

- First playtest capture: hook fire counts per rule, parameter ranges (`eventforge analyze`), then tune.
- Intensity ladder confirmed by vest feel; add `mutex`/`cooldown_ms` if sibling hooks double-fire.
