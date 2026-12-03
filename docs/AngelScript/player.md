# Player

The `Player` type represents a playable character or rival in the active stage. Character scripts receive a `Player@` through the `CharacterMod` callbacks.

```c++
class GenericCamSetup : CharacterMod
{
    GenericCamSetup(){}
    void JumpAction(Player @player, int force = 0) {}
    void SkillAction1(Player @player, int force = 0) {}
    void SkillAction2(Player @player, int force = 0) {}
    void OnActionInitiate(Player @player, int action, float subtype = 0.0) {}
    void SkillAction3(Player @player, int force = 0) {}
    void SetFlags(Player @player) {}
    void AnimationController(Player @player) {
        if ((player.anim.id == PLAYANIM_VICTORY) or (player.anim.id == PLAYANIM_VICTORYLOOP)) {
             (player.no == 1.0) {player.OverrideCamera();}
        } else {
            SetCameraOverride(0);
        }
    }
    void AnimationSounds(Player @player) {
    }
    void Animate(Player @player) {}
    void Handle(Player @player) {}
    void Physics(Player @player) {}
    void Destroy(Player @player) {}
    void Update(Player @player){}
    void ControlTip(Player @player, int start, int tipType) {}
}
```

## Properties

Most player values are read/write unless marked otherwise. Nested handles are references to data owned by the player and should not be freed.

### Player

| Type             | Name                   | Description                                                                                 |
| ---------------- | ---------------------- | ------------------------------------------------------------------------------------------- |
| float            | `no`                   | Player id. 1 for lead. 2-3 for teammates, any negative value is CPU or rival                |
| int              | `ori`                  | ori slot of the mod                                                                         |
| int              | `character`            | Current character slot.                                                                     |
| int              | `newCharacter`         | Changed slot, called on character ring.                                                     |
| int              | `charMode`             | Character mode or alternate mode.                                                           |
| int              | `weapon`               | Current weapon state or weapon ID. Used by Shandroid and the weapons skill                  |
| int              | `action`               | Current player action.                                                                      |
| int              | `costume`              | Current costume ID.                                                                         |
| float            | `hSpeed`               | Horizontal speed.                                                                           |
| float            | `vSpeed`               | Vertical speed. Buggy. use motion.speed.y first.                                            |
| float            | `rotation`             | Player rotation.                                                                            |
| int              | `underwater`           | Underwater state.                                                                           |
| int              | `underwaterFeet`       | Whether the player's feet are underwater, causing water footsteps.                          |
| int              | `svDir`                | 2D facing direction.                                                                        |
| int              | `channelSkydive`       | Sound channel used by skydive.                                                              |
| int              | `channelVehicle`       | Primary vehicle sound channel.                                                              |
| int              | `channelVehicle2`      | Secondary vehicle sound channel.                                                            |
| float            | `homingSpeed`          | Homing movement speed.                                                                      |
| int              | `channelHover`         | Hover sound channel.                                                                        |
| int              | `subAction`            | Current sub-action or action parameter.                                                     |
| int              | `chargeParticles`      | If `1`, sparks appear on the player.                                                        |
| float            | `scaleMult`            | Character scale multiplier. Used for dropdash distortion                                    |
| float            | `scaleFactor`          | Scale factor from character.xml                                                             |
| int              | `shootType`            | Current shoot action type, distinguishes shoot/throw states for actions                     |
| int              | `forceSkydive`         | Forces skydive behavior while nonzero.                                                      |
| int              | `jumpActionMode`       | Selected jump-action mode.                                                                  |
| int              | `punchNumber`          | current punch-count in the combo. Can be used to edit effects and animation of punch 2 or 3 |
| int              | `panelFall`            | Panel-fall state.                                                                           |
| int              | `boostingTimer`        | Remaining boost timer.                                                                      |
| int              | `boostSoundType`       | Boost sound variant.                                                                        |
| int              | `psychokinesis`        | Psychokinesis state.                                                                        |
| int              | `airKickOnce`          | Prevents repeated air kicks.                                                                |
| int              | `channelSoarDown`      | Soar-down sound channel.                                                                    |
| int              | `channelVoiceClip`     | Primary voice sound channel.                                                                |
| int              | `channelVoiceClip2`    | Secondary voice sound channel.                                                              |
| int              | `channelVoiceClip3`    | Tertiary voice sound channel.                                                               |
| int              | `channelTrailBlazer`   | Trail-blazer sound channel.                                                                 |
| int              | `channelSuper`         | Super mode sound channel.                                                                   |
| int              | `channelRingdash`      | Ring-dash sound channel.                                                                    |
| int              | `bouncing`             | Bounce state.                                                                               |
| int              | `channelSpin`          | Spin sound channel.                                                                         |
| int              | `channelFire`          | Fire effect sound channel. Also emits flame particles.                                      |
| int              | `homingTimer`          | Homing timer.                                                                               |
| int              | `flyTimer`             | Time left before flight's depleted.                                                         |
| int              | `aroundLightDashTimer` | Around/light-dash timer.                                                                    |
| PlayerObject@    | `obj`                  | Player entity data.                                                                         |
| PlayerMotion@    | `motion`               | Movement and alignment data.                                                                |
| PlayerFlags@     | `flags`                | Action flags.                                                                               |
| PlayerAnimation@ | `anim`                 | Animation state.                                                                            |
| PlayerPhysics@   | `phy`                  | Physics and movement parameters.                                                            |

## PlayerObject

| Type          | Name       | Description                  |
| ------------- | ---------- | ---------------------------- |
| int           | `entity`   | Root entity handle.          |
| Vector@ const | `position` | The player's world position. |
| int           | `mesh`     | Player mesh entity handle.   |

## PlayerMotion

| Type          | Name           | Description                                   |
| ------------- | -------------- | --------------------------------------------- |
| Vector@ const | `velocity`     | Current velocity vector.                      |
| Vector@ const | `align`        | Ground or surface alignment vector.           |
| Vector@ const | `acceleration` | Current acceleration vector.                  |
| int           | `grounded`     | `1` while the player is grounded.             |
| float         | `dir`          | Movement direction.                           |
| float         | `pressure`     | Movement analog pressure or surface pressure. |

## PlayerFlags

Ideally, the CharacterMod SetFlags function changes these based on action.

| Type          | Name                  | Description                                                                 |
| ------------- | --------------------- | --------------------------------------------------------------------------- |
| int           | `skidding`            | Skidding state.                                                             |
| int           | `jumpActioning`       | A jump action is active.                                                    |
| int           | `dropDashing`         | Drop-dash state.                                                            |
| int           | `attacking`           | Attacking state.                                                            |
| int           | `attackingStrongly`   | Strong-attack state, on by any non-roll attacks.                            |
| int           | `canWaterRun`         | can trigger waterrun at that state.                                         |
| int           | `cantAttackChao`      | `0` if in Chao garden.                                                      |
| int           | `airAttacking`        | An air attack is active.                                                    |
| int           | `canDropDash`         | Drop-dash can be activated in the action if set to `1`.                     |
| int           | `jumpAttacking`       | A jump action is active.                                                    |
| int           | `stomping`            | Stomp state.                                                                |
| int           | `walking`             | Walking state.                                                              |
| int           | `shouldBounce`        | The player should perform a bounce on landing.                              |
| int           | `targeterAttack`      | If `1`, will lock player onto nearby enemies.                               |
| int           | `airTargeterAttack`   | If `1`, air attack lock player onto nearby enemies.                         |
| int           | `swingTargeterAttack` | If `1`, will make player face nearby enemies.                               |
| int           | `targeter`            | `1` if any targeter parameters are taking effect.                           |
| int           | `canStomp`            | Stomp can be performed in this action.                                      |
| int           | `canTransform`        | Transformation can be performed in this action.                             |
| int           | `canBoost`            | Boosting can be performed in this action.                                   |
| int           | `canClimb`            | Climbing can be performed in this action.                                   |
| int           | `canDrawRing`         | If `1`, triggers ring magnetization                                         |
| int           | `canBlazeTrick`       | If `1`, Blaze or anyone with `Air Tricks` can trigger the tricks            |
| int           | `showForth`           | If `1` shows the coloured shockwave homing attacks and similar summon       |
| int           | `timesHit`            | Consecutive hit or damage counter, affects ringloss distance in rival acts. |
| Vector@ const | `homingTarget`        | Current homing target position.                                             |
| int           | `homingLock`          | Whether the player is homing currently.                                     |
| Vector@ const | `ringTarget`          | Current ring target position.                                               |
| int           | `ringLock`            | Whether the player is lightdashing a ring currently.                        |
| int           | `boosting`            | Boosting is active.                                                         |
| int           | `boostMode`           | Current boost mode.                                                         |
| int           | `canBoostMode`        | Boost mode is permitted.                                                    |
| int           | `freeFlight`          | Free-flight state.                                                          |
| int           | `speedLines`          | Speed-line effect state.                                                    |
| int           | `canPickupEnemies`    | Picking up enemies is permitted.                                            |
| int           | `canLightDash`        | Light-dash is permitted.                                                    |
| int           | `ownHomingLogic`      | Character script owns the homing logic.                                     |

## PlayerAnimation

| Type  | Name      | Description                                                                                                                                               |
| ----- | --------- | --------------------------------------------------------------------------------------------------------------------------------------------------------- |
| int   | `id`      | Current [animation ID](./enums.md#playanim). Set this in the `CharacterMod`'s `AnimationController` callback if you want to overwrite the default action. |
| int   | `prev`    | Previous [animation ID](./enums.md#playanim). If different from the current, triggers CharacterMod's `Animate` callback                                   |
| float | `dir`     | Current animation direction. This is actually where the player is facing                                                                                  |
| float | `prevDir` | Previous animation direction. use with `dir` to compare direction                                                                                         |

## PlayerPhysics

With a switch case per-action, you can change the physics for custom moves! It's best practice to set this in the `CharacterMod`'s `Physics` callback.

| Type  | Name                      | Description                        |
| ----- | ------------------------- | ---------------------------------- |
| float | `accel`                   | Ground acceleration.               |
| float | `decel`                   | Ground deceleration.               |
| float | `skidFactor`              | Skidding response factor.          |
| float | `topSpeed`                | Top normal speed.                  |
| float | `maxSpeed`                | Maximum normal speed.              |
| float | `minSpeed`                | Minimum normal speed.              |
| float | `yAccel`                  | Vertical acceleration.             |
| float | `yTopSpeed`               | Vertical top speed.                |
| float | `jumpdashSpeed`           | Jump-dash speed.                   |
| float | `flySpeed`                | Forward flight speed.              |
| float | `flyDownSpeed`            | Downward flight speed.             |
| float | `glideSpeed`              | Forward glide speed.               |
| float | `glideDownSpeed`          | Downward glide speed.              |
| float | `spindashSpeed`           | Spin-dash speed.                   |
| float | `skydiveSpeed`            | Skydive downwards speed.           |
| float | `levitationSpeed`         | Levitation speed.                  |
| float | `stompSpeed`              | Stomp descent speed.               |
| float | `floatDownSpeed`          | Downward float speed.              |
| float | `dieDownSpeed`            | Downward death speed.              |
| float | `grindSpeed`              | Grind speed.                       |
| float | `actualGrindSpeed`        | Current resolved grind speed.      |
| float | `slowGlideSpeed`          | Slow-glide speed.                  |
| float | `climbSpeed`              | Climbing speed.                    |
| float | `hoverSpeed`              | Hover speed.                       |
| float | `hoverDownSpeed`          | Downward hover speed.              |
| float | `sprintSpeed`             | Sprint speed.                      |
| float | `ringdashSpeed`           | Ring-dash speed.                   |
| float | `flutterDownSpeed`        | Downward flutter speed.            |
| float | `waterrunSpeed`           | Water-run speed.                   |
| float | `actualUpAngle`           | Current resolved up-slope angle.   |
| float | `upAngle`                 | Current up-slope angle target.     |
| float | `upAngleTarget`           | Target up-slope angle.             |
| float | `actualLeanAngle`         | Current resolved lean angle.       |
| float | `leanAngle`               | Lean angle value.                  |
| float | `leanAngleTarget`         | Target lean angle.                 |
| float | `actualTrickAngle`        | Current resolved trick angle.      |
| float | `trickAngle`              | Trick angle value.                 |
| float | `actualDriftAngle`        | Current resolved drift angle.      |
| float | `driftAngle`              | Drift angle value.                 |
| float | `driftAngleTarget`        | Target drift angle.                |
| float | `actualMotionGround`      | Resolved ground motion angle.      |
| float | `motionGround`            | Ground motion angle.               |
| float | `motionCeiling`           | Ceiling motion angle.              |
| float | `motionCeilingStop`       | Ceiling stop angle.                |
| float | `motionWallUp`            | Upward wall motion angle.          |
| float | `motionWallDown`          | Downward wall motion angle.        |
| float | `motionWallDirection`     | Wall motion direction.             |
| float | `motionAntiSlidingFactor` | Anti-sliding factor.               |
| float | `underwaterTrigger`       | Underwater trigger threshold.      |
| float | `underwaterTriggerW`      | Wide underwater trigger threshold. |
| float | `iceTrigger`              | Ice trigger threshold.             |
| float | `slowTrigger`             | Slow-surface trigger threshold.    |
| float | `turningSharpness`        | Turning sharpness.                 |
| float | `groundTension`           | Ground tension.                    |
| float | `rollWeight`              | Roll weight.                       |
| float | `rollWeightUp`            | Roll weight while moving up.       |
| float | `rollWeightDown`          | Roll weight while moving down.     |
| float | `rollWeightMult`          | Roll weight multiplier.            |
| float | `jumpStrength`            | Normal jump strength.              |
| float | `jumpStrengthSpecific`    | Character-specific jump strength.  |
| float | `jumpStrengthVariable`    | Variable or charged jump strength. |
| int   | `useRollPhysics`          | Enables roll physics.              |

## Functions

| Returns | Function name                                                                   | Description                                                                                                                         |
| ------- | ------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------- |
| void    | `SetSpeed(float speed, int onlyifsmaller = 0)`                                  | Set forward speed. If `onlyifsmaller` is nonzero, the new speed is applied only when it is lower than the current speed             |
| void    | `AddGauge(int amount)`                                                          | Add or subtract gauge energy.                                                                                                       |
| int     | `GaugeIs(int amount)`                                                           | Returns `1` if the player's gauge meets `amount`, otherwise `0`.                                                                    |
| int     | `GetFrame(int frame, int tillend = 0)`                                          | Returns `1` if player is at that frame (or after if `tillend=1`), otherwise `0`                                                     |
| void    | `Goal(int endType = 0, int endStage = 0, int touchedGoal = 0)`                  | Triggers a victory.                                                                                                                 |
| void    | `Hit()`                                                                         | Runs the full hit logic.                                                                                                            |
| void    | `Hurt()`                                                                        | Runs hurt logic. Use `Hit()` instead when possible                                                                                  |
| void    | `DieHurt()`                                                                     | Runs the knockback before the death state.                                                                                          |
| void    | `Die()`                                                                         | Kills the player.                                                                                                                   |
| void    | `Respawn(int restart = 0, int sublife = 1)`                                     | Respawn the player. `restart` controls the respawn/restart behavior and `sublife` controls whether a life is lost.                  |
| void    | `DropDash()`                                                                    | Start the drop-dash flags.                                                                                                          |
| float   | `GetCharSpeed()`                                                                | Get the configured character speed length from the xml.                                                                             |
| float   | `GetCharJump()`                                                                 | Get the configured character jump strength from the xml.                                                                            |
| void    | `AllowJump(int type = 1)`                                                       | Put this in your action if you want the user to be able to jump out of the action.                                                  |
| void    | `AllowJumpAction()`                                                             | Put this in your action if you want the user to be able to homing/fly/etc out of the action.                                        |
| void    | `AllowLand()`                                                                   | Put this in your action if you want the user to be able to land when touching the ground.                                           |
| void    | `AllowSkill()`                                                                  | Put this in your action if you want the user to be able to use skills while its active.                                             |
| void    | `PlayStep(int firstframe, int otherframe)`                                      | Play random step sounds for the animation frame values. Respects meshtype, and xml configuration.                                   |
| void    | `OverrideCamera()`                                                              | Attach and override the camera from the player's `cam` bone. Can be used to force a cinematic animation. Crashes if `cam` is absent |
| void    | `AfterImage(float timer, int r = 255, int g = 255, int b = 255, int blend = 3)` | Create an after-image lasting `timer` seconds with RGBA channels and the given blend mode.                                          |
| int     | `AllowsPhysics()`                                                               | Return `1` if normal player physics are allowed in the current state. Can be used to minimise breaking automated sections           |
| int     | `Raycast(float x, float y, float z, float size = 2.2, int source = 0)`          | Raycast from the player toward the supplied position and returns the entity hit. Can be used for wall/ground checks                 |
| int     | `Path()`                                                                        | Returns the path for the mod. Can be used to load files relative to the player.                                                     |
| void    | `InitiateAction(int action, float subtype = 0.0)`                               | Start a built-in [action](./enums.md#actions).                                                                                      |
| void    | `GetClosestObject(int mode = 0.0)`                                              | Get a nearby object; `1` is for homing attack, while `3` and `4` are for targeter actions. `0` lets you use your own implementation |

## CharacterMod

`CharacterMod` is the interface implemented by a custom character script. Every Callback needs to be added even if empty, to avoid errors.

```c++
class CharacterScript : CharacterMod
{
    CharacterScript()
    {
    }

    void Update(Player@ player) {}
    void Physics(Player@ player) {}
}
```

All callbacks require a parameterless constructor for the script class.

| Callback                                                                 | Description                                                                                                                |
| ------------------------------------------------------------------------ | -------------------------------------------------------------------------------------------------------------------------- |
| `CharacterScript()`                                                      | Parameterless constructor; used to create the script instance, runs when switching to the character or loading the player. |
| `void AnimationController(Player@ player)`                               | Choose or control animation state. Define the `player.anim.id` for your actions here                                       |
| `void AnimationSounds(Player@ player)`                                   | Handle animation-triggered sounds. Use for particles, sounds and effects tied to animation.                                |
| `void Animate(Player@ player)`                                           | Handle animation playback and timing. Runs when `player.anim.id` is different from last frame.                             |
| `void JumpAction(Player@ player, int force = 0)`                         | Called when a jump action should initiate. Use this instead of `Update` so skill altering modifiers work.                  |
| `void SkillAction1(Player@ player, int force = 0)`                       | Called when Skill 1 should initiate. Use this instead of `Update` so skill altering modifiers work.                        |
| `void SkillAction2(Player@ player, int force = 0)`                       | Called when Skill 2 should initiate. Use this instead of `Update` so skill altering modifiers work.                        |
| `void SkillAction3(Player@ player, int force = 0)`                       | Called when Skill 3 should initiate. Use this instead of `Update` so skill altering modifiers work.                        |
| `void Physics(Player@ player)`                                           | Override or modify character physics **values**. Use per-action to give different properties.                              |
| `void SetFlags(Player@ player)`                                          | Set character capability and state flags.                                                                                  |
| `void Handle(Player@ player)`                                            | Handle general character input or logic.                                                                                   |
| `void Destroy(Player@ player)`                                           | Called when the stage ends or character is changed in solo.                                                                |
| `void ControlTip(Player@ player, int start, int tipType)`                | Handles control tips on the screen, use to have prompts for what the character can do.                                     |
| `void OnActionInitiate(Player@ player, int action, float subtype = 0.0)` | Called when an in-game action is initiated. Use to edit behaviours for in-game actions                                     |
| `void Update(Player@ player)`                                            | Per-frame character update. Runs last. Use for most code.                                                                  |

### Callback order

The functions execute the same order as the game itself, after the game itself. This is handy to know in case the game overwrites your values in a later function. This means each frame, from first to last the order is:

1. `AnimationController`
2. `AnimationSounds`
3. `Animate`
4. `Physics`
5. `SetFlags`
6. `Handle`
7. `Update`

Every function not mentioned are not called each frame.
