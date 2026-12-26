# Enums

These can be used instead of integers in many functions to make your code more human-readable, and to future-proof your values in case of future versions.

## Sound

The sound enum is the same as the sound's filename, without the `.ogg`, and prefixed with `Sound_`. i.e. `9` and `Sound_1Up` are both the same values.
For the filenames, see the [Sound Reference](/swdx-mod-docs/Theme/Sound/)

## PrimitiveType

Made to work for [CreatePrimitive](globals.md#int-createprimitiveint-primitiveint-parent--0).

| Enum                   | Description                           |
| ---------------------- | ------------------------------------- |
| PrimitiveType_Sphere   | A Sphere with 16 segments             |
| PrimitiveType_Cylinder | A capped Cylinder with 16 segments    |
| PrimitiveType_Tube     | An uncapped Cylinder with 16 segments |
| PrimitiveType_Cube     | A cube                                |
| PrimitiveType_Cone     | A capped Cone with 16 segments        |
| PrimitiveType_Quad     | A flat plane                          |

## Playback

Used to determine the LoopType for animating.

| Enum              | Description                                             |
| ----------------- | ------------------------------------------------------- |
| Playback_Stop     | Stops animation playback                                |
| Playback_Loop     | Loops the animation when the animation is finished      |
| Playback_PingPong | Reverses the animationn when the animation is finished. |
| Playback_OneShot  | Stops animation playback when the animation is finished |

## Mesh

Made for work for LoadModel. Enums in all capitals is used to count totals in a category for `for` loops.

Paths are NOT necessary for LoadModel, but are useful for Object Modding to change the appearance of the mesh for a specific theme/stage.

All model paths are B3D, and end with the extension `.b3d`

| Name                               | Path                                     |
| ---------------------------------- | ---------------------------------------- |
| Mesh_Empty                         | `Objects/Empty`                          |
| Mesh_Quad                          | `Objects/Quad`                           |
| Mesh_Spark                         | `Objects/Shields/SlideSpark`             |
| Mesh_GrindSpark                    | `Objects/GrindSpark`                     |
| Mesh_OmoLap                        | `Objects/Wisps/OmoLap`                   |
| Mesh_JumpBall                      | `Objects/Shields/JumpBall`               |
| Mesh_Stomp                         | `Objects/Shields/Stomp`                  |
| Mesh_StompTrail                    | `Objects/Shields/Stomp2`                 |
| Mesh_Forth                         | `Objects/Shields/Forth`                  |
| Mesh_Razer                         | `Objects/Shields/Razer`                  |
| Mesh_Cube                          | `Objects/Shields/Cube`                   |
| Mesh_Ice                           | `Objects/Shields/Ice`                    |
| Mesh_BoostBarrier                  | `Objects/Shields/BoostBarrier`           |
| Mesh_RealJumpball                  | `Objects/Shields/RealjumpBall`           |
| Mesh_ShieldCyber                   | `Objects/Shields/Monitor/ShieldCyber`    |
| Mesh_ShieldNormal                  | `Objects/Shields/Monitor/ShieldNormal`   |
| Mesh_ShieldInsta                   | `Objects/Shields/InstaShield`            |
| Mesh_ShieldFlame                   | `Objects/Shields/Monitor/ShieldFlame`    |
| Mesh_ShieldBubble                  | `Objects/Shields/Monitor/ShieldBubble`   |
| Mesh_ShieldThunder                 | `Objects/Shields/Monitor/ShieldThunder`  |
| Mesh_ShieldEarth                   | `Objects/Shields/Monitor/ShieldEarth`    |
| Mesh_SuperShield                   | `Objects/Shields/SuperShield`            |
| Mesh_Board                         | `Objects/Monitors/Board`                 |
| Mesh_Glider                        | `Objects/Monitors/Glider`                |
| Mesh_Bike                          | `Objects/Monitors/Bike`                  |
| Mesh_BikeNac                       | `Objects/Monitors/BikeSpc`               |
| Mesh_Kart                          | `Objects/Monitors/Kart`                  |
| Mesh_Bobsleigh                     | `Objects/Monitors/Bobsleigh`             |
| Mesh_PhantomBarrier                | `Objects/Shields/PhantomBarrier`         |
| Mesh_DemoBarrier                   | `Objects/Shields/KnucklesDemo`           |
| Mesh_Tornado1                      | `Objects/Monitors/Tornado`               |
| Mesh_Tornado2                      | `Objects/Monitors/Tornado2`              |
| Mesh_Cyclone                       | `Objects/Monitors/Cyclone`               |
| Mesh_Scanner                       | `Objects/Shields/Scanner`                |
| Mesh_BlackShield1                  | `Objects/Shields/BlackShield1`           |
| Mesh_BlackShield2                  | `Objects/Shields/BlackShield2`           |
| Mesh_Flower                        | `Objects/Bombs/Flower`                   |
| Mesh_CannonShot                    | `Objects/Bombs/cannonshot`               |
| Mesh_Nullify                       | `Objects/Bombs/nullify`                  |
| Mesh_Lazer                         | `Objects/Bombs/Laser`                    |
| Mesh_CubePlatform                  | `Objects/Shields/CubePlatform`           |
| Mesh_HeartBomb                     | `Objects/Bombs/HeartBomb`                |
| Mesh_NinjaStar                     | `Objects/Bombs/NinjaStar`                |
| Mesh_Gum                           | `Objects/Bombs/Gum`                      |
| Mesh_Flamethrow                    | `Objects/Bombs/FireBall`                 |
| Mesh_Spear                         | `Objects/Bombs/Spear`                    |
| Mesh_Boomerang                     | `Objects/Bombs/Boomerang`                |
| Mesh_Dart1                         | `Objects/Bombs/Dart1`                    |
| Mesh_Dart2                         | `Objects/Bombs/Dart2`                    |
| Mesh_Dart3                         | `Objects/Bombs/Dart3`                    |
| Mesh_Bullet                        | `Objects/Bombs/Bullet`                   |
| Mesh_Beam                          | `Objects/Bombs/Beam`                     |
| Mesh_Minion                        | `Objects/Bombs/Minion`                   |
| Mesh_DummyRing                     | `Objects/Rings/DummyRing`                |
| Mesh_ExplosiveBomb                 | `Objects/Bombs/ExplosiveBomb`            |
| Mesh_Blade                         | `Objects/Bombs/Blade`                    |
| Mesh_Stab                          | `Objects/Bombs/Stab`                     |
| Mesh_WaterBlob                     | `Objects/Bombs/WaterBlob`                |
| Mesh_Note1                         | `Objects/Bombs/Note1`                    |
| Mesh_Note2                         | `Objects/Bombs/Note2`                    |
| Mesh_Note3                         | `Objects/Bombs/Note3`                    |
| Mesh_Wind                          | `Objects/Bombs/Wind`                     |
| Mesh_Knife                         | `Objects/Bombs/Knife`                    |
| Mesh_Hurricane                     | `Objects/Bombs/Hurricane`                |
| Mesh_Tire                          | `Objects/Bombs/Tire`                     |
| Mesh_Leaf                          | `Objects/Bombs/Leaf`                     |
| Mesh_Gear                          | `Objects/Bombs/Gear`                     |
| Mesh_EnemyMissile_EggMissile4      | `Objects/Enemies/Egg_Missile4`           |
| Mesh_Kunai                         | `Objects/Bombs/Kunai`                    |
| Mesh_Cork                          | `Objects/Bombs/Cork`                     |
| Mesh_Hookshot                      | `Objects/Bombs/Hookshot`                 |
| Mesh_LockOn                        | `Objects/Bombs/Lock-on`                  |
| Mesh_Emerald                       | `Objects/Emeralds/Emerald`               |
| Mesh_Sol                           | `Objects/Emeralds/Sol`                   |
| Mesh_Ruby                          | `Objects/Rings/RubyMenu`                 |
| Mesh_LifeCam                       | `Objects/Rings/Ring`                     |
| Mesh_EnemyPiece1                   | `Objects/Screws/EnemyPiece1`             |
| Mesh_EnemyPiece2                   | `Objects/Screws/EnemyPiece2`             |
| Mesh_EnemyPiece3                   | `Objects/Screws/EnemyPiece3`             |
| Mesh_EnemyPiece4                   | `Objects/Screws/EnemyPiece4`             |
| Mesh_EnemyPiece5                   | `Objects/Screws/EnemyPiece5`             |
| Mesh_EnemyPiece6                   | `Objects/Screws/EnemyPiece6`             |
| Mesh_EnemyPiece7                   | `Objects/Screws/EnemyPiece7`             |
| Mesh_Point                         | `Objects/Point`                          |
| Mesh_Line                          | `Objects/Line`                           |
| Mesh_Bubble                        | `Objects/Bubble`                         |
| Mesh_Locker                        | `Objects/Locker`                         |
| Mesh_Locker2                       | `Objects/Locker2`                        |
| Mesh_RingThumb                     | `Objects/Rings/WarpThumb`                |
| Mesh_WarpRing                      | `Objects/Rings/Ring`                     |
| Mesh_Timer5                        | `Objects/Rings/Ring`                     |
| Mesh_Timer10                       | `Objects/Rings/Ring`                     |
| Mesh_Timer20                       | `Objects/Rings/Ring`                     |
| Mesh_SpewRing                      | `Objects/Rings/Ring`                     |
| Mesh_Shard                         | `Objects/Rings/Shard`                    |
| Mesh_LightBeam                     | `Objects/Rings/ShardLight`               |
| Mesh_SpewShard                     | `Objects/Rings/Shard`                    |
| Mesh_KunaiCoil                     | `Objects/Bombs/KunaiCoil`                |
| Mesh_Goober                        | `Objects/Bombs/Goober`                   |
| Mesh_Death                         | `Objects/Loading`                        |
| Mesh_Summon                        | `Objects/Shields/Reinforce`              |
| Mesh_EnemyMissile_BuzzMissile1     | `Objects/Enemies/Buzz_Missile1`          |
| Mesh_EnemyMissile_BuzzMissile2     | `Objects/Enemies/Buzz_Missile2`          |
| Mesh_EnemyMissile_ChaserMissile    | `Objects/Enemies/EggChaser_Missile`      |
| Mesh_EnemyMissile_EggMissile1      | `Objects/Enemies/Egg_Missile1`           |
| Mesh_EnemyMissile_EggMissile2      | `Objects/Enemies/Egg_Missile2`           |
| Mesh_EnemyMissile_EggMissile3      | `Objects/Enemies/Egg_Missile3`           |
| Mesh_EnemyMissile_FlapperBomb      | `Objects/Enemies/EggFlapper_Bomb`        |
| Mesh_EnemyMissile_PawnMissile      | `Objects/Enemies/EggPawn_Missile`        |
| Mesh_EnemyMissile_PawnCannon       | `Objects/Enemies/EggCannon_Missile`      |
| Mesh_EnemyMissile_HornetBomb       | `Objects/Enemies/GunHornet_Bomb`         |
| Mesh_EnemyMissile_KikiBomb         | `Objects/Enemies/Kiki_Bomb`              |
| Mesh_EnemyMissile_CrabMissile      | `Objects/Enemies/Crab_Missile`           |
| Mesh_EnemyMissile_SpinyMissile     | `Objects/Enemies/Spiny_Missile`          |
| Mesh_EnemyMissile_MissileBall      | `Objects/Enemies/Missile_Ball`           |
| Mesh_EnemyMissile_MissileGUN       | `Objects/Enemies/Missile_GUN`            |
| Mesh_EnemyMissile_CameronMissile   | `Objects/Enemies/Cameron_Missile`        |
| Mesh_EnemyMissile_LaserMissile     | `Objects/Enemies/Laser_Missile`          |
| Mesh_EnemyMissile_OrbinautBomb     | `Objects/Enemies/Orbinaut_Bomb`          |
| Mesh_EnemyMissile_SlicerSlicer     | `Objects/Enemies/Slicer_Slicer`          |
| Mesh_EnemyMissile_SpikesSpike      | `Objects/Enemies/Spikes_Spike`           |
| Mesh_EnemyMissile_AsteronPoint     | `Objects/Enemies/Asteron_Point`          |
| Mesh_EnemyMissile_MantaBomb        | `Objects/Enemies/Manta_Bomb`             |
| Mesh_EnemyMissile_MadmoleMushroom  | `Objects/Enemies/Madmole_Mushroom`       |
| Mesh_EnemyMissile_TakerSpikeBall   | `Objects/Enemies/Taker_SpikeBall`        |
| Mesh_EnemyMissile_AlienMissile     | `Objects/Enemies/Alien_Missile`          |
| Mesh_EnemyMissile_ExplosionMissile | `Objects/Enemies/Explosion_Missile`      |
| Mesh_EnemyMissile_FCannonMissile   | `Objects/Enemies/FCannonMissile`         |
| Mesh_EnemyMissile_BomberMissile    | `Objects/Enemies/BomberMissile`          |
| Mesh_EnemyMissile_MadnessMissile   | `Objects/Enemies/MetalMadnessMissile`    |
| Mesh_EnemyMissile_MadnessNail      | `Objects/Enemies/MetalMadnessNail`       |
| Mesh_Drive1                        | `ChaoWorld/Drives/Drive1`                |
| Mesh_Drive2                        | `ChaoWorld/Drives/Drive2`                |
| Mesh_Drive3                        | `ChaoWorld/Drives/Drive3`                |
| Mesh_Drive4                        | `ChaoWorld/Drives/Drive4`                |
| Mesh_Drive5                        | `ChaoWorld/Drives/Drive5`                |
| Mesh_Drive6                        | `ChaoWorld/Drives/Drive6`                |
| Mesh_Drive7                        | `ChaoWorld/Drives/Drive7`                |
| Mesh_Drive8                        | `ChaoWorld/Drives/Drive8`                |
| Mesh_Drive9                        | `ChaoWorld/Drives/Drive9`                |
| MESHES_ALWAYSTOTAL                 |                                          |
| Mesh_Omochao                       | `Characters/Omo`                         |
| Mesh_AfterImage                    | `/model/afterimage`                      |
| Mesh_Balloon1                      | `Objects/Balloons/Balloon1`              |
| Mesh_Collectible                   | `Objects/Rings/Collectible`              |
| Mesh_ChaoKey                       | `Objects/Rings/Shard`                    |
| Mesh_Balloon2                      | `Objects/Balloons/Balloon2`              |
| Mesh_Balloon3                      | `Objects/Balloons/Balloon3`              |
| Mesh_Balloon4                      | `Objects/Balloons/Balloon4`              |
| Mesh_JumpPanel                     | `Objects/JumpPanel/JumpPanel`            |
| Mesh_JumpPanel2                    | `Objects/JumpPanel/JumpPanel2`           |
| Mesh_BoxCage                       | `Objects/Boxes/BoxCage`                  |
| Mesh_BoxIron                       | `Objects/Boxes/BoxIron`                  |
| Mesh_BoxMetal                      | `Objects/Boxes/BoxMetal`                 |
| Mesh_BoxWooden                     | `Objects/Boxes/BoxWooden`                |
| Mesh_BoxLightOn                    | `Objects/Boxes/BoxLightOn`               |
| Mesh_BoxLightOff                   | `Objects/Boxes/BoxLightOff`              |
| Mesh_BoxTnt                        | `Objects/Boxes/BoxTnt`                   |
| Mesh_Chest                         | `Objects/Boxes/Chest`                    |
| Mesh_MoonRing                      | `Objects/Rings/Ring`                     |
| Mesh_Ring                          | `Objects/Rings/Ring`                     |
| Mesh_RingWire                      | `Objects/Rings/RingWire`                 |
| Mesh_RedRing                       | `Objects/Rings/RedRing`                  |
| Mesh_RedRingStar                   | `Objects/Rings/RedRingStar`              |
| Mesh_BoxNitro                      | `Objects/Boxes/BoxNitro`                 |
| Mesh_BoxYellow                     | `Objects/Boxes/BoxYellow`                |
| Mesh_CharacterRing                 | `Objects/Rings/CharacterRing`            |
| Mesh_MissionCard                   | `Objects/Rings/MissionCard`              |
| Mesh_BallBumperOn                  | `Objects/Bumpers/BallOn`                 |
| Mesh_BallBumperOff                 | `Objects/Bumpers/BallOff`                |
| Mesh_GroundBumperOn                | `Objects/Bumpers/BumperOn`               |
| Mesh_GroundBumperOff               | `Objects/Bumpers/BumperOff`              |
| Mesh_MetroBumper1                  | `Objects/Bumpers/Metro1`                 |
| Mesh_MetroBumper2                  | `Objects/Bumpers/Metro2`                 |
| Mesh_PlateBumper1                  | `Objects/Bumpers/Plate1`                 |
| Mesh_PlateBumper2                  | `Objects/Bumpers/Plate2`                 |
| Mesh_PlateBumper3                  | `Objects/Bumpers/Plate3`                 |
| Mesh_PlateBumperX                  | `Objects/Bumpers/PlateX`                 |
| Mesh_TriangleBumper                | `Objects/Bumpers/Triangle`               |
| Mesh_Paddle                        | `Objects/Bumpers/Paddle`                 |
| Mesh_Token                         | `Objects/Rings/Token`                    |
| Mesh_Disc                          | `Objects/Rings/Disc`                     |
| Mesh_Paddle2                       | `Objects/Bumpers/Paddle2`                |
| Mesh_Checkpoint                    | `Objects/Checkpoint/Checkpoint`          |
| Mesh_CheckpointB                   | `Objects/Checkpoint/CheckpointB`         |
| Mesh_CheckpointX                   | `Objects/Checkpoint/CheckpointX`         |
| Mesh_Checkpoint2                   | `Objects/Checkpoint/Checkpoint2`         |
| Mesh_Checkpoint2B                  | `Objects/Checkpoint/Checkpoint2B`        |
| Mesh_Checkpoint2X                  | `Objects/Checkpoint/Checkpoint2X`        |
| Mesh_Checkpoint3                   | `Objects/Checkpoint/Checkpoint3`         |
| Mesh_Checkpoint3X                  | `Objects/Checkpoint/Checkpoint3X`        |
| Mesh_Checkpoint3B                  | `Objects/Checkpoint/Checkpoint3B`        |
| Mesh_DashPanel                     | `Objects/Fasteners/DashPanel`            |
| Mesh_DashPanelPads                 | `Objects/Fasteners/DashPanelPads`        |
| Mesh_GrindBooster                  | `Objects/Fasteners/GrindBooster`         |
| Mesh_GrindBoosterPads              | `Objects/Fasteners/GrindBoosterPads`     |
| Mesh_DashRamp                      | `Objects/Fasteners/DashRamp`             |
| Mesh_DashRampPads                  | `Objects/Fasteners/DashRampPads`         |
| Mesh_TrickRamp                     | `Objects/Fasteners/TrickRamp`            |
| Mesh_TrickRampPads                 | `Objects/Fasteners/TrickRampPads`        |
| Mesh_Fan                           | `Objects/Fasteners/Fan`                  |
| Mesh_Gong                          | `Objects/Springs/Gong`                   |
| Mesh_DashHoop                      | `Objects/Hoops/Hoop`                     |
| Mesh_RainbowHoop                   | `Objects/Hoops/Hoop`                     |
| Mesh_Cloud                         | `Objects/Hoops/Cloud`                    |
| Mesh_Pole                          | `Objects/Springs/Pole`                   |
| Mesh_Accelerator                   | `Objects/Fasteners/Accelerator`          |
| Mesh_AcceleratorLight              | `Objects/Fasteners/AcceleratorLight`     |
| Mesh_Invincible                    | `Objects/Monitors/Invincible`            |
| Mesh_Monitor                       | `Objects/Monitors/Monitor`               |
| Mesh_MonitorBalloon                | `Objects/Monitors/MonitorBalloon`        |
| Mesh_Bomb                          | `Objects/Monitors/Bomb`                  |
| Mesh_BoardX                        | `Objects/Monitors/BoardX`                |
| Mesh_GliderX                       | `Objects/Monitors/GliderX`               |
| Mesh_Wings                         | `Objects/Monitors/Wings`                 |
| Mesh_Shoe                          | `Objects/Monitors/Shoe`                  |
| Mesh_Trap                          | `Objects/Monitors/Trap`                  |
| Mesh_Multi                         | `Objects/Monitors/Multi`                 |
| Mesh_BRing5                        | `Objects/Rings/BRing5`                   |
| Mesh_BRing10                       | `Objects/Rings/BRing10`                  |
| Mesh_BRing20                       | `Objects/Rings/BRing20`                  |
| Mesh_Diamond                       | `Objects/Rings/Diamond`                  |
| Mesh_BRing5S                       | `Objects/Rings/BRing5S`                  |
| Mesh_BRing10S                      | `Objects/Rings/BRing10S`                 |
| Mesh_BRing20S                      | `Objects/Rings/BRing20S`                 |
| Mesh_Visual1                       |                                          |
| Mesh_BoxFloat                      | `Objects/Boxes/BoxFloat`                 |
| Mesh_Life                          | `Objects/Rings/Life`                     |
| Mesh_GoalRing                      | `Objects/Rings/GoalRing`                 |
| Mesh_GoalRuby                      | `Objects/Rings/GoalRuby`                 |
| Mesh_EmeraldGoal                   | `Objects/Emeralds/EmeraldGoal`           |
| Mesh_SpikeBall                     | `Objects/Spikes/SpikeBall`               |
| Mesh_SpikeBallCube                 | `Objects/Spikes/SpikeBallCube`           |
| Mesh_SpikeBomb                     | `Objects/Spikes/SpikeBomb`               |
| Mesh_SpikeBar1                     | `Objects/Spikes/SpikeBar1`               |
| Mesh_SpikeBar2                     | `Objects/Spikes/SpikeBar2`               |
| Mesh_SpikeBar3                     | `Objects/Spikes/SpikeBar3`               |
| Mesh_SpikeBarPoles1                | `Objects/Spikes/SpikeBarPoles1`          |
| Mesh_SpikeBarPoles2                | `Objects/Spikes/SpikeBarPoles2`          |
| Mesh_SpikeBarPoles3                | `Objects/Spikes/SpikeBarPoles3`          |
| Mesh_SpikeCrusher                  | `Objects/Spikes/SpikeCrusher`            |
| Mesh_SpikeDrill                    | `Objects/Spikes/SpikeDrill`              |
| Mesh_SpikeDrillCube                | `Objects/Spikes/SpikeDrillCube`          |
| Mesh_SpikeDrillCube2               | `Objects/Spikes/SpikeDrillCube2`         |
| Mesh_SpikeSwing                    | `Objects/Spikes/SpikeSwing`              |
| Mesh_SpikeSwingChain               | `Objects/Spikes/SpikeSwingChain`         |
| Mesh_SpikeSwingBall                | `Objects/Spikes/SpikeSwingBall`          |
| Mesh_SpikeCylinder                 | `Objects/Spikes/SpikeCylinder`           |
| Mesh_SpikeCylinderCube             | `Objects/Spikes/SpikeCylinderCube`       |
| Mesh_Spring                        | `Objects/Springs/Spring`                 |
| Mesh_BSpring                       | `Objects/Springs/BSpring`                |
| Mesh_SpringX                       | `Objects/Springs/SpringX`                |
| Mesh_SpringTrap                    | `Objects/Springs/SpringTrap`             |
| Mesh_SpringTrapX                   | `Objects/Springs/SpringTrapX`            |
| Mesh_SpringThorn                   | `Objects/Springs/SpringThorn`            |
| Mesh_SpringIce                     | `Objects/Springs/SpringIce`              |
| Mesh_SwitchBase                    | `Objects/Springs/SwitchBase`             |
| Mesh_SwitchOn                      | `Objects/Springs/SwitchOn`               |
| Mesh_SwitchOff                     | `Objects/Springs/SwitchOff`              |
| Mesh_SwitchClosedBase              | `Objects/Springs/SwitchClosedBase`       |
| Mesh_SwitchClosedTop               | `Objects/Springs/SwitchClosedTop`        |
| Mesh_SwitchAir                     | `Objects/Springs/SwitchAir`              |
| Mesh_Teleporter                    | `Objects/Springs/Teleporter`             |
| Mesh_Teleporter2                   | `Objects/Springs/Teleporter2`            |
| Mesh_Teleporter3                   | `Objects/Springs/Teleporter3`            |
| Mesh_Teleporter4                   | `Objects/Springs/Teleporter4`            |
| Mesh_TeleporterEnd                 | `Objects/Springs/TeleporterEnd`          |
| Mesh_Transporter                   | `ChaoWorld/BlackMarket/Transporter`      |
| Mesh_Platform                      | `Objects/Springs/Platform`               |
| Mesh_Spout                         | `Objects/Traps/Spout`                    |
| Mesh_ShockBar                      | `Objects/Traps/ShockBar`                 |
| Mesh_LaserV                        | `Objects/Traps/LaserV`                   |
| Mesh_LaserVX                       | `Objects/Traps/LaserVX`                  |
| Mesh_LaserH                        | `Objects/Traps/LaserH`                   |
| Mesh_LaserHX                       | `Objects/Traps/LaserHX`                  |
| Mesh_Laser2V                       | `Objects/Traps/Laser2V`                  |
| Mesh_Laser2VX                      | `Objects/Traps/Laser2VX`                 |
| Mesh_Laser2H                       | `Objects/Traps/Laser2H`                  |
| Mesh_Laser2HX                      | `Objects/Traps/Laser2HX`                 |
| Mesh_Cannon                        | `Objects/Springs/Cannon`                 |
| Mesh_ShieldNormalX                 | `Objects/Shields/ShieldNormalX`          |
| Mesh_ShieldFlameX                  | `Objects/Shields/ShieldFlameX`           |
| Mesh_ShieldBubbleX                 | `Objects/Shields/ShieldBubbleX`          |
| Mesh_ShieldThunderX                | `Objects/Shields/ShieldThunderX`         |
| Mesh_ShieldEarthX                  | `Objects/Shields/ShieldEarthX`           |
| Mesh_Tropical                      | `ChaoWorld/Trees/Tropical`               |
| Mesh_TropicalTrunk                 | `ChaoWorld/Trees/TropicalTrunk`          |
| Mesh_Tropical2                     | `ChaoWorld/Trees/Tropical2`              |
| Mesh_Tropical2Trunk                | `ChaoWorld/Trees/Tropical2Trunk`         |
| Mesh_Tropical3                     | `ChaoWorld/Trees/Tropical3`              |
| Mesh_TrashCan                      | `ChaoWorld/BlackMarket/TrashCan`         |
| Mesh_Sack                          | `ChaoWorld/BlackMarket/Sack`             |
| Mesh_Propeller                     | `Objects/Fasteners/Propeller`            |
| Mesh_Handle                        | `Objects/Fasteners/Handle`               |
| Mesh_Bar                           | `Objects/Fasteners/HorizontalBar`        |
| Mesh_BarX                          | `Objects/Fasteners/HorizontalBarX`       |
| Mesh_Escaper                       | `Objects/Springs/Escaper`                |
| Mesh_Pulley                        | `Objects/Springs/Pulley`                 |
| Mesh_PulleyBase                    | `Objects/Springs/PulleyBase`             |
| Mesh_Rocket                        | `Objects/Springs/Rocket`                 |
| Mesh_RocketBase                    | `Objects/Springs/RocketBase`             |
| Mesh_Elevator                      | `Objects/Springs/Elevator`               |
| Mesh_Explosion                     | `Objects/Traps/Explosion`                |
| Mesh_Rock_brown                    | `Objects/Breakables/Rock_brown`          |
| Mesh_Rock_grey                     | `Objects/Breakables/Rock_grey`           |
| Mesh_Crystal_metal                 | `Objects/Breakables/MadCrystal`          |
| Mesh_Crystal_red                   | `Objects/Breakables/Crystal_red`         |
| Mesh_Crystal_green                 | `Objects/Breakables/Crystal_green`       |
| Mesh_Crystal_blue                  | `Objects/Breakables/Crystal_blue`        |
| Mesh_Icicle1                       | `Objects/Shields/Icicle1`                |
| Mesh_Icicle2                       | `Objects/Shields/Icicle2`                |
| Mesh_IcicleBig1                    | `Objects/Shields/IcicleBig1`             |
| Mesh_IcicleBig2                    | `Objects/Shields/IcicleBig2`             |
| Mesh_IcicleShard1                  | `Objects/Shields/IcicleShard1`           |
| Mesh_IcicleShard2                  | `Objects/Shields/IcicleShard2`           |
| Mesh_IcicleShard3                  | `Objects/Shields/IcicleShard3`           |
| Mesh_IceDecor1                     | `Objects/Shields/IceDecor1`              |
| Mesh_IceDecor2                     | `Objects/Shields/IceDecor2`              |
| Mesh_IceDecorShard1                | `Objects/Shields/IceDecorShard1`         |
| Mesh_IceDecorShard2                | `Objects/Shields/IceDecorShard2`         |
| Mesh_IceDecorShard3                | `Objects/Shields/IceDecorShard3`         |
| Mesh_IceDecorShard4                | `Objects/Shields/IceDecorShard4`         |
| Mesh_IceDecorShard5                | `Objects/Shields/IceDecorShard5`         |
| Mesh_Car_Sedan1                    | `Objects/Monitors/CarSedan1`             |
| Mesh_Car_Sedan2                    | `Objects/Monitors/CarSedan2`             |
| Mesh_Car_Sedan3                    | `Objects/Monitors/CarSedan3`             |
| Mesh_Car_Compact1                  | `Objects/Monitors/CarCompact1`           |
| Mesh_Car_Compact2                  | `Objects/Monitors/CarCompact2`           |
| Mesh_Car_Compact3                  | `Objects/Monitors/CarCompact3`           |
| Mesh_Car_Wagon1                    | `Objects/Monitors/CarWagon1`             |
| Mesh_Car_Wagon2                    | `Objects/Monitors/CarWagon2`             |
| Mesh_Car_Wagon3                    | `Objects/Monitors/CarWagon3`             |
| Mesh_Car_Taxi                      | `Objects/Monitors/CarTaxi`               |
| Mesh_Hint                          | `Objects/Rings/Hint`                     |
| Mesh_Counter1                      | `Objects/Rings/Counter1`                 |
| Mesh_Counter2                      | `Objects/Rings/Counter2`                 |
| Mesh_Counter3                      | `Objects/Rings/Counter3`                 |
| Mesh_Counter4                      | `Objects/Rings/Counter4`                 |
| Mesh_Counter5                      | `Objects/Rings/Counter5`                 |
| Mesh_Sign_speed                    | `Objects/Rings/Sign_speed`               |
| Mesh_Sign_fly                      | `Objects/Rings/Sign_fly`                 |
| Mesh_Sign_power                    | `Objects/Rings/Sign_power`               |
| Mesh_Sign_fall                     | `Objects/Rings/Sign_fall`                |
| Mesh_Sign_up                       | `Objects/Rings/Sign_up`                  |
| Mesh_Sign_down                     | `Objects/Rings/Sign_down`                |
| Mesh_Sign_left                     | `Objects/Rings/Sign_left`                |
| Mesh_Sign_right                    | `Objects/Rings/Sign_right`               |
| Mesh_Sign_homing                   | `Objects/Rings/Sign_homing`              |
| Mesh_Sign_lightdash                | `Objects/Rings/Sign_lightdash`           |
| Mesh_Bell                          | `Objects/Rings/Bell`                     |
| Mesh_Butterfly1                    | `Objects/Visuals/Butterfly1`             |
| Mesh_Butterfly2                    | `Objects/Visuals/Butterfly2`             |
| Mesh_Butterfly3                    | `Objects/Visuals/Butterfly3`             |
| Mesh_Seagull                       | `Objects/Visuals/Seagull`                |
| Mesh_Fish                          | `Objects/Visuals/Fish`                   |
| Mesh_Manta                         | `Objects/Visuals/Manta`                  |
| Mesh_Turtle                        | `Objects/Visuals/Turtle`                 |
| Mesh_Orca                          | `Objects/Visuals/Orca`                   |
| Mesh_Dolphin                       | `Objects/Visuals/Dolphin`                |
| Mesh_Chair                         | `Objects/Visuals/Chair`                  |
| Mesh_Parasol                       | `Objects/Visuals/Parasol`                |
| Mesh_AirBalloon1                   | `Objects/Visuals/AirBalloon1`            |
| Mesh_AirBalloon2                   | `Objects/Visuals/AirBalloon2`            |
| Mesh_AirBalloon3                   | `Objects/Visuals/AirBalloon3`            |
| Mesh_Helicopter                    | `Objects/Visuals/Helicopter`             |
| Mesh_Rainbow                       | `Objects/Visuals/Rainbow`                |
| Mesh_Flicky1                       | `Objects/Flickies/Flicky1`               |
| Mesh_Flicky2                       | `Objects/Flickies/Flicky2`               |
| Mesh_Flicky3                       | `Objects/Flickies/Flicky3`               |
| Mesh_Flicky4                       | `Objects/Flickies/Flicky4`               |
| Mesh_Capsule                       | `Objects/Springs/Capsule`                |
| Mesh_WispBlack                     | `Objects/Wisps/WispBlack`                |
| Mesh_WispBlue                      | `Objects/Wisps/WispBlue`                 |
| Mesh_WispCrimson                   | `Objects/Wisps/WispCrimson`              |
| Mesh_WispCyan                      | `Objects/Wisps/WispCyan`                 |
| Mesh_WispForest                    | `Objects/Wisps/WispForest`               |
| Mesh_WispGray                      | `Objects/Wisps/WispGray`                 |
| Mesh_WispGreen                     | `Objects/Wisps/WispGreen`                |
| Mesh_WispIndigo                    | `Objects/Wisps/WispIndigo`               |
| Mesh_WispIvory                     | `Objects/Wisps/WispIvory`                |
| Mesh_WispMagenta                   | `Objects/Wisps/WispMagenta`              |
| Mesh_WispOrange                    | `Objects/Wisps/WispOrange`               |
| Mesh_WispPink                      | `Objects/Wisps/WispPink`                 |
| Mesh_WispPurple                    | `Objects/Wisps/WispPurple`               |
| Mesh_WispRed                       | `Objects/Wisps/WispRed`                  |
| Mesh_WispViolet                    | `Objects/Wisps/WispViolet`               |
| Mesh_WispWhite                     | `Objects/Wisps/WispWhite`                |
| Mesh_WispYellow                    | `Objects/Wisps/WispYellow`               |
| Mesh_Balloonpiece1                 | `Objects/Balloons/Balloonpiece1`         |
| Mesh_Balloonpiece2                 | `Objects/Balloons/Balloonpiece2`         |
| Mesh_Balloonpiece3                 | `Objects/Balloons/Balloonpiece3`         |
| Mesh_Balloonpiece4                 | `Objects/Balloons/Balloonpiece4`         |
| Mesh_Balloonpiece5                 | `Objects/Balloons/Balloonpiece5`         |
| Mesh_BoxPiece1                     | `Objects/Boxes/BoxPiece1`                |
| Mesh_BoxPiece2                     | `Objects/Boxes/BoxPiece2`                |
| Mesh_BoxPiece3                     | `Objects/Boxes/BoxPiece3`                |
| Mesh_BoxPiece4                     | `Objects/Boxes/BoxPiece4`                |
| Mesh_SpikeBombPiece1               | `Objects/Spikes/SpikeBombPiece1`         |
| Mesh_SpikeBombPiece2               | `Objects/Spikes/SpikeBombPiece2`         |
| Mesh_SpikeCrusherPiece1            | `Objects/Spikes/SpikeCrusherPiece1`      |
| Mesh_SpikeCrusherPiece2            | `Objects/Spikes/SpikeCrusherPiece2`      |
| Mesh_RockChunk1_brown              | `Objects/Breakables/RockChunk1_brown`    |
| Mesh_RockChunk2_brown              | `Objects/Breakables/RockChunk2_brown`    |
| Mesh_RockChunk3_brown              | `Objects/Breakables/RockChunk3_brown`    |
| Mesh_RockChunk1_grey               | `Objects/Breakables/RockChunk1_grey`     |
| Mesh_RockChunk2_grey               | `Objects/Breakables/RockChunk2_grey`     |
| Mesh_RockChunk3_grey               | `Objects/Breakables/RockChunk3_grey`     |
| Mesh_CrystalChunk1_red             | `Objects/Breakables/CrystalChunk1_red`   |
| Mesh_CrystalChunk2_red             | `Objects/Breakables/CrystalChunk2_red`   |
| Mesh_CrystalChunk3_red             | `Objects/Breakables/CrystalChunk3_red`   |
| Mesh_CrystalChunk1_green           | `Objects/Breakables/CrystalChunk1_green` |
| Mesh_CrystalChunk2_green           | `Objects/Breakables/CrystalChunk2_green` |
| Mesh_CrystalChunk3_green           | `Objects/Breakables/CrystalChunk3_green` |
| Mesh_CrystalChunk1_blue            | `Objects/Breakables/CrystalChunk1_blue`  |
| Mesh_CrystalChunk2_blue            | `Objects/Breakables/CrystalChunk2_blue`  |
| Mesh_CrystalChunk3_blue            | `Objects/Breakables/CrystalChunk3_blue`  |
| Mesh_CrystalChunk1_metal           | `Objects/Breakables/MadCrystalChunk1`    |
| Mesh_CrystalChunk2_metal           | `Objects/Breakables/MadCrystalChunk2`    |
| Mesh_CrystalChunk3_metal           | `Objects/Breakables/MadCrystalChunk3`    |
| MESHES_OBJECTSTOTAL                |                                          |
| Mesh_Tree1                         | `Objects/Plants/Tree1`                   |
| Mesh_Tree2                         | `Objects/Plants/Tree2`                   |
| Mesh_Tree3                         | `Objects/Plants/Tree3`                   |
| Mesh_Tree4                         | `Objects/Plants/Tree4`                   |
| Mesh_Tree5                         | `Objects/Plants/Tree5`                   |
| Mesh_Tree6                         | `Objects/Plants/Tree6`                   |
| Mesh_Tree1Trunk                    | `Objects/Plants/Tree1Trunk`              |
| Mesh_Tree2Trunk                    | `Objects/Plants/Tree2Trunk`              |
| Mesh_Tree3Trunk                    | `Objects/Plants/Tree3Trunk`              |
| Mesh_Tree4Trunk                    | `Objects/Plants/Tree4Trunk`              |
| Mesh_Tree5Trunk                    | `Objects/Plants/Tree5Trunk`              |
| Mesh_Tree6Trunk                    | `Objects/Plants/Tree6Trunk`              |
| Mesh_Shrub1                        | `Objects/Plants/Shrub1`                  |
| Mesh_Shrub1Trunk                   | `Objects/Plants/Shrub1Trunk`             |
| Mesh_Shrub2                        | `Objects/Plants/Shrub2`                  |
| Mesh_Shrub3                        | `Objects/Plants/Shrub3`                  |
| Mesh_Shrub4                        | `Objects/Plants/Shrub4`                  |
| Mesh_Shrub4Trunk                   | `Objects/Plants/Shrub4Trunk`             |
| Mesh_Shrub5                        | `Objects/Plants/Shrub5`                  |
| Mesh_Shrub5Trunk                   | `Objects/Plants/Shrub5Trunk`             |
| Mesh_Shrub6                        | `Objects/Plants/Shrub6`                  |
| Mesh_Bush1                         | `Objects/Plants/Bush1`                   |
| Mesh_Bush2                         | `Objects/Plants/Bush2`                   |
| Mesh_Bush3                         | `Objects/Plants/Bush3`                   |
| Mesh_Bush4                         | `Objects/Plants/Bush4`                   |
| Mesh_Bush5                         | `Objects/Plants/Bush5`                   |
| Mesh_Bush6                         | `Objects/Plants/Bush6`                   |
| Mesh_Grass1                        | `Objects/Plants/Grass1`                  |
| Mesh_Grass2                        | `Objects/Plants/Grass2`                  |
| Mesh_Grass3                        | `Objects/Plants/Grass3`                  |
| Mesh_Grass4                        | `Objects/Plants/Grass4`                  |
| Mesh_Grass5                        | `Objects/Plants/Grass5`                  |
| Mesh_Grass6                        | `Objects/Plants/Grass6`                  |
| Mesh_Grass7                        | `Objects/Plants/Grass7`                  |
| Mesh_Grass8                        | `Objects/Plants/Grass8`                  |
| Mesh_Grass9                        | `Objects/Plants/Grass9`                  |
| Mesh_Grass10                       | `Objects/Plants/Grass10`                 |
| Mesh_Tree1Sakura                   | `Objects/Plants/Tree1Sakura`             |
| Mesh_Tree2Sakura                   | `Objects/Plants/Tree2Sakura`             |
| Mesh_Tree3Sakura                   | `Objects/Plants/Tree3Sakura`             |
| Mesh_Tree4Sakura                   | `Objects/Plants/Tree4Sakura`             |
| Mesh_Tree5Sakura                   | `Objects/Plants/Tree5Sakura`             |
| Mesh_Tree6Sakura                   | `Objects/Plants/Tree6Sakura`             |
| Mesh_Palm1                         | `Objects/Plants/Palm1`                   |
| Mesh_Palm2                         | `Objects/Plants/Palm2`                   |
| Mesh_Palm3                         | `Objects/Plants/Palm3`                   |
| Mesh_Palm4                         | `Objects/Plants/Palm4`                   |
| Mesh_Palm1Trunk                    | `Objects/Plants/Palm1Trunk`              |
| Mesh_Palm2Trunk                    | `Objects/Plants/Palm2Trunk`              |
| Mesh_Palm3Trunk                    | `Objects/Plants/Palm3Trunk`              |
| Mesh_Palm4Trunk                    | `Objects/Plants/Palm4Trunk`              |
| Mesh_WildPalm1                     | `Objects/Plants/WildPalm1`               |
| Mesh_WildPalm2                     | `Objects/Plants/WildPalm2`               |
| Mesh_WildPalm3                     | `Objects/Plants/WildPalm3`               |
| Mesh_WildPalm4                     | `Objects/Plants/WildPalm4`               |
| Mesh_WildPalm5                     | `Objects/Plants/WildPalm5`               |
| Mesh_WildPalm6                     | `Objects/Plants/WildPalm6`               |
| Mesh_WildPalm1Trunk                | `Objects/Plants/WildPalm1Trunk`          |
| Mesh_WildPalm2Trunk                | `Objects/Plants/WildPalm2Trunk`          |
| Mesh_WildPalm3Trunk                | `Objects/Plants/WildPalm3Trunk`          |
| Mesh_WildPalm4Trunk                | `Objects/Plants/WildPalm4Trunk`          |
| Mesh_WildPalm5Trunk                | `Objects/Plants/WildPalm5Trunk`          |
| Mesh_WildPalm6Trunk                | `Objects/Plants/WildPalm6Trunk`          |
| Mesh_Flower1                       | `Objects/Plants/Flower1`                 |
| Mesh_Flower2                       | `Objects/Plants/Flower2`                 |
| Mesh_Flower3                       | `Objects/Plants/Flower3`                 |
| Mesh_Flower4                       | `Objects/Plants/Flower4`                 |
| Mesh_Flower5                       | `Objects/Plants/Flower5`                 |
| Mesh_Tree1Snowy                    | `Objects/Plants/Tree1Snowy`              |
| Mesh_Tree2Snowy                    | `Objects/Plants/Tree2Snowy`              |
| Mesh_Tree3Snowy                    | `Objects/Plants/Tree3Snowy`              |
| Mesh_Tree4Snowy                    | `Objects/Plants/Tree4Snowy`              |
| Mesh_Tree5Snowy                    | `Objects/Plants/Tree5Snowy`              |
| Mesh_Tree6Snowy                    | `Objects/Plants/Tree6Snowy`              |
| Mesh_Vine1                         | `Objects/Plants/Vine1`                   |
| Mesh_DryTree1Trunk                 | `Objects/Plants/DryTree1Trunk`           |
| Mesh_DryTree2Trunk                 | `Objects/Plants/DryTree2Trunk`           |
| Mesh_DryTree3Trunk                 | `Objects/Plants/DryTree3Trunk`           |
| Mesh_Adabat1                       | `Objects/Plants/Adabat1`                 |
| Mesh_Adabat2                       | `Objects/Plants/Adabat2`                 |
| Mesh_Adabat3                       | `Objects/Plants/Adabat3`                 |
| Mesh_Adabat4                       | `Objects/Plants/Adabat4`                 |
| Mesh_Adabat5                       | `Objects/Plants/Adabat5`                 |
| Mesh_Adabat3Trunk                  | `Objects/Plants/Adabat3Trunk`            |
| Mesh_Adabat4Trunk                  | `Objects/Plants/Adabat4Trunk`            |
| Mesh_Adabat5Trunk                  | `Objects/Plants/Adabat5Trunk`            |
| MESHES_PLANTSTOTAL                 |                                          |
| Mesh_Enemy_Man                     | `Objects/Enemies/Man`                    |
| Mesh_Enemy_Nightmare               | `Objects/Enemies/Nightmare`              |
| Mesh_Enemy_Nightmare2              | `Objects/Enemies/Nightmare2`             |
| Mesh_Enemy_AeroCannon              | `Objects/Enemies/AeroCannon`             |
| Mesh_Enemy_BuzzBomber              | `Objects/Enemies/BuzzBomber`             |
| Mesh_Enemy_Buzzer                  | `Objects/Enemies/Buzzer`                 |
| Mesh_Enemy_CaterkillerBody         | `Objects/Enemies/CaterkillerBody`        |
| Mesh_Enemy_CaterkillerBase         | `Objects/Enemies/CaterkillerBase`        |
| Mesh_Enemy_Caterkiller             | `Objects/Enemies/Caterkiller`            |
| Mesh_Enemy_Sweeper                 | `Objects/Enemies/Sweeper`                |
| Mesh_Enemy_Chopper                 | `Objects/Enemies/Chopper`                |
| Mesh_Enemy_Crabmeat                | `Objects/Enemies/Crabmeat`               |
| Mesh_Enemy_Chaser                  | `Objects/Enemies/EggChaser`              |
| Mesh_Enemy_Fighter                 | `Objects/Enemies/EggFighter`             |
| Mesh_Enemy_Flapper                 | `Objects/Enemies/EggFlapper`             |
| Mesh_Enemy_FlapperGun              | `Objects/Enemies/EggFlapperGun`          |
| Mesh_Enemy_FlapperBomb             | `Objects/Enemies/EggFlapperBomb`         |
| Mesh_Enemy_FlapperNeedle           | `Objects/Enemies/EggFlapperNeedle`       |
| Mesh_Enemy_PawnGun                 | `Objects/Enemies/EggPawnGun`             |
| Mesh_Enemy_PawnCannon              | `Objects/Enemies/EggFlapper_Gun`         |
| Mesh_Enemy_PawnSword               | `Objects/Enemies/EggPawnSword`           |
| Mesh_Enemy_PawnShield              | `Objects/Enemies/EggPawnShield`          |
| Mesh_Enemy_Pawn                    | `Objects/Enemies/EggPawn`                |
| Mesh_Enemy_Grabber                 | `Objects/Enemies/Grabber`                |
| Mesh_Enemy_Beetle                  | `Objects/Enemies/GunBeetle`              |
| Mesh_Enemy_BeetleMono              | `Objects/Enemies/GunBeetleMono`          |
| Mesh_Enemy_BeetleSpark             | `Objects/Enemies/GunBeetleSpark`         |
| Mesh_Enemy_BeetleSpring            | `Objects/Enemies/GunBeetleSpring`        |
| Mesh_Enemy_BeetleGun               | `Objects/Enemies/GunBeetleGun`           |
| Mesh_Enemy_ArtificialChaos         | `Objects/Enemies/ArtificialChaos`        |
| Mesh_Enemy_ArtificialChaos2        | `Objects/Enemies/ArtificialChaos2`       |
| Mesh_Enemy_Inactive                | `Objects/Enemies/Inactive`               |
| Mesh_Enemy_EggGunner               | `Objects/Enemies/EggGunner`              |
| Mesh_Enemy_Hornet                  | `Objects/Enemies/GunHornet`              |
| Mesh_Enemy_HunterShield            | `Objects/Enemies/GunHunterShield`        |
| Mesh_Enemy_Hunter                  | `Objects/Enemies/GunHunter`              |
| Mesh_Enemy_Rhino                   | `Objects/Enemies/GunRhino`               |
| Mesh_Enemy_RhinoSpikes             | `Objects/Enemies/GunRhinoSpikes`         |
| Mesh_Enemy_Jaws                    | `Objects/Enemies/Jaws`                   |
| Mesh_Enemy_Kiki                    | `Objects/Enemies/Kiki`                   |
| Mesh_Enemy_CopSpeeder              | `Objects/Enemies/CopSpeeder`             |
| Mesh_Enemy_CopRacer1               | `Objects/Enemies/CopRacer1`              |
| Mesh_Enemy_CopRacer2               | `Objects/Enemies/CopRacer2`              |
| Mesh_Enemy_CopRacer3               | `Objects/Enemies/CopRacer3`              |
| Mesh_Enemy_CopRacer4               | `Objects/Enemies/CopRacer4`              |
| Mesh_Enemy_CopRacer5               | `Objects/Enemies/CopRacer5`              |
| Mesh_Enemy_CopRacer6               | `Objects/Enemies/CopRacer6`              |
| Mesh_Enemy_CopRacer1Car            | `Objects/Enemies/CopRacerCar1`           |
| Mesh_Enemy_CopRacer2Car            | `Objects/Enemies/CopRacerCar2`           |
| Mesh_Enemy_CopRacer3Car            | `Objects/Enemies/CopRacerCar3`           |
| Mesh_Enemy_CopRacer4Car            | `Objects/Enemies/CopRacerCar4`           |
| Mesh_Enemy_CopRacer5Car            | `Objects/Enemies/CopRacerCar5`           |
| Mesh_Enemy_CopRacer6Car            | `Objects/Enemies/CopRacerCar6`           |
| Mesh_Enemy_Motobug                 | `Objects/Enemies/Motobug`                |
| Mesh_Enemy_Spana                   | `Objects/Enemies/Spana`                  |
| Mesh_Enemy_Spina                   | `Objects/Enemies/Spina`                  |
| Mesh_Enemy_Spuna                   | `Objects/Enemies/Spuna`                  |
| Mesh_Enemy_Spona                   | `Objects/Enemies/Spona`                  |
| Mesh_Enemy_Spiny                   | `Objects/Enemies/Spiny`                  |
| Mesh_Enemy_EggRobo                 | `Objects/Enemies/EggRobo`                |
| Mesh_Enemy_EggRoboGun              | `Objects/Enemies/EggRoboGun`             |
| Mesh_Enemy_Cameron                 | `Objects/Enemies/Cameron`                |
| Mesh_Enemy_CameronGun              | `Objects/Enemies/CameronGun`             |
| Mesh_Enemy_Klagen                  | `Objects/Enemies/Klagen`                 |
| Mesh_Enemy_Orbinaut1               | `Objects/Enemies/Orbinaut1`              |
| Mesh_Enemy_Orbinaut2               | `Objects/Enemies/Orbinaut2`              |
| Mesh_Enemy_Orbinaut3               | `Objects/Enemies/Orbinaut3`              |
| Mesh_Enemy_Orbinaut4               | `Objects/Enemies/Orbinaut4`              |
| Mesh_Enemy_Orbinaut5               | `Objects/Enemies/Orbinaut5`              |
| Mesh_Enemy_Orbinaut6               | `Objects/Enemies/Orbinaut6`              |
| Mesh_Enemy_Typhoon1                | `Objects/Enemies/Typhoon1`               |
| Mesh_Enemy_Typhoon2                | `Objects/Enemies/Typhoon2`               |
| Mesh_Enemy_Anton                   | `Objects/Enemies/Anton`                  |
| Mesh_Enemy_Aquis                   | `Objects/Enemies/Aquis`                  |
| Mesh_Enemy_Bombie                  | `Objects/Enemies/Bombie`                 |
| Mesh_Enemy_Newtron                 | `Objects/Enemies/Newtron`                |
| Mesh_Enemy_Penguinator             | `Objects/Enemies/Penguinator`            |
| Mesh_Enemy_Slicer                  | `Objects/Enemies/Slicer`                 |
| Mesh_Enemy_SnailBlaster            | `Objects/Enemies/SnailBlaster`           |
| Mesh_Enemy_Spikes                  | `Objects/Enemies/Spikes`                 |
| Mesh_Enemy_Asteron                 | `Objects/Enemies/Asteron`                |
| Mesh_Enemy_Batbot                  | `Objects/Enemies/Batbot`                 |
| Mesh_Enemy_Bubbles                 | `Objects/Enemies/Bubbles`                |
| Mesh_Enemy_Bubbles2                | `Objects/Enemies/Bubbles2`               |
| Mesh_Enemy_Steelion                | `Objects/Enemies/Steelion`               |
| Mesh_Enemy_Boo                     | `Objects/Enemies/Boo`                    |
| Mesh_Enemy_Ghost                   | `Objects/Enemies/Ghost`                  |
| Mesh_Enemy_Balkiry                 | `Objects/Enemies/Balkiry`                |
| Mesh_Enemy_Burrobot                | `Objects/Enemies/Burrobot`               |
| Mesh_Enemy_Crawl                   | `Objects/Enemies/Crawl`                  |
| Mesh_Enemy_Dragonfly               | `Objects/Enemies/Dragonfly`              |
| Mesh_Enemy_MadmoleBody             | `Objects/Enemies/MadmoleBody`            |
| Mesh_Enemy_MadmoleBase             | `Objects/Enemies/MadmoleBase`            |
| Mesh_Enemy_Madmole                 | `Objects/Enemies/Madmole`                |
| Mesh_Enemy_Manta                   | `Objects/Enemies/Manta`                  |
| Mesh_Enemy_MushmeanieBody          | `Objects/Enemies/MushmeanieBody`         |
| Mesh_Enemy_MushmeanieHat           | `Objects/Enemies/MushmeanieHat`          |
| Mesh_Enemy_Mushmeanie              | `Objects/Enemies/Mushmeanie`             |
| Mesh_Enemy_Octus                   | `Objects/Enemies/Octus`                  |
| Mesh_Enemy_Patabata                | `Objects/Enemies/Patabata`               |
| Mesh_Enemy_Zoomer                  | `Objects/Enemies/Zoomer`                 |
| Mesh_Enemy_Biter                   | `Objects/Enemies/Biter`                  |
| Mesh_Enemy_Crawler                 | `Objects/Enemies/Crawler`                |
| Mesh_Enemy_Taker                   | `Objects/Enemies/Taker`                  |
| Mesh_Enemy_E1000                   | `Objects/Enemies/E1000`                  |
| Mesh_Enemy_E2000                   | `Objects/Enemies/E2000`                  |
| Mesh_Enemy_BallHog                 | `Objects/Enemies/BallHog`                |
| Mesh_Enemy_Rhinotank               | `Objects/Enemies/Rhinotank`              |
| Mesh_Enemy_TechnoSqueek            | `Objects/Enemies/TechnoSqueek`           |
| Mesh_Enemy_BlackLeech              | `Objects/Enemies/BlackLeech`             |
| Mesh_Enemy_BlackOakSword           | `Objects/Enemies/BlackOakSword`          |
| Mesh_Enemy_BlackOak                | `Objects/Enemies/BlackOak`               |
| Mesh_Enemy_BlackWarriorGun1        | `Objects/Enemies/BlackWarriorGun1`       |
| Mesh_Enemy_BlackWarriorGun2        | `Objects/Enemies/BlackWarriorGun2`       |
| Mesh_Enemy_BlackWarrior            | `Objects/Enemies/BlackWarrior`           |
| Mesh_Enemy_BlackWing               | `Objects/Enemies/BlackWing`              |
| Mesh_Enemy_DarkBat                 | `Objects/Enemies/Dark Bat`               |
| Mesh_Enemy_DarkBat2                | `Objects/Enemies/Dark Bat2`              |
| Mesh_Enemy_Soldier                 | `Objects/Enemies/Soldier`                |
| Mesh_Enemy_Soldier2                | `Objects/Enemies/Soldier2`               |
| Mesh_Enemy_SoldierGun              | `Objects/Enemies/SoldierGun`             |
| Mesh_Enemy_CatakillerJr            | `Objects/Enemies/CatakillerJr`           |
| Mesh_Enemy_Cluckoid                | `Objects/Enemies/Cluckoid`               |
| Mesh_Enemy_Mantis                  | `Objects/Enemies/Mantis`                 |
| Mesh_Enemy_Nebula                  | `Objects/Enemies/Nebula`                 |
| Mesh_Enemy_Roller                  | `Objects/Enemies/Roller`                 |
| Mesh_Enemy_SheepFluff              | `Objects/Enemies/SheepFluff`             |
| Mesh_Enemy_Sheep                   | `Objects/Enemies/Sheep`                  |
| Mesh_Enemy_Snowy                   | `Objects/Enemies/Snowy`                  |
| Mesh_Enemy_Splats                  | `Objects/Enemies/Splats`                 |
| Mesh_Enemy_Toxomister              | `Objects/Enemies/Toxomister`             |
| Mesh_Enemy_Sprinkler               | `Objects/Enemies/Sprinkler`              |
| Mesh_Enemy_DoomsEye                | `Objects/Enemies/DoomsEye`               |
| Mesh_Enemy_HammerHammer            | `Objects/Enemies/EggHammerHammer`        |
| Mesh_Enemy_HammerShield            | `Objects/Enemies/EggHammerShield`        |
| Mesh_Enemy_Hammer                  | `Objects/Enemies/EggHammer`              |
| Mesh_Enemy_Witch1                  | `Objects/Enemies/EggWitch1`              |
| Mesh_Enemy_Witch2                  | `Objects/Enemies/EggWitch2`              |
| Mesh_Enemy_FCannon1                | `Objects/Enemies/FCannon1`               |
| Mesh_Enemy_FCannon2                | `Objects/Enemies/FCannon2`               |
| Mesh_Enemy_FCannon3                | `Objects/Enemies/FCannon3`               |
| Mesh_Enemy_Bomber1                 | `Objects/Enemies/Bomber1`                |
| Mesh_Enemy_Bomber2                 | `Objects/Enemies/Bomber2`                |
| Mesh_Boss_EggMobile                | `Objects/Enemies/EggMobile`              |
| Mesh_Boss_EggMobileNega            | `Objects/Enemies/EggMobileNega`          |
| Mesh_Boss_Betamk2                  | `Objects/Enemies/Betamk2`                |
| Mesh_Boss_MechaSonic               | `Objects/Enemies/MechaSonic`             |
| Mesh_Boss_MechaSonicS              | `Objects/Enemies/MechaSonicS`            |
| Mesh_Boss_RoboSonic                | `Objects/Enemies/RoboSonic`              |
| Mesh_Boss_MetalMadness             | `Objects/Enemies/MetalMadness`           |
| Mesh_Boss_MetalMadness_Tail        | `Objects/Enemies/MetalMadnessTail`       |
| Mesh_Boss_MetalMadness_Weakpoint   | `Objects/Enemies/MetalMadnessWeakspot`   |
| Mesh_Boss_MetalMadness_Hitbox      |                                          |
| Mesh_Boss_EggMobile_Shield         | `Objects/Shields/EggMobileShield`        |
| Mesh_Boss_BetaRainbow              | `Objects/Enemies/BetaRainbow`            |
| MESHES_ENEMIESTOTAL                |                                          |
| Mesh_Axes                          | `Objects/Axes`                           |
| Mesh_Breeder                       | `ChaoWorld/Cocoons/Breeder`              |
| Mesh_Whistle                       | `ChaoWorld/BlackMarket/Whistle`          |
| Mesh_Petter                        | `ChaoWorld/BlackMarket/Petter`           |
| MESHES_TOTAL                       |                                          |

## Button

Used with input checks and control-tip functions.

| Name |
| ---- |
| `BUTTON_UP` |
| `BUTTON_DOWN` |
| `BUTTON_LEFT` |
| `BUTTON_RIGHT` |
| `BUTTON_CHANGE` |
| `BUTTON_JUMP` |
| `BUTTON_ROLL` |
| `BUTTON_DRIFT` |
| `BUTTON_SKILL1` |
| `BUTTON_SKILL2` |
| `BUTTON_SKILL3` |
| `BUTTON_SKILLX` |
| `BUTTON_INTERACT` |
| `BUTTON_START` |
| `BUTTON_BACK` |
| `BUTTON_CAM_LEFT` |
| `BUTTON_CAM_RIGHT` |
| `BUTTON_CAM_CENTER` |
| `BUTTON_MOUSECAM_UP` |
| `BUTTON_MOUSECAM_DOWN` |
| `BUTTON_MOUSECAM_LEFT` |
| `BUTTON_MOUSECAM_RIGHT` |
| `BUTTON_MOUSECAM_ZOOMIN` |
| `BUTTON_MOUSECAM_ZOOMOUT` |

## PlayAnim

Animation sequence identifiers used by `AnimateEntity`.

| Name |
| ---- |
| `PLAYANIM_IDLE` |
| `PLAYANIM_WAIT` |
| `PLAYANIM_WALK` |
| `PLAYANIM_JOG` |
| `PLAYANIM_RUN` |
| `PLAYANIM_MACHRUN` |
| `PLAYANIM_SPIN` |
| `PLAYANIM_JUMP` |
| `PLAYANIM_CHARGE` |
| `PLAYANIM_ROLL` |
| `PLAYANIM_FALL` |
| `PLAYANIM_FALLFAST` |
| `PLAYANIM_FORWARD` |
| `PLAYANIM_UP` |
| `PLAYANIM_FLOAT` |
| `PLAYANIM_BRAKE` |
| `PLAYANIM_HURT` |
| `PLAYANIM_DEAD` |
| `PLAYANIM_DEADFALL` |
| `PLAYANIM_GRIND` |
| `PLAYANIM_GRINDSWITCH` |
| `PLAYANIM_GRINDFAST` |
| `PLAYANIM_SKYDIVE` |
| `PLAYANIM_SKYDIVEFAST` |
| `PLAYANIM_CARRYIDLE` |
| `PLAYANIM_CARRYWALK` |
| `PLAYANIM_CARRYJUMP` |
| `PLAYANIM_HOLD1` |
| `PLAYANIM_HOLD2` |
| `PLAYANIM_DRIFTL` |
| `PLAYANIM_DRIFTR` |
| `PLAYANIM_STOMP` |
| `PLAYANIM_LAND` |
| `PLAYANIM_TRANSFORM` |
| `PLAYANIM_TRICK` |
| `PLAYANIM_VEHICLE` |
| `PLAYANIM_BOARD` |
| `PLAYANIM_BOARDFALL` |
| `PLAYANIM_BOARDL` |
| `PLAYANIM_BOARDR` |
| `PLAYANIM_VICTORY` |
| `PLAYANIM_VICTORYLOOP` |
| `PLAYANIM_FLY` |
| `PLAYANIM_GLIDE` |
| `PLAYANIM_CLIMB` |
| `PLAYANIM_CLIMBIDLE` |
| `PLAYANIM_POSTHOM` |
| `PLAYANIM_POSTHOM2` |
| `PLAYANIM_POSTHOM3` |
| `PLAYANIM_THROW` |
| `PLAYANIM_THROW2` |
| `PLAYANIM_THROWAIR` |
| `PLAYANIM_THROWAIR2` |
| `PLAYANIM_KICK` |
| `PLAYANIM_KICK2` |
| `PLAYANIM_KICK3` |
| `PLAYANIM_KICKAIR` |
| `PLAYANIM_KICKAIR2` |
| `PLAYANIM_PUNCH1` |
| `PLAYANIM_PUNCH2` |
| `PLAYANIM_PUNCH3` |
| `PLAYANIM_PUNCHAIR` |
| `PLAYANIM_PUNCHAIR2` |

## VolumeType

Used by [Sound](sound.md) as the volume category. These can be used for volume parameters to determine which volume slider an added sound obeys.

| Name | Value |
| ---- | ----- |
| `VOLUMETYPE_SOUND` | 1 |
| `VOLUMETYPE_VOICE` | 2 |
| `VOLUMETYPE_MUSIC` | 3 |
| `VOLUMETYPE_AMBIENT` | 4 |

## BombEnum

Identifies bomb and projectile types used by the Bomb API. See [Bomb](bomb.md) for how to use them.

| Name |
| ---- |
| `BOMB_HITBOX` |
| `BOMB_BOX` |
| `BOMB_BULLET` |
| `BOMB_BULLET2` |
| `BOMB_BULLET3` |
| `BOMB_BULLET4` |
| `BOMB_SPEAR` |
| `BOMB_SPEARWATER` |
| `BOMB_BOOMERANG` |
| `BOMB_NOTE` |
| `BOMB_BLOB` |
| `BOMB_FLAME` |
| `BOMB_PSYCHIC` |
| `BOMB_ROCKET` |
| `BOMB_TYPHOON` |
| `BOMB_BUBBLES` |
| `BOMB_PUNCH` |
| `BOMB_PUNCHCHO` |
| `BOMB_POWER` |
| `BOMB_MINION` |
| `BOMB_GUM` |
| `BOMB_ICE` |
| `BOMB_SHOCK` |
| `BOMB_CHEESE` |
| `BOMB_FROGGY` |
| `BOMB_CANNONSHOT` |
| `BOMB_HANDBLADE` |
| `BOMB_RING` |
| `BOMB_HEART` |
| `BOMB_NULLIFY` |
| `BOMB_HIJACK` |
| `BOMB_FLOWER` |
| `BOMB_FLOWER2` |
| `BOMB_FLOWER3` |
| `BOMB_BOMB` |
| `BOMB_BLADE` |
| `BOMB_SHOT` |
| `BOMB_CURSE` |
| `BOMB_DART` |
| `BOMB_EXPLOSIVE` |
| `BOMB_BEAM` |
| `BOMB_WIND` |
| `BOMB_FIREBALL` |
| `BOMB_BIGBOMB` |
| `BOMB_KNIFE` |
| `BOMB_HURRICANE` |
| `BOMB_TIRE` |
| `BOMB_LEAF` |
| `BOMB_ORB` |
| `BOMB_GEAR` |
| `BOMB_ROCK` |
| `BOMB_JUSTICE` |
| `BOMB_HOOKSHOT` |
| `BOMB_CUBETRAIL` |
| `BOMB_BELLYFLOP` |
| `BOMB_FLAMETHROW` |
| `BOMB_LAUNCH` |
| `BOMB_MINIMISSILE` |
| `BOMB_STAB` |
| `BOMB_STAB2` |
| `BOMB_LASER` |
| `BOMB_CORK` |
| `BOMB_REINFORCE` |
| `BOMBS_TOTAL` |

`-1` and `-2` are used by the game for objects thrown by the player, and don't have a name.

## Actions

This is used for player actions.

| Name               | Description |
| ------------------ | ----------- |
| ACTION_DEBUG       |             |
| ACTION_CHAORACE    |             |
| ACTION_VICTORY     |             |
| ACTION_COMMON      |             |
| ACTION_JUMP        |             |
| ACTION_HOP         |             |
| ACTION_LAND        |             |
| ACTION_FALL        |             |
| ACTION_JUMPFALL    |             |
| ACTION_CHARGE      |             |
| ACTION_ROLL        |             |
| ACTION_DRIFT       |             |
| ACTION_UP          |             |
| ACTION_FWD         |             |
| ACTION_PANEL       |             |
| ACTION_PANEL2      |             |
| ACTION_PANEL3      |             |
| ACTION_JUMPDASH    |             |
| ACTION_HOMING      |             |
| ACTION_FLY         |             |
| ACTION_GLIDE       |             |
| ACTION_DOUBLEJUMP  |             |
| ACTION_DOUBLEJUMPS |             |
| ACTION_LEVITATE    |             |
| ACTION_STOMP       |             |
| ACTION_HURT        |             |
| ACTION_DIE         |             |
| ACTION_FLOAT       |             |
| ACTION_SLOWGLIDE   |             |
| ACTION_SPRINT      |             |
| ACTION_GRIND       |             |
| ACTION_CLIMB       |             |
| ACTION_WALLRUN     |             |
| ACTION_BUMPED      |             |
| ACTION_HOVER       |             |
| ACTION_GRABBED     |             |
| ACTION_THROW       |             |
| ACTION_LIGHTDASH   |             |
| ACTION_SHOOT       |             |
| ACTION_PUNCH       |             |
| ACTION_THRUST      |             |
| ACTION_SWIPE       |             |
| ACTION_UPPERCUT    |             |
| ACTION_CLAW        |             |
| ACTION_FULLFALL    |             |
| ACTION_FLUTTER     |             |
| ACTION_BUOY        |             |
| ACTION_PSYCHO      |             |
| ACTION_TURN        |             |
| ACTION_SOAR        |             |
| ACTION_SOARFLAP    |             |
| ACTION_CARRY       |             |
| ACTION_DIVE        |             |
| ACTION_SLEET       |             |
| ACTION_CANNON      |             |
| ACTION_CANNON2     |             |
| ACTION_CANNON3     |             |
| ACTION_SPIRIT      |             |
| ACTION_EMP         |             |
| ACTION_CYMBAL      |             |
| ACTION_CARRYJUMP   |             |
| ACTION_CARRYTHROWN |             |
| ACTION_SHAKETREE   |             |
| ACTION_HOLD        |             |
| ACTION_HOLD2       |             |
| ACTION_BOARD       |             |
| ACTION_BOARDJUMP   |             |
| ACTION_BOARDDRIFT  |             |
| ACTION_BOARDFALL   |             |
| ACTION_BOARDTRICK  |             |
| ACTION_TRANSFORM   |             |
| ACTION_RIVALDIE    |             |
| ACTION_GATLING     |             |
| ACTION_SHOOTHOVER  |             |
| ACTION_SKYDIVE     |             |
| ACTION_GLIDER      |             |
| ACTION_CAR         |             |
| ACTION_CARFALL     |             |
| ACTION_CARDRIFT    |             |
| ACTION_CARTRICK    |             |
| ACTION_FREEZE      |             |
| ACTION_PSYCHOED    |             |
| ACTION_HOOKSHOT    |             |
| ACTION_SINK        |             |
| ACTION_BELLYFLOP   |             |
| ACTION_PUDDLE      |             |
| ACTION_VICTORYHOLD |             |
| ACTION_TORNADO     |             |
| ACTION_TRICK       |             |
| ACTION_POSTHOM     |             |
| ACTION_LIGHTATTACK |             |
| ACTION_ANIMTEST    |             |
| ACTION_DEMODASH    |             |
| ACTION_STAB        |             |
| ACTION_SCREWKICK   |             |
| ACTION_SPREAD      |             |
| ACTION_DIEHURT     |             |
| ACTION_BLAZETRICK  |             |
| ACTION_MOVE        |             |
| ACTION_FREEFLIGHT  |             |
| ACTION_FLYDRIFT    |             |
| ACTION_LONGJUMP    |             |
| ACTION_SLEUTH      |             |
| ACTION_HIGHJUMP    |             |
| ACTION_SLAM        |             |
| ACTION_CHARGEPUNCH |             |
| ACTION_LONGPUNCH   |             |
| ACTION_SUMMON      |             |
| ACTION_HIJACK      |             |
| ACTION_VACUUM      |             |
| ACTIONS_TOTAL      |             |
