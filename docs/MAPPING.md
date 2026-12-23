# Surviving Mars: Pioneer EventTap — mapping (0.1.0-beta)

`mapping.json` (LHFX v1.1, 8 rules -> 8 effect tags) for **Surviving Mars: Pioneer** (`pc-SurvivingMarsPioneer`, Steam appid 3558730).

First-pass original design: each rule fires one LHFX effect on one hook (`on`, plus optional `when` condition and `cooldown_ms`/`mutex`). Edit in the LH Mapper / LH Editor; verify offline with `python -m lhmodengine validate mapping.json` and `python -m lhmodengine dispatch mapping.json <Event> k=v --dry-run`.

## Rules

| # | event (`on`) | when | effect tag | effect name | bus | intensity | zone/fill | decay ms | cooldown ms | mutex |
|---|---|---|---|---|---|---|---|---|---|---|
| 1 | `Entities.Player.Components.HealthComponent.TakeDamage` | — | `SMarsPioneerPlayerDamage` | Player damage | CRITICAL_IMPACT | `0.75` | Torso/`front` | 220 | 100 | — |
| 2 | `Audio.SoundModels.Player.ProtagonistPlayerSoundModel.OnDamageTaken` | — | `SMarsPioneerDamageCue` | Damage cue | CRITICAL_IMPACT | `0.55` | Torso/`front` | 180 | 150 | — |
| 3 | `Entities.Player.PlayerModelBase.Kill` | — | `SMarsPioneerDeath` | Player death | PLAYER_VITALS | `0.60` | Torso/`both` | 700 | 1000 | — |
| 4 | `Entities.Components.EntityHealthComponent.TakeDamage` | — | `SMarsPioneerEntityDamage` | Structure / entity damage | CRITICAL_IMPACT | `0.45` | Torso/`front` | 180 | 120 | — |
| 5 | `Entities.Drones.AutoDroneView.Explode` | — | `SMarsPioneerDroneExplode` | Drone explodes | ENVIRONMENT | `0.50` | Torso/`both` | 300 | 300 | — |
| 6 | `Entities.Vehicles.MiniRover.MiniRoverExteriorControl.EnterVehicle` | — | `SMarsPioneerEnterRover` | Enter rover | UI_FEEDBACK | `0.20` | Torso/`front` | 150 | 250 | — |
| 7 | `Entities.Player.ProtagonistPlayerModel.ExitVehicle` | — | `SMarsPioneerExitRover` | Exit rover | UI_FEEDBACK | `0.15` | Torso/`front` | 120 | 250 | — |
| 8 | `Audio.SoundModels.Player.ExtractorSoundModel.OnHasHit` | — | `SMarsPioneerExtractorHit` | Extractor hits resource | UI_FEEDBACK | `0.25` | Torso/`front` | 140 | 300 | — |

## Effect tags (LHFX `metadata.id`, `.lhfxpack` override keys)

| effect tag | hooks | bus | tags |
|---|---|---|---|
| `SMarsPioneerPlayerDamage` | `Entities.Player.Components.HealthComponent.TakeDamage` | CRITICAL_IMPACT | damage |
| `SMarsPioneerDamageCue` | `Audio.SoundModels.Player.ProtagonistPlayerSoundModel.OnDamageTaken` | CRITICAL_IMPACT | damage |
| `SMarsPioneerDeath` | `Entities.Player.PlayerModelBase.Kill` | PLAYER_VITALS | death |
| `SMarsPioneerEntityDamage` | `Entities.Components.EntityHealthComponent.TakeDamage` | CRITICAL_IMPACT | damage |
| `SMarsPioneerDroneExplode` | `Entities.Drones.AutoDroneView.Explode` | ENVIRONMENT | impact |
| `SMarsPioneerEnterRover` | `Entities.Vehicles.MiniRover.MiniRoverExteriorControl.EnterVehicle` | UI_FEEDBACK | vehicle |
| `SMarsPioneerExitRover` | `Entities.Player.ProtagonistPlayerModel.ExitVehicle` | UI_FEEDBACK | vehicle |
| `SMarsPioneerExtractorHit` | `Audio.SoundModels.Player.ExtractorSoundModel.OnHasHit` | UI_FEEDBACK | economy |
