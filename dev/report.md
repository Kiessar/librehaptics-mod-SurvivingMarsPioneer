# EventForge extraction report - surviving-mars-pioneer

source: dump/surviving-mars-pioneer\dump.cs
generated: 2026-12-19T09:43:38 by eventforge 0.1.0

types: 1084   methods: 4346   candidates: 366   kept: 366

## Categories

| category | events | best |
|---|---|---|
| impact | 96 | AnomalyTriggerProximity.OnTriggerEnter (0.94) |
| progression | 87 | GameUI.IngameNotifications.NotificationManager.ShowObjectiveCompleteNotification (0.80) |
| ui | 69 | Interaction.GrabberBase.BeginHover (0.73) |
| death | 54 | Game.DeathSceneManager.HandleDeath (0.83) |
| item | 25 | GameUI.IngameNotifications.NotificationManager.ShowConsumeGainNotification (0.77) |
| damage | 18 | Entities.Components.EntityHealthComponent.TakeDamage (0.99) |
| movement | 10 | Entities.Player.ProtagonistPlayerModel.TeleportTo (0.65) |
| combat | 6 | Entities.Tools.Construction.ConstructionAnimationController.ShootActive (0.65) |
| signal | 1 | Common.VRUI.Controls.VRBoolToggleGroup.onCheckedChanged (0.45) |

## Player candidates

- none found (declare the player type by hand in events.json -> "player")

## Top 60 events overall

| score | id | category | signature |
|---|---|---|---|
| 0.99 | `Entities.Components.EntityHealthComponent.TakeDamage` | damage | `public void TakeDamage(float damage, DamageTypes.DamageTypeObject damageTypeObject)` |
| 0.99 | `Entities.Player.Components.HealthComponent.TakeDamage` | damage | `public void TakeDamage(float damage, DamageTypes.DamageTypeObject damageTypeObject, bool haptics)` |
| 0.94 | `AnomalyTriggerProximity.OnTriggerEnter` | impact | `private void OnTriggerEnter(UnityEngine.Collider c)` |
| 0.94 | `Audio.SoundModels.Cubes.CubeViewBaseSoundModel.OnCollisionEnter` | impact | `private void OnCollisionEnter(UnityEngine.Collision collision)` |
| 0.94 | `Game.SceneExit.OnTriggerEnter` | impact | `private void OnTriggerEnter(UnityEngine.Collider other)` |
| 0.94 | `Hazards.DamageTrigger.OnTriggerEnter` | impact | `private void OnTriggerEnter(UnityEngine.Collider other)` |
| 0.94 | `Hazards.DamageTrigger.OnTriggerExit` | impact | `private void OnTriggerExit(UnityEngine.Collider other)` |
| 0.94 | `Hazards.DeathLootPositionTrigger.OnTriggerEnter` | impact | `private void OnTriggerEnter(UnityEngine.Collider other)` |
| 0.94 | `Hazards.DeathLootPositionTrigger.OnTriggerExit` | impact | `private void OnTriggerExit(UnityEngine.Collider other)` |
| 0.94 | `Hazards.HazardZoneTrigger.OnTriggerEnter` | impact | `private void OnTriggerEnter(UnityEngine.Collider other)` |
| 0.94 | `Hazards.HazardZoneTrigger.OnTriggerExit` | impact | `private void OnTriggerExit(UnityEngine.Collider other)` |
| 0.94 | `Hazards.HighPressureZone.OnTriggerEnter` | impact | `private void OnTriggerEnter(UnityEngine.Collider other)` |
| 0.94 | `Hazards.HighPressureZone.OnTriggerExit` | impact | `private void OnTriggerExit(UnityEngine.Collider other)` |
| 0.94 | `Player.Hands.PhysicsHand.OnCollisionStay` | impact | `private void OnCollisionStay()` |
| 0.89 | `Entities.Structures.Portal.PortalView.OnTriggerEnter` | impact | `private void OnTriggerEnter(UnityEngine.Collider other)` |
| 0.89 | `Entities.Structures.Portal.PortalView.OnTriggerExit` | impact | `private void OnTriggerExit(UnityEngine.Collider other)` |
| 0.83 | `Game.DeathSceneManager.HandleDeath` | death | `public Cysharp.Threading.Tasks.UniTask HandleDeath()` |
| 0.81 | `Entities.Player.ProtagonistPlayerView.DebugDamage` | damage | `private void DebugDamage(float value, DamageTypes.DamageTypeObject damageTypeObject)` |
| 0.80 | `GameUI.IngameNotifications.NotificationManager.ShowObjectiveCompleteNotification` | progression | `public static void ShowObjectiveCompleteNotification(ObjectiveSystem.Objective objective)` |
| 0.80 | `GameUI.IngameNotifications.NotificationManager.ShowObjectiveStepCompleteNotification` | progression | `public static void ShowObjectiveStepCompleteNotification(ObjectiveSystem.ObjectiveStep step, ObjectiveSystem.Objective objective)` |
| 0.78 | `GameUI.ObjectiveList.ObjectiveDetailsView.HandleObjectiveClaimed` | progression | `public void HandleObjectiveClaimed()` |
| 0.77 | `Audio.SoundModels.Player.ProtagonistPlayerSoundModel.OnDamageTaken` | damage | `private void OnDamageTaken(float oldHealth, float newHealth, DamageTypes.DamageTypeObject damageTypeObject, bool haptics)` |
| 0.77 | `Entities.Anomalies.Anomaly.AnomalyModel.HandleSpawnReward` | progression | `private void HandleSpawnReward()` |
| 0.77 | `Entities.Hackables.Hackable.HackableModel.HandleSpawnReward` | progression | `private void HandleSpawnReward()` |
| 0.77 | `GameUI.IngameNotifications.NotificationManager.ShowConsumeGainNotification` | item | `public static void ShowConsumeGainNotification(int amount, Entities.Player.PlayerResource resource)` |
| 0.77 | `Hazards.AutogunProjectile.HandleCollision` | impact | `protected override void HandleCollision(UnityEngine.Collider impactCollider, UnityEngine.Vector3 worldPosition, UnityEngine.Vector3 worldNormal, Entities.Player.ProtagonistPlayerView player)` |
| 0.77 | `Hazards.SlingshotProjectile.HandleCollision` | impact | `protected override void HandleCollision(UnityEngine.Collider impactCollider, UnityEngine.Vector3 worldPosition, UnityEngine.Vector3 worldNormal, Entities.Player.ProtagonistPlayerView player)` |
| 0.77 | `Player.HelmetController.OnDamageTaken` | damage | `private void OnDamageTaken(float oldHealth, float newHealth, DamageTypes.DamageTypeObject damageTypeObject, bool haptics)` |
| 0.75 | `Audio.SoundModels.Structures.DroneSoundComponent.Explode` | impact | `public void Explode(UnityEngine.Transform transform)` |
| 0.75 | `Audio.SoundModels.Structures.PatrolDroneSoundComponent.Explode` | impact | `public void Explode(UnityEngine.Transform transform)` |
| 0.75 | `Entities.Anomalies.Anomaly.AnomalyModel.SpawnReward` | progression | `public void SpawnReward()` |
| 0.75 | `Entities.Drones.AutoDroneView.Explode` | impact | `public void Explode()` |
| 0.75 | `Entities.Drones.PatrolDroneView.Explode` | impact | `public void Explode()` |
| 0.75 | `Entities.Hackables.Hackable.HackableModel.SpawnReward` | progression | `public void SpawnReward()` |
| 0.75 | `Entities.DeathSpawnHelper.SpawnLootInventory` | item | `public static void SpawnLootInventory(Entities.Models.EntityModelBase entity, UnityEngine.Vector3 targetPosition, System.Collections.Generic.IReadOnlyList<Entities.Config.EntityConfigObject> lootItems)` |
| 0.73 | `GameUI.ObjectiveList.ObjectiveListScreen.HandleObjectiveClicked` | progression | `public void HandleObjectiveClicked(GameUI.ObjectiveList.ObjectiveListButton objectiveButton)` |
| 0.73 | `Interaction.GrabberBase.BeginHover` | ui | `public void BeginHover(Interaction.GrabPointMetaData targetPoint)` |
| 0.73 | `Interaction.GrabberBase.EndHover` | ui | `public void EndHover()` |
| 0.72 | `Entities.GenericInteractable.GenericButtonControl.HandleClick` | ui | `private void HandleClick()` |
| 0.72 | `GameUI.ObjectiveList.ObjectiveStepItem.HandleObjectiveStepStateChanged` | progression | `private void HandleObjectiveStepStateChanged(ObjectiveSystem.ObjectiveStep step)` |
| 0.71 | `Audio.Dialog.DialogManager.OnDialogSoundPlayed` | ui | `public static void OnDialogSoundPlayed(string key, uint length)` |
| 0.71 | `Audio.Dialog.DialogManager.OnDialogSoundStopped` | ui | `public static void OnDialogSoundStopped(string key, bool b)` |
| 0.70 | `Entities.DeathSpawnHelper.SpawnDeathInventory` | death | `public static void SpawnDeathInventory(Entities.Player.ProtagonistPlayerModel playerModel, UnityEngine.Transform overridePosition)` |
| 0.70 | `Entities.Player.PlayerModelBase.Kill` | death | `public void Kill()` |
| 0.69 | `Entities.Anomalies.Anomaly.AnomalyView.SpawnRewardParticleEffect` | progression | `private void SpawnRewardParticleEffect()` |
| 0.69 | `Entities.Destructible.DestructibleEntityModel.Explode` | impact | `private void Explode()` |
| 0.69 | `Entities.Drones.AutoDroneModel.Explode` | impact | `protected override void Explode()` |
| 0.69 | `Entities.Drones.DroneModelBase.Explode` | impact | `protected virtual void Explode()` |
| 0.69 | `Entities.Drones.PatrolDroneModel.Explode` | impact | `protected override void Explode()` |
| 0.69 | `Entities.Hackables.Hackable.HackableView.SpawnRewardParticleEffect` | progression | `private void SpawnRewardParticleEffect()` |
| 0.69 | `Entities.Tools.Extractor.PreviewCubeController.SpawnPreviewSpawnEffect` | progression | `private void SpawnPreviewSpawnEffect()` |
| 0.69 | `Entities.Tools.PickupTool.PickupToolAction` | item | `private void PickupToolAction()` |
| 0.69 | `Hazards.PatrolHazard.CheckpointReached` | progression | `private void CheckpointReached()` |
| 0.69 | `Hazards.SimpleProjectileBase.CheckCollision` | impact | `protected bool CheckCollision(UnityEngine.Vector3 position, UnityEngine.Vector3 direction, float distance)` |
| 0.69 | `Audio.SoundModels.Player.ExtractorSoundModel.OnHasHit` | damage | `public void OnHasHit()` |
| 0.69 | `Audio.SoundModels.Player.LaserExtractorSoundModel.OnHitDrone` | damage | `public void OnHitDrone(UnityEngine.Vector3 position)` |
| 0.69 | `Audio.SoundModels.Player.LaserExtractorSoundModel.OnHitResource` | damage | `public void OnHitResource(UnityEngine.Vector3 position)` |
| 0.68 | `Common.VRUI.Controls.VRSelectableBase.OnSelect` | ui | `public virtual void OnSelect()` |
| 0.68 | `Entities.GenericInteractable.MovingTabletView.Trigger` | impact | `public void Trigger()` |
| 0.68 | `Difficulty.CustomDifficultyScreen.Complete` | progression | `public void Complete()` |

## combat (6)

| score | id | signature |
|---|---|---|
| 0.65 | `Entities.Tools.Construction.ConstructionAnimationController.ShootActive` | `public void ShootActive()` |
| 0.65 | `Entities.Tools.Construction.ConstructionAnimationController.ShootLast` | `public void ShootLast()` |
| 0.57 | `Player.Components.InteractionRaycastComponent.OnAimLineOpacityChanged` | `private void OnAimLineOpacityChanged()` |
| 0.57 | `Hazards.AutogunProjectile.FireAt` | `public void FireAt(UnityEngine.Vector3 startPosition, Entities.Player.PlayerModelBase player)` |
| 0.57 | `Hazards.SlingshotProjectile.Fire` | `public void Fire(UnityEngine.Vector3 centerPosition, Entities.Player.PlayerModelBase player)` |
| 0.49 | `Hazards.AutogunSystem.AimAt` | `private bool AimAt(UnityEngine.Vector3 targetPosition, out bool outsideAngleLimits)` |

## damage (18)

| score | id | signature |
|---|---|---|
| 0.99 | `Entities.Components.EntityHealthComponent.TakeDamage` | `public void TakeDamage(float damage, DamageTypes.DamageTypeObject damageTypeObject)` |
| 0.99 | `Entities.Player.Components.HealthComponent.TakeDamage` | `public void TakeDamage(float damage, DamageTypes.DamageTypeObject damageTypeObject, bool haptics)` |
| 0.81 | `Entities.Player.ProtagonistPlayerView.DebugDamage` | `private void DebugDamage(float value, DamageTypes.DamageTypeObject damageTypeObject)` |
| 0.77 | `Audio.SoundModels.Player.ProtagonistPlayerSoundModel.OnDamageTaken` | `private void OnDamageTaken(float oldHealth, float newHealth, DamageTypes.DamageTypeObject damageTypeObject, bool haptics)` |
| 0.77 | `Player.HelmetController.OnDamageTaken` | `private void OnDamageTaken(float oldHealth, float newHealth, DamageTypes.DamageTypeObject damageTypeObject, bool haptics)` |
| 0.69 | `Audio.SoundModels.Player.ExtractorSoundModel.OnHasHit` | `public void OnHasHit()` |
| 0.69 | `Audio.SoundModels.Player.LaserExtractorSoundModel.OnHitDrone` | `public void OnHitDrone(UnityEngine.Vector3 position)` |
| 0.69 | `Audio.SoundModels.Player.LaserExtractorSoundModel.OnHitResource` | `public void OnHitResource(UnityEngine.Vector3 position)` |
| 0.61 | `Entities.LootBox.LootBoxModel.TakeAll` | `public void TakeAll()` |
| 0.61 | `Network.StorageNetwork.TakeRequested` | `public void TakeRequested(System.Collections.Generic.List<Entities.Config.EntityConfigObject> requested, System.Collections.Generic.List<Entities.Config.EntityConfigObject> taken)` |
| 0.57 | `Hazards.LightningEffect.Strike` | `public Cysharp.Threading.Tasks.UniTask Strike(UnityEngine.Vector3 worldPosition)` |
| 0.56 | `Entities.GenericInteractable.RotatableTriggerView.HasHitGoal` | `public bool HasHitGoal()` |
| 0.56 | `Hazards.LightningEffect.GenerateStrikePoints` | `private void GenerateStrikePoints(UnityEngine.Vector3 targetPosition)` |
| 0.55 | `Entities.LootBox.LootBoxControl.TakeAll` | `private void TakeAll()` |
| 0.55 | `Entities.Vehicles.MiniRover.MiniRoverInteriorStorageControl.TakeAll` | `private void TakeAll()` |
| 0.50 | `Managers.ContractManager.HasHitCompletionLimit` | `private bool HasHitCompletionLimit(Entities.Config.EntityConfigObject contractType)` |
| 0.50 | `VLB.DynamicOcclusionRaycasting.IsHitValid` | `private bool IsHitValid(ref VLB.DynamicOcclusionRaycasting.HitResult hit, UnityEngine.Vector3 forwardVec)` |
| 0.48 | `Network.StorageNetwork.TryTake` | `public bool TryTake(Entities.Config.EntityConfigObject requested)` |

## death (54)

| score | id | signature |
|---|---|---|
| 0.83 | `Game.DeathSceneManager.HandleDeath` | `public Cysharp.Threading.Tasks.UniTask HandleDeath()` |
| 0.70 | `Entities.DeathSpawnHelper.SpawnDeathInventory` | `public static void SpawnDeathInventory(Entities.Player.ProtagonistPlayerModel playerModel, UnityEngine.Transform overridePosition)` |
| 0.70 | `Entities.Player.PlayerModelBase.Kill` | `public void Kill()` |
| 0.65 | `Entities.LevelManager.RespawnBuggedDeathBox` | `public static bool RespawnBuggedDeathBox(Entities.LootBox.DeathBoxView deathBoxView)` |
| 0.64 | `Entities.Player.PlayerModelBase.KillMainThread` | `protected virtual void KillMainThread()` |
| 0.64 | `Entities.Player.ProtagonistPlayerModel.KillMainThread` | `protected override void KillMainThread()` |
| 0.64 | `Managers.DroneManager.KillAllDrones` | `private void KillAllDrones()` |
| 0.62 | `Interaction.Gesture.GestureBase.Destroy` | `public void Destroy()` |
| 0.59 | `Entities.LevelManager.LoadDeathScene` | `private static Cysharp.Threading.Tasks.UniTask LoadDeathScene(UnityEngine.AddressableAssets.AssetReference sceneReference)` |
| 0.57 | `Audio.Music.MusicManager.Destroy` | `public void Destroy()` |
| 0.57 | `Audio.SoundModels.Player.ProtagonistPlayerSoundModel.Destroy` | `public override void Destroy()` |
| 0.57 | `Audio.SoundModels.Structures.DroneSoundComponent.Destroy` | `public override void Destroy()` |
| 0.57 | `Audio.SoundModels.Structures.PatrolDroneSoundComponent.Destroy` | `public override void Destroy()` |
| 0.57 | `Buildings.DoorController.Destroy` | `public void Destroy()` |
| 0.57 | `Buildings.ExteriorWall.Destroy` | `public void Destroy()` |
| 0.57 | `Entities.Clusters.ResourceClusterModel.Destroy` | `public override void Destroy()` |
| 0.57 | `Entities.Contracts.QuestItemContract.Destroy` | `public override void Destroy()` |
| 0.57 | `Entities.Devices.BlueprintTerminal.BlueprintTerminalModel.Destroy` | `public override void Destroy()` |
| 0.57 | `Entities.Devices.CraftingStation.CraftingStationModelBase.Destroy` | `public override void Destroy()` |
| 0.57 | `Entities.Devices.ResearchStation.ResearchStationModel.Destroy` | `public override void Destroy()` |
| 0.57 | `Entities.Models.EntityModelBase.Destroy` | `public virtual void Destroy()` |
| 0.57 | `Entities.Models.EntityModelBase.DestroyView` | `public void DestroyView()` |
| 0.57 | `Entities.Player.Components.HealthComponent.Destroy` | `public override void Destroy()` |
| 0.57 | `Entities.Player.Components.HelmetComponent.Destroy` | `public override void Destroy()` |
| 0.57 | `Entities.Player.Components.JetpackComponent.Destroy` | `public override void Destroy()` |
| 0.57 | `Entities.Player.Components.NutritionComponent.Destroy` | `public override void Destroy()` |
| 0.57 | `Entities.Player.Components.OxygenComponent.Destroy` | `public override void Destroy()` |
| 0.57 | `Entities.Player.ProtagonistPlayerModel.Destroy` | `public override void Destroy()` |
| 0.57 | `Entities.StorageInterior.LootContainer.LootContainerModel.Destroy` | `public override void Destroy()` |
| 0.57 | `Entities.Structures.InteriorConnectorView.Destroy` | `public void Destroy()` |
| 0.57 | `Entities.Structures.VehiclePlatform.VehiclePlatformModel.Destroy` | `public override void Destroy()` |
| 0.57 | `Entities.Tools.Construction.BuildTools.SelectionTool.Destroy` | `public void Destroy()` |
| 0.57 | `Entities.Tools.Construction.ConstructionAnimationController.Destroy` | `public void Destroy()` |
| 0.57 | `Entities.Tools.Construction.ConstructionController.DestroyEntity` | `public void DestroyEntity(Entities.Views.EntityView entityView)` |
| 0.57 | `Entities.Tools.Extractor.BeamController.Destroy` | `public void Destroy()` |
| 0.57 | `Entities.ViewComponents.ActivateAnimation.Destroy` | `public void Destroy()` |
| 0.57 | `Entities.ViewComponents.InventoryAutoHide.Destroy` | `public void Destroy()` |
| 0.57 | `Entities.Views.CraftingAnimation.Destroy` | `public void Destroy()` |
| 0.57 | `Game.GameSession.Destroy` | `public void Destroy()` |
| 0.57 | `Game.GameSessionHeader.Destroy` | `public void Destroy()` |
| 0.57 | `VLB.BeamGeometryAbstractBase.DestroyBeamGeometryGameObject` | `public static void DestroyBeamGeometryGameObject(VLB.BeamGeometryAbstractBase beamGeom)` |
| 0.56 | `Common.VRUI.UIControllerBase.DestroyTemporary` | `protected void DestroyTemporary(Common.VRUI.UIScreenBase instance)` |
| 0.56 | `VLB.BeamGeometryAbstractBase.DestroyOrphanBeamGeom` | `private void DestroyOrphanBeamGeom()` |
| 0.56 | `VLB.VolumetricLightBeamAbstractBase.DestroyBeam` | `protected void DestroyBeam()` |
| 0.56 | `VLB.VolumetricShadowHD.DestroyDepthCamera` | `private void DestroyDepthCamera()` |
| 0.56 | `VolumetricLines.VolumetricLineBehavior.DestroyMaterial` | `private void DestroyMaterial()` |
| 0.56 | `VolumetricLines.VolumetricLineStripBehavior.DestroyMaterial` | `private void DestroyMaterial()` |
| 0.54 | `Player.InputReader.Vector2DeadZone` | `private static UnityEngine.Vector2 Vector2DeadZone(UnityEngine.Vector2 value)` |
| 0.52 | `VLB.GlobalMeshHD.Destroy` | `public static void Destroy()` |
| 0.52 | `VLB.GlobalMeshSD.Destroy` | `public static void Destroy()` |
| 0.51 | `Entities.EntityManager.DestroyEntity` | `private void DestroyEntity(Entities.Models.IEntityModel entity)` |
| 0.51 | `Entities.Structures.PowerLine.PowerLineView.DestroyConnections` | `private void DestroyConnections()` |
| 0.51 | `Interaction.InventorySocketGrabber.DestroyGrabbed` | `private void DestroyGrabbed()` |
| 0.51 | `VLB.DynamicOcclusionDepthBuffer.DestroyDepthCamera` | `private void DestroyDepthCamera()` |

## impact (96)

| score | id | signature |
|---|---|---|
| 0.94 | `AnomalyTriggerProximity.OnTriggerEnter` | `private void OnTriggerEnter(UnityEngine.Collider c)` |
| 0.94 | `Audio.SoundModels.Cubes.CubeViewBaseSoundModel.OnCollisionEnter` | `private void OnCollisionEnter(UnityEngine.Collision collision)` |
| 0.94 | `Game.SceneExit.OnTriggerEnter` | `private void OnTriggerEnter(UnityEngine.Collider other)` |
| 0.94 | `Hazards.DamageTrigger.OnTriggerEnter` | `private void OnTriggerEnter(UnityEngine.Collider other)` |
| 0.94 | `Hazards.DamageTrigger.OnTriggerExit` | `private void OnTriggerExit(UnityEngine.Collider other)` |
| 0.94 | `Hazards.DeathLootPositionTrigger.OnTriggerEnter` | `private void OnTriggerEnter(UnityEngine.Collider other)` |
| 0.94 | `Hazards.DeathLootPositionTrigger.OnTriggerExit` | `private void OnTriggerExit(UnityEngine.Collider other)` |
| 0.94 | `Hazards.HazardZoneTrigger.OnTriggerEnter` | `private void OnTriggerEnter(UnityEngine.Collider other)` |
| 0.94 | `Hazards.HazardZoneTrigger.OnTriggerExit` | `private void OnTriggerExit(UnityEngine.Collider other)` |
| 0.94 | `Hazards.HighPressureZone.OnTriggerEnter` | `private void OnTriggerEnter(UnityEngine.Collider other)` |
| 0.94 | `Hazards.HighPressureZone.OnTriggerExit` | `private void OnTriggerExit(UnityEngine.Collider other)` |
| 0.94 | `Player.Hands.PhysicsHand.OnCollisionStay` | `private void OnCollisionStay()` |
| 0.89 | `Entities.Structures.Portal.PortalView.OnTriggerEnter` | `private void OnTriggerEnter(UnityEngine.Collider other)` |
| 0.89 | `Entities.Structures.Portal.PortalView.OnTriggerExit` | `private void OnTriggerExit(UnityEngine.Collider other)` |
| 0.77 | `Hazards.AutogunProjectile.HandleCollision` | `protected override void HandleCollision(UnityEngine.Collider impactCollider, UnityEngine.Vector3 worldPosition, UnityEngine.Vector3 worldNormal, Entities.Player.ProtagonistPlayerView player)` |
| 0.77 | `Hazards.SlingshotProjectile.HandleCollision` | `protected override void HandleCollision(UnityEngine.Collider impactCollider, UnityEngine.Vector3 worldPosition, UnityEngine.Vector3 worldNormal, Entities.Player.ProtagonistPlayerView player)` |
| 0.75 | `Audio.SoundModels.Structures.DroneSoundComponent.Explode` | `public void Explode(UnityEngine.Transform transform)` |
| 0.75 | `Audio.SoundModels.Structures.PatrolDroneSoundComponent.Explode` | `public void Explode(UnityEngine.Transform transform)` |
| 0.75 | `Entities.Drones.AutoDroneView.Explode` | `public void Explode()` |
| 0.75 | `Entities.Drones.PatrolDroneView.Explode` | `public void Explode()` |
| 0.69 | `Entities.Destructible.DestructibleEntityModel.Explode` | `private void Explode()` |
| 0.69 | `Entities.Drones.AutoDroneModel.Explode` | `protected override void Explode()` |
| 0.69 | `Entities.Drones.DroneModelBase.Explode` | `protected virtual void Explode()` |
| 0.69 | `Entities.Drones.PatrolDroneModel.Explode` | `protected override void Explode()` |
| 0.69 | `Hazards.SimpleProjectileBase.CheckCollision` | `protected bool CheckCollision(UnityEngine.Vector3 position, UnityEngine.Vector3 direction, float distance)` |
| 0.68 | `Entities.GenericInteractable.MovingTabletView.Trigger` | `public void Trigger()` |
| 0.67 | `Entities.Structures.LaunchPlatform.LaunchPlatformAnimationController.HandleLanding` | `private void HandleLanding()` |
| 0.64 | `Audio.ProximityAudio.OnPlayerEnter` | `public void OnPlayerEnter()` |
| 0.64 | `Audio.ProximityAudio.OnPlayerExit` | `public void OnPlayerExit()` |
| 0.64 | `Audio.ProximityGlobalParameter.OnPlayerEnter` | `public void OnPlayerEnter()` |
| 0.64 | `Audio.ProximityGlobalParameter.OnPlayerExit` | `public void OnPlayerExit()` |
| 0.64 | `Common.VRUI.Controls.VRSelectableBase.OnPointerEnter` | `public virtual void OnPointerEnter()` |
| 0.63 | `Audio.SoundModels.Anomalies.AnomalySoundModel.Trigger` | `public void Trigger()` |
| 0.63 | `Entities.Anomalies.Anomaly.AnomalyView.Trigger` | `public void Trigger()` |
| 0.63 | `Entities.GenericInteractable.GenericTriggerModel.Trigger` | `public void Trigger()` |
| 0.63 | `Entities.GenericInteractable.GenericTriggerView.Trigger` | `public void Trigger()` |
| 0.63 | `Entities.Hackables.Hackable.HackableView.Trigger` | `public void Trigger()` |
| 0.62 | `ObjectiveSystem.Triggers.ObjectiveStepTriggerBase.Trigger` | `protected void Trigger()` |
| 0.60 | `AnomalyTriggerProximity.DisableTrigger` | `public void DisableTrigger()` |
| 0.60 | `AnomalyTriggerProximity.EnableTrigger` | `public void EnableTrigger()` |
| 0.59 | `Audio.SoundModels.Anomalies.AnomalySoundModel.OnPlayerEnterInner` | `public void OnPlayerEnterInner()` |
| 0.59 | `Audio.SoundModels.Anomalies.AnomalySoundModel.OnPlayerEnterOuter` | `public void OnPlayerEnterOuter()` |
| 0.59 | `Audio.SoundModels.Anomalies.AnomalySoundModel.OnPlayerExitInner` | `public void OnPlayerExitInner()` |
| 0.59 | `Audio.SoundModels.Anomalies.AnomalySoundModel.OnPlayerExitOuter` | `public void OnPlayerExitOuter()` |
| 0.59 | `Audio.SoundModels.Structures.JammerTowerViewSoundModel.OnPlayerEnterInner` | `public void OnPlayerEnterInner()` |
| 0.59 | `Audio.SoundModels.Structures.JammerTowerViewSoundModel.OnPlayerEnterInside` | `public void OnPlayerEnterInside()` |
| 0.59 | `Audio.SoundModels.Structures.JammerTowerViewSoundModel.OnPlayerEnterOuter` | `public void OnPlayerEnterOuter(Game.VariableReference jammerTowerVariableReference)` |
| 0.59 | `Audio.SoundModels.Structures.JammerTowerViewSoundModel.OnPlayerExitInner` | `public void OnPlayerExitInner()` |
| 0.59 | `Audio.SoundModels.Structures.JammerTowerViewSoundModel.OnPlayerExitOuter` | `public void OnPlayerExitOuter()` |
| 0.59 | `Audio.SoundModels.Vehicles.RoverSoundModel.OnPlayerEnter` | `public void OnPlayerEnter()` |
| 0.59 | `Audio.SoundModels.Vehicles.RoverSoundModel.OnPlayerExit` | `public void OnPlayerExit()` |
| 0.59 | `Common.VRUI.Controls.VRButtonBase.OnPointerEnter` | `public override void OnPointerEnter()` |
| 0.59 | `Common.VRUI.Controls.VRToggleButton.OnPointerEnter` | `public override void OnPointerEnter()` |
| 0.59 | `Entities.Vehicles.BaseVehicleView.OnPlayerEnter` | `public virtual void OnPlayerEnter(Entities.Player.ProtagonistPlayerModel protagonistPlayerModel)` |
| 0.59 | `Entities.Vehicles.HoverBike.HoverBikeSoundModel.OnPlayerEnter` | `public void OnPlayerEnter(UnityEngine.Transform transform)` |
| 0.59 | `Entities.Vehicles.HoverBike.HoverBikeSoundModel.OnPlayerEnterProximity` | `public void OnPlayerEnterProximity(UnityEngine.Transform rootTransform)` |
| 0.59 | `Entities.Vehicles.HoverBike.HoverBikeSoundModel.OnPlayerExit` | `public void OnPlayerExit(UnityEngine.Transform transform)` |
| 0.59 | `Entities.Vehicles.HoverBike.HoverBikeSoundModel.OnPlayerExitProximity` | `public void OnPlayerExitProximity()` |
| 0.59 | `Entities.Vehicles.HoverBike.HoverBikeView.OnPlayerEnter` | `public override void OnPlayerEnter(Entities.Player.ProtagonistPlayerModel protagonistPlayerModel)` |
| 0.59 | `Entities.Vehicles.MiniRover.MiniRoverView.OnPlayerEnter` | `public override void OnPlayerEnter(Entities.Player.ProtagonistPlayerModel protagonistPlayerModel)` |
| ... | 36 more | |

## item (25)

| score | id | signature |
|---|---|---|
| 0.77 | `GameUI.IngameNotifications.NotificationManager.ShowConsumeGainNotification` | `public static void ShowConsumeGainNotification(int amount, Entities.Player.PlayerResource resource)` |
| 0.75 | `Entities.DeathSpawnHelper.SpawnLootInventory` | `public static void SpawnLootInventory(Entities.Models.EntityModelBase entity, UnityEngine.Vector3 targetPosition, System.Collections.Generic.IReadOnlyList<Entities.Config.EntityConfigObject> lootItems)` |
| 0.69 | `Entities.Tools.PickupTool.PickupToolAction` | `private void PickupToolAction()` |
| 0.68 | `Entities.Components.SlotEntityInventory.BeginInventoryChange` | `public void BeginInventoryChange()` |
| 0.68 | `Entities.Components.SlotEntityInventory.EndInventoryChange` | `public void EndInventoryChange()` |
| 0.65 | `Entities.Consumables.ConsumableModel.Consume` | `public void Consume(Entities.Player.ProtagonistPlayerModel target)` |
| 0.62 | `Entities.Keypads.KeypadModel.OnInventoryChanged` | `private void OnInventoryChanged()` |
| 0.62 | `Entities.Player.ProtagonistPlayerModel.OnInventoryChanged` | `private void OnInventoryChanged()` |
| 0.62 | `Entities.StorageInterior.LootContainer.LootContainerModel.OnInventoryChanged` | `private void OnInventoryChanged()` |
| 0.62 | `Entities.Structures.Portal.PortalModel.OnInventoryChanged` | `private void OnInventoryChanged()` |
| 0.62 | `Entities.Vehicles.BaseVehicleModel.OnPowerCellInventoryChanged` | `private void OnPowerCellInventoryChanged()` |
| 0.62 | `Entities.WallDisplay.WallDisplayUI.OnInventoryChanged` | `private void OnInventoryChanged()` |
| 0.62 | `Interaction.InventorySocketGrabber.OnInventoryChanged` | `private void OnInventoryChanged(Entities.Components.InventorySpawnMode spawnMode)` |
| 0.62 | `Network.ContainerNetwork.OnInventoryChanged` | `private void OnInventoryChanged()` |
| 0.62 | `Player.PlayerInventoryView.HandleInventoryChanged` | `private void HandleInventoryChanged()` |
| 0.60 | `Entities.Components.SlotEntityInventory.Upgrade` | `public void Upgrade(Entities.PlayerUpgrades.InventoryCapacityModel upgrade)` |
| 0.60 | `Entities.Tools.Extractor.ExtractorDisplayController.ShowInventoryFull` | `public void ShowInventoryFull(bool isInventoryFull)` |
| 0.57 | `Entities.ViewComponents.EntityOutputStorage.HandleItemAdded` | `private void HandleItemAdded(Entities.Models.IEntityModel obj)` |
| 0.54 | `Entities.Devices.CraftingStation.CraftingStationModelBase.UpdateInventoryAsync` | `protected void UpdateInventoryAsync()` |
| 0.54 | `Entities.ViewComponents.InventoryAutoHide.HideInventory` | `private void HideInventory()` |
| 0.54 | `Player.Components.ConsumeComponent.CanConsume` | `private bool CanConsume(Interaction.Grabbable grabbable, out Entities.Consumables.ConsumableModel consumable)` |
| 0.54 | `Player.Controllers.SecondaryHandController.ShowInventory` | `private void ShowInventory()` |
| 0.49 | `ScreenUI.CraftingStation.EntityCraftItem.FreeCurrentItem` | `private void FreeCurrentItem()` |
| 0.49 | `ScreenUI.CraftingStation.EntityRecipeScreen.SetupItem` | `private void SetupItem(Entities.Devices.CraftingStation.CraftingItem craftingItem, ScreenUI.CraftingStation.EntityCraftItem item)` |
| 0.49 | `ScreenUI.UpgradeStation.UpgradeListScreen.SetupItem` | `private void SetupItem(Entities.Devices.CraftingStation.CraftingItem craftingItem, ScreenUI.CraftingStation.EntityCraftItem item)` |

## movement (10)

| score | id | signature |
|---|---|---|
| 0.65 | `Entities.Player.ProtagonistPlayerModel.TeleportTo` | `public void TeleportTo(UnityEngine.Vector3 position, UnityEngine.Quaternion rotation)` |
| 0.65 | `Entities.Player.ProtagonistPlayerView.TeleportViewToModel` | `public override void TeleportViewToModel()` |
| 0.65 | `Player.Components.LocomotionComponent.ActuallyTeleportTo` | `public void ActuallyTeleportTo(UnityEngine.Vector3 position, UnityEngine.Quaternion rotation)` |
| 0.65 | `Player.Components.LocomotionComponent.TeleportTo` | `public void TeleportTo(UnityEngine.Vector3 position, UnityEngine.Quaternion rotation)` |
| 0.59 | `Entities.Player.ProtagonistPlayerModel.TeleportToStartLocation` | `private void TeleportToStartLocation()` |
| 0.59 | `Entities.Player.ProtagonistPlayerView.TeleportToLevelDirection` | `private void TeleportToLevelDirection(Entities.SceneData.ExitDirection direction)` |
| 0.59 | `ScreenUI.VehiclePlatform.VehiclePlatformMainScreen.TeleportVehicleView` | `private void TeleportVehicleView(Entities.Views.EntityView entityView)` |
| 0.59 | `Entities.Structures.LaunchPlatform.LaunchPlatformAnimationController.HandleLoadCargoStepChanged` | `private void HandleLoadCargoStepChanged(bool loadCargoStepActive)` |
| 0.59 | `Entities.Structures.LaunchPlatform.LaunchPlatformAnimationController.HandleRefuelStepChanged` | `private void HandleRefuelStepChanged(bool refuelStepActive)` |
| 0.44 | `Interaction.HandGrabber.FindNearestPointOnClimbLine` | `private static UnityEngine.Vector3 FindNearestPointOnClimbLine(UnityEngine.Transform climbPoint, UnityEngine.Transform climbGrabbable, UnityEngine.Transform source, float width)` |

## progression (87)

| score | id | signature |
|---|---|---|
| 0.80 | `GameUI.IngameNotifications.NotificationManager.ShowObjectiveCompleteNotification` | `public static void ShowObjectiveCompleteNotification(ObjectiveSystem.Objective objective)` |
| 0.80 | `GameUI.IngameNotifications.NotificationManager.ShowObjectiveStepCompleteNotification` | `public static void ShowObjectiveStepCompleteNotification(ObjectiveSystem.ObjectiveStep step, ObjectiveSystem.Objective objective)` |
| 0.78 | `GameUI.ObjectiveList.ObjectiveDetailsView.HandleObjectiveClaimed` | `public void HandleObjectiveClaimed()` |
| 0.77 | `Entities.Anomalies.Anomaly.AnomalyModel.HandleSpawnReward` | `private void HandleSpawnReward()` |
| 0.77 | `Entities.Hackables.Hackable.HackableModel.HandleSpawnReward` | `private void HandleSpawnReward()` |
| 0.75 | `Entities.Anomalies.Anomaly.AnomalyModel.SpawnReward` | `public void SpawnReward()` |
| 0.75 | `Entities.Hackables.Hackable.HackableModel.SpawnReward` | `public void SpawnReward()` |
| 0.73 | `GameUI.ObjectiveList.ObjectiveListScreen.HandleObjectiveClicked` | `public void HandleObjectiveClicked(GameUI.ObjectiveList.ObjectiveListButton objectiveButton)` |
| 0.72 | `GameUI.ObjectiveList.ObjectiveStepItem.HandleObjectiveStepStateChanged` | `private void HandleObjectiveStepStateChanged(ObjectiveSystem.ObjectiveStep step)` |
| 0.69 | `Entities.Anomalies.Anomaly.AnomalyView.SpawnRewardParticleEffect` | `private void SpawnRewardParticleEffect()` |
| 0.69 | `Entities.Hackables.Hackable.HackableView.SpawnRewardParticleEffect` | `private void SpawnRewardParticleEffect()` |
| 0.69 | `Entities.Tools.Extractor.PreviewCubeController.SpawnPreviewSpawnEffect` | `private void SpawnPreviewSpawnEffect()` |
| 0.69 | `Hazards.PatrolHazard.CheckpointReached` | `private void CheckpointReached()` |
| 0.68 | `Difficulty.CustomDifficultyScreen.Complete` | `public void Complete()` |
| 0.68 | `Difficulty.DifficultyScreen.Complete` | `public void Complete()` |
| 0.68 | `Difficulty.IngameDifficultyScreenConsumer.OnComplete` | `public override void OnComplete(Game.GameModes.GameMode difficulty)` |
| 0.68 | `Difficulty.MainMenuDifficultyScreenConsumer.OnComplete` | `public override void OnComplete(Game.GameModes.GameMode difficulty)` |
| 0.68 | `Entities.Drones.AutoDroneModel.EndMiningComplete` | `public void EndMiningComplete()` |
| 0.68 | `Entities.Tools.Construction.ConstructionController.CompletePlaceEntityInstance` | `public void CompletePlaceEntityInstance(Entities.Models.IEntityModel instance)` |
| 0.68 | `Entities.UtilityItems.FractionalFloatAddHelper.Complete` | `public void Complete()` |
| 0.68 | `Entities.UtilityItems.FractionalIntAddHelper.Complete` | `public void Complete()` |
| 0.68 | `Interaction.Gesture.GestureSoundModel.CompleteSelection` | `public void CompleteSelection()` |
| 0.68 | `Managers.ContractManager.CompleteContract` | `public void CompleteContract(Entities.Contracts.ContractModelBase contractModelBase)` |
| 0.68 | `Managers.TutorialManager.CompleteToolTutorial` | `public void CompleteToolTutorial()` |
| 0.68 | `ScreenUI.VehiclePlatform.VehiclePlatformMainScreen.HandleSpawnVehicle` | `public void HandleSpawnVehicle()` |
| 0.68 | `StreamingSupport.FFmpegSession.CompletePushFrames` | `public void CompletePushFrames()` |
| 0.67 | `Entities.LevelManager.PortalToLevel(BaseVehicleView,SceneData)` | `public static void PortalToLevel(Entities.Vehicles.BaseVehicleView baseVehicleView, Entities.SceneData targetScene)` |
| 0.67 | `Common.VRUI.UIControllerBase.HandleNavigationComplete` | `private void HandleNavigationComplete()` |
| 0.67 | `Game.OutdoorEffectController.CompleteTransition` | `private void CompleteTransition(Game.OutdoorEffectData data, float dayFactor)` |
| 0.65 | `GameUI.IngameNotifications.NotificationManager.ShowNewObjectiveNotification` | `public static void ShowNewObjectiveNotification(int numNewObjectives)` |
| 0.65 | `GameUI.PerimeterFence.HidePortal` | `public void HidePortal(Entities.SceneData.ExitDirection exitDirection)` |
| 0.65 | `Managers.ObjectiveManager.ClaimObjective` | `public void ClaimObjective(ObjectiveSystem.Objective objective)` |
| 0.65 | `Managers.StatsManager.ObjectiveCompleted` | `public void ObjectiveCompleted(ObjectiveSystem.Objective objective)` |
| 0.65 | `Game.GameSession.BeginLevelLoad` | `public void BeginLevelLoad()` |
| 0.64 | `Game.SceneExit.OnIsLevelActiveChanged` | `private void OnIsLevelActiveChanged()` |
| 0.62 | `Entities.Devices.PlanterBox.PlanterBoxModel.CompleteHarvest` | `private void CompleteHarvest()` |
| 0.62 | `Entities.Devices.RecyclerStation.RecyclerStationView.HandleCraftingStartComplete` | `private void HandleCraftingStartComplete()` |
| 0.62 | `Entities.Drones.AutoDroneView.CompleteMining` | `private void CompleteMining()` |
| 0.62 | `Entities.Structures.LaunchPlatform.LaunchPlatformModel.CompleteContract` | `private void CompleteContract()` |
| 0.62 | `Entities.Structures.SceneEntrance.SceneEntranceControl.HandleUnlockChanged` | `private void HandleUnlockChanged(bool state)` |
| 0.62 | `Entities.Tools.Extractor.PreviewCubeController.CompleteSpawning` | `private void CompleteSpawning()` |
| 0.62 | `Hazards.AutogunProjectile.Complete` | `private void Complete()` |
| 0.62 | `Hazards.SlingshotProjectile.Complete` | `private void Complete()` |
| 0.62 | `Interaction.PlayerUtilityInventoryView.HandleTransferComplete` | `private void HandleTransferComplete()` |
| 0.62 | `Interaction.SocketGrabber.CompleteSnap` | `private void CompleteSnap()` |
| 0.62 | `Managers.BluePrintManager.HandleUnlockMainThread` | `private void HandleUnlockMainThread(Entities.Config.EntityConfigObject entityConfigObject)` |
| 0.62 | `ScreenUI.BlueprintTerminal.BlueprintListScreen.HandleUnlockBlueprint` | `private void HandleUnlockBlueprint(Entities.Config.EntityConfigObject blueprint)` |
| 0.62 | `ScreenUI.Portal.PortalListScreen.HandleSelectPortal` | `private void HandleSelectPortal(Entities.Structures.Portal.PortalModel portalModel)` |
| 0.60 | `Achievements.AchievementProviderDefault.Unlock` | `public void Unlock(Achievements.AchievementBase achievement)` |
| 0.60 | `Achievements.AchievementProviderSteam.Unlock` | `public void Unlock(Achievements.AchievementBase achievement)` |
| 0.60 | `Entities.Devices.BlueprintTerminal.BlueprintTerminalModel.UnlockEntity` | `public void UnlockEntity(Entities.Config.EntityConfigObject activeConfiguration)` |
| 0.60 | `Entities.EntityManager.SessionLoadComplete` | `public void SessionLoadComplete()` |
| 0.60 | `Entities.LevelManager.RespawnInStartingScene` | `public static Cysharp.Threading.Tasks.UniTask RespawnInStartingScene()` |
| 0.60 | `Entities.Models.EntityModelBase.SessionLoadComplete` | `public virtual void SessionLoadComplete()` |
| 0.60 | `Entities.Views.ViewController.RequestViewByQuestName` | `public static void RequestViewByQuestName(string questNameView, Entities.Models.IEntityModel questItemContainerModel)` |
| 0.60 | `GameUI.IngameNotifications.NotificationManager.ShowTechUnlockNotification` | `public static void ShowTechUnlockNotification(Entities.TechLevel.TechLevelConfig techLevel)` |
| 0.60 | `GameUI.ObjectiveList.ObjectivePopupWindow.ClaimObjective` | `public Cysharp.Threading.Tasks.UniTask ClaimObjective(Managers.ObjectiveManager manager, ObjectiveSystem.Objective objective)` |
| 0.60 | `Managers.BluePrintManager.UnlockEntity` | `public void UnlockEntity(Entities.Config.EntityConfigObject entityConfigObject)` |
| 0.59 | `EffectSpawn.SpawnEffect` | `private void SpawnEffect()` |
| 0.59 | `Game.TestSpawner.Spawn` | `private void Spawn()` |
| ... | 27 more | |

## signal (1)

| score | id | signature |
|---|---|---|
| 0.45 | `Common.VRUI.Controls.VRBoolToggleGroup.onCheckedChanged` | (UnityEvent field) |

## ui (69)

| score | id | signature |
|---|---|---|
| 0.73 | `Interaction.GrabberBase.BeginHover` | `public void BeginHover(Interaction.GrabPointMetaData targetPoint)` |
| 0.73 | `Interaction.GrabberBase.EndHover` | `public void EndHover()` |
| 0.72 | `Entities.GenericInteractable.GenericButtonControl.HandleClick` | `private void HandleClick()` |
| 0.71 | `Audio.Dialog.DialogManager.OnDialogSoundPlayed` | `public static void OnDialogSoundPlayed(string key, uint length)` |
| 0.71 | `Audio.Dialog.DialogManager.OnDialogSoundStopped` | `public static void OnDialogSoundStopped(string key, bool b)` |
| 0.68 | `Common.VRUI.Controls.VRSelectableBase.OnSelect` | `public virtual void OnSelect()` |
| 0.67 | `Entities.Player.MenuPlayerView.HandleIngameMenuDown` | `protected override void HandleIngameMenuDown()` |
| 0.67 | `GameUI.IngameMenu.IngameSelectSaveSlotScreen.HandleClickSlot` | `private void HandleClickSlot(int slotIndex)` |
| 0.67 | `MainMenu.MainMenuLoadGameScreen.HandleClickSlot` | `private void HandleClickSlot(int slotIndex)` |
| 0.67 | `Player.Controllers.QuickSelectController.HandleMenuGrabbed` | `private void HandleMenuGrabbed(Interaction.GrabberBase grabber)` |
| 0.67 | `Player.Controllers.QuickSelectController.HandleMenuReleased` | `private void HandleMenuReleased(Interaction.GrabberBase grabber)` |
| 0.67 | `Player.PlayerManager.HandleMenuPlayerViewCreated` | `private void HandleMenuPlayerViewCreated(Entities.Views.EntityView view)` |
| 0.67 | `ScreenUI.BlueprintTerminal.BlueprintCategoryScreen.HandleClickAllAvailable` | `private void HandleClickAllAvailable()` |
| 0.67 | `ScreenUI.BlueprintTerminal.BlueprintCategoryScreen.HandleClickCategory` | `private void HandleClickCategory(Entities.Config.BlueprintCategory category)` |
| 0.67 | `ScreenUI.RadarStation.RadarMainScreen.HandleClickArea` | `private void HandleClickArea(Entities.SceneData sceneData)` |
| 0.65 | `Audio.Music.MusicManager.Pause` | `public void Pause()` |
| 0.65 | `Audio.SoundModels.Player.LaserExtractorSoundModel.PauseProcessingResource` | `public void PauseProcessingResource()` |
| 0.65 | `Entities.Player.MenuPlayerView.ActivateMenuScreen` | `public void ActivateMenuScreen(Player.VR.VRPlayerRig playerRig, GameUI.IngameMenu.IngameMenuPage targetPage)` |
| 0.65 | `Entities.Views.EntityView.RequestTooltip` | `public virtual void RequestTooltip(GameUI.EntityTooltipDisplay targetDisplay)` |
| 0.65 | `Game.GameSessionState.PauseApplication` | `public void PauseApplication()` |
| 0.65 | `Game.GameSessionState.PauseGame` | `public void PauseGame()` |
| 0.65 | `GameUI.IngameMenu.IngameMenuUIController.CloseMenu` | `public void CloseMenu()` |
| 0.65 | `Player.PlayerManager.CloseIngameMenu` | `public void CloseIngameMenu()` |
| 0.65 | `Player.PlayerManager.OpenIngameMenu` | `public void OpenIngameMenu()` |
| 0.62 | `Entities.Devices.CraftingStation.CraftingStationModel.HandleCraftProduct` | `protected override void HandleCraftProduct(Entities.Config.EntityConfigObject product)` |
| 0.62 | `Entities.Devices.CraftingStation.CraftingStationModelBase.HandleCraftCompleteMainThread` | `private void HandleCraftCompleteMainThread(Entities.Config.EntityConfigObject product)` |
| 0.62 | `Entities.Devices.CraftingStation.CraftingStationView.OnCraftProgressChanged` | `private void OnCraftProgressChanged(float progress)` |
| 0.62 | `Entities.Devices.UpgradeStation.UpgradeStationModel.HandleCraftProduct` | `protected override void HandleCraftProduct(Entities.Config.EntityConfigObject product)` |
| 0.62 | `Entities.Vehicles.HoverBike.HoverBikeView.ApplyHoverAndCushioning` | `private void ApplyHoverAndCushioning(ref UnityEngine.Vector3 velocity)` |
| 0.62 | `ScreenUI.BlueprintTerminal.BlueprintListScreen.HandleHoverChange` | `private void HandleHoverChange(ScreenUI.BlueprintTerminal.BlueprintButton item)` |
| 0.62 | `ScreenUI.CraftingStation.EntityRecipeScreen.HandleCraftProduct` | `private void HandleCraftProduct(Entities.Devices.CraftingStation.CraftingItem craftingItem)` |
| 0.62 | `ScreenUI.CraftingStation.EntityRecipeScreen.HandleHoverChange` | `private void HandleHoverChange(ScreenUI.CraftingStation.EntityCraftItem item)` |
| 0.62 | `ScreenUI.UpgradeStation.UpgradeListScreen.HandleCraftProduct` | `private void HandleCraftProduct(Entities.Devices.CraftingStation.CraftingItem craftingItem)` |
| 0.62 | `ScreenUI.UpgradeStation.UpgradeListScreen.HandleHoverChange` | `private void HandleHoverChange(ScreenUI.CraftingStation.EntityCraftItem item)` |
| 0.60 | `Audio.Music.MusicManager.Resume` | `public void Resume()` |
| 0.60 | `Common.SoundManager.Pause` | `public static void Pause()` |
| 0.60 | `Entities.Devices.CraftingStation.CraftingStationModelBase.Craft` | `public virtual void Craft(Entities.Devices.CraftingStation.CraftingItem item)` |
| 0.60 | `Entities.Devices.MagicCraftingStation.MagicCraftingStationModel.Craft` | `public override void Craft(Entities.Devices.CraftingStation.CraftingItem item)` |
| 0.60 | `Game.GameSessionState.ResumeApplication` | `public void ResumeApplication()` |
| 0.60 | `Game.GameSessionState.ResumeGame` | `public void ResumeGame()` |
| 0.60 | `ScreenUI.RecyclerStation.EntityRecycleScreen.Craft` | `public void Craft()` |
| 0.59 | `Player.PlayerManager.InternalOpenMenu` | `private void InternalOpenMenu(GameUI.IngameMenu.IngameMenuPage menuPage)` |
| 0.57 | `ScreenUI.BlueprintTerminal.BlueprintListScreen.HandleSelectBlueprint` | `private void HandleSelectBlueprint(Entities.Config.EntityConfigObject blueprintConfig)` |
| 0.57 | `ScreenUI.CraftingStation.EntityRecipeScreen.HandleSelectProduct` | `private void HandleSelectProduct(Entities.Devices.CraftingStation.CraftingItem craftingItem)` |
| 0.57 | `ScreenUI.LaunchPlatform.ContractsListScreen.HandleSelectContract` | `private void HandleSelectContract(Entities.Contracts.ContractModelBase contract)` |
| 0.57 | `ScreenUI.UpgradeStation.UpgradeListScreen.HandleSelectProduct` | `private void HandleSelectProduct(Entities.Devices.CraftingStation.CraftingItem craftingItem)` |
| 0.55 | `Entities.Devices.CraftingStation.CraftingStationModel.CheckCanCraft` | `public override bool CheckCanCraft(Entities.Devices.CraftingStation.CraftingItem item)` |
| 0.55 | `Entities.Devices.CraftingStation.CraftingStationModelBase.CheckCanCraft` | `public virtual bool CheckCanCraft(Entities.Devices.CraftingStation.CraftingItem item)` |
| 0.55 | `Entities.Devices.MagicCraftingStation.MagicCraftingStationModel.CheckCanCraft` | `public override bool CheckCanCraft(Entities.Devices.CraftingStation.CraftingItem item)` |
| 0.55 | `Entities.Devices.UpgradeStation.UpgradeStationModel.CheckCanCraft` | `public override bool CheckCanCraft(Entities.Devices.CraftingStation.CraftingItem item)` |
| 0.55 | `Entities.GenericInteractable.GenericButtonControl.CanSelect` | `public bool CanSelect(Interaction.HandGrabber _)` |
| 0.55 | `Entities.Tools.Construction.BuildMenuUI.BuildMenuUIController.SelectNextValidOption` | `public void SelectNextValidOption()` |
| 0.55 | `Interaction.Grabbable.CanSelect` | `public bool CanSelect(Interaction.HandGrabber grabber)` |
| 0.55 | `Common.SoundManager.Resume` | `public static void Resume()` |
| 0.55 | `Entities.LevelManager.LoadMainMenu` | `public static Cysharp.Threading.Tasks.UniTask LoadMainMenu()` |
| 0.54 | `Audio.Music.MusicManager.PauseAsync` | `private Cysharp.Threading.Tasks.UniTask PauseAsync(Cysharp.Threading.Tasks.UniTaskCompletionSource completionSource, System.Threading.CancellationToken cancellationToken)` |
| 0.54 | `Common.SoundManager.PauseAudioBusses` | `private static void PauseAudioBusses(bool isPaused)` |
| 0.54 | `Entities.Devices.CraftingStation.CraftingStationModelBase.InternalBeginCraft` | `protected void InternalBeginCraft(Entities.Devices.CraftingStation.CraftingItem item)` |
| 0.54 | `Interaction.GrabberBase.TryBeginGrabHoverTarget` | `protected virtual bool TryBeginGrabHoverTarget()` |
| 0.49 | `Common.VRUI.Controls.VRToggleBorderButton.Select` | `protected virtual void Select()` |
| ... | 9 more | |

