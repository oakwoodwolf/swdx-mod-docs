# Bomb

A Bomb is any attack with its own hitbox, like bullets, spears, punches and explosions. You can use these to make projectiles or melee attacks.

This throws a spear when skill 1 is pressed:

```c++
    void SkillAction1(Player @player, int force = 0) {
        Vector @pos = Vector(player.obj.position.x, player.obj.position.y+5, player.obj.position.z);
        Vector @rot = Vector(0, player.anim.dir-180, 0);
        Bomb @spear = Bomb(player.no, BOMB_SPEAR, @pos, @rot);
    }
```

That's all you need for a simple attack. The game moves it, checks what it hits and removes it.

## Constructors

| Signature |
| --------- |
| `Bomb@ Bomb(float player, int type, Vector@ pos, Vector@ rot, float thrownmode = 0)` |
| `Bomb@ Bomb(float player, int type, Vector@ pos, Vector@ rot, float thrownmode, Vector@ target)` |

| Parameter | Default | Description |
| --------- | ------- | ----------- |
| `player` | - | Who throws it. Always use `player.no`. |
| `type` | - | [Bomb type](#bomb-types). |
| `pos` | - | Where it starts. |
| `rot` | - | Where it faces. `player.anim.dir-180` is forward, add or subtract degrees to throw it to the sides. |
| `thrownmode` | `0` | Changes how some types move. For `BOMB_HITBOX` it is the size. Leave it at `0` for the rest if you are not sure. |
| `target` | - | Point to aim at. Leave it out to throw it forward. |

Most bombs also get the speed the player had, so they go faster if you throw them while running.

### Melee attacks

```c
    Bomb @hit = Bomb(player.no, BOMB_HITBOX, @pos, @rot, 6.5f);
```

`BOMB_HITBOX` is invisible and lasts 0.25 seconds. Here the hitbox size is `6.5`.

## Properties

Most values are read/write. All timers are in milliseconds.

| Type | Name | Description |
| ---- | ---- | ----------- |
| Player@ const | `targetp` | Player that owns the bomb. |
| Vector@ const | `position` | World position. |
| Vector@ const | `rotation` | World rotation. |
| Vector@ const | `hitBox` | Hitbox size. Use `SetHitBox` to change it. |
| int | `bombType` | [Bomb type](#bomb-types). |
| float | `thrownMode` | The `thrownmode` it was created with. |
| int | `entity` | Bomb mesh entity handle. Can be swapped for a custom model. |
| int | `pivot` | Pivot the mesh is parented to. Move this one, not the mesh. |
| int | `disappearTimer` | Time left before the bomb disappears. |
| float | `initialSpeed` | Speed the player had when it was thrown. |
| int | `hurtPlayer` | `1` if it hurts the player. The player's own bombs are `-1`. |
| int | `canHitSpikeballs` | Can destroy spikeballs. |
| int | `canHitEnemyMissiles` | Can destroy enemy missiles. |
| int | `canHitBox` | Can break boxes. |
| int | `canHitIronBox` | Can break iron boxes. |
| int | `canHitCage` | Can break cages. |
| int | `canHitRocks` | Can break rocks. |
| int | `destroyOnHit` | Removed on its first hit. |
| int | `targetNearby` | Homes on nearby enemies. |
| int | `hits` | How many things it has hit. |
| int | `scripted` | If `1`, the game stops moving the bomb and your script has to move the `pivot`. Hits and timers still work. |

### Internal properties

Used by the game to handle the bomb. You probably won't need these.

| Type | Name | Description |
| ---- | ---- | ----------- |
| int | `mayDestroyTimer` | The bomb can't be removed until this runs out. |
| int | `mayNotDestroy` | The bomb can't be removed while this is `1`. |
| int | `mustDestroy` | Not `0` if the bomb is about to be removed. Use `Destroy` instead of setting it. |
| int | `moveTimer` | Time left for the movement of the bomb. What it does depends on the type. |
| int | `activeTimer` | How long the bomb has been out. Some types use it to grow. |
| int | `channelBomb` | Bomb sound channel. |
| Emitter@ const | `particle` | Emitter used by the bomb. |
| int | `targetAssigned` | `1` while homing on an object. |
| int | `hasTarget` | `1` if it was given a target point. |
| int | `targetPivot` | Pivot placed on the target point. |
| Vector@ const | `target` | Target point. |
| int | `notAffectable` | `1` while an aimed bomb is still far from its target. It can't hit anything until it gets close. |
| int | `thrownAsBomb` | `1` for objects thrown with psychokinesis. |
| int | `bombRoot` | Rope bone of the hookshot. Other bombs don't use it. |
| int | `hasTexture` | `1` if the bomb loaded its own texture. Only used by `BOMB_STAB`. |
| int | `texture` | The texture from `hasTexture`. |
| int | `rubyCubesTimer` | Timer for the ruby cube particles. |
| int | `flowerNo` | Unused. |
| int | `saveFlower` | If `1`, `BOMB_FLOWER` waits for its timers before it is removed. |
| int | `debugCube` | Cube that shows the hitbox in debug. |
| int | `hasDebugCube` | `1` if the debug cube is there. |
| int | `gone` | `1` once the game removed the bomb. Don't change it. |

## Functions

| Returns | Name | Description |
| ------- | ---- | ----------- |
| int | `Alive()` | Returns `1` if the bomb is still out, otherwise `0`. |
| void | `Destroy(int silent = 1)` | Removes the bomb. Set `silent` to `0` to keep its impact effect, if the type has one. |
| void | `SetHitBox(float x, float y, float z)` | Changes the hitbox size. Types that grow will overwrite it. |
| void | `SetHitBox(Vector@ vec)` | Same, with a vector. |
| void | `SetTarget(float x, float y, float z)` | Aims the bomb at a point. Call it every frame to follow something. |
| void | `SetTarget(Vector@ vec)` | Same, with a vector. |
| int | `Collided()` | Returns `1` if the bomb is touching a wall or the floor. |
| float | `HitX(int hit)` | X position of a hit. |
| float | `HitY(int hit)` | Y position of a hit. |
| float | `HitZ(int hit)` | Z position of a hit. |
| int | `HitType(int hit)` | Object type of a hit. `0` is a player. |

### Checking hits

To know when a bomb hits something, keep it in your class and check `hits`. This also hurts everything around the enemy the spear hits:

```c++
    Bomb @spear;
    int lastHits = 0;

    void SkillAction1(Player @player, int force = 0) {
        Vector @pos = Vector(player.obj.position.x, player.obj.position.y+5, player.obj.position.z);
        Vector @rot = Vector(0, player.anim.dir-180, 0);
        @spear = Bomb(player.no, BOMB_SPEAR, @pos, @rot);
        lastHits = 0;
    }

    void Update(Player @player) {
        if (spear !is null) {
            if (spear.hits > lastHits) {
                lastHits = spear.hits;
                Vector @at = Vector(spear.HitX(0), spear.HitY(0), spear.HitZ(0));
                Bomb @boom = Bomb(player.no, BOMB_HITBOX, @at, Vector(0, 0, 0), 12.0f);
            }
            if (spear.Alive() == 0) @spear = null;
        }
    }
```

`HitX(0)` is the newest hit, `HitX(1)` the one before. Only the last 8 are saved.

## Bomb Types

These are the ones that work with any character. For the full list, see [BombEnum](enums.md#bombenum).

| Enum |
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
| `BOMB_POWER` |
| `BOMB_MINION` |
| `BOMB_GUM` |
| `BOMB_ICE` |
| `BOMB_SHOCK` |
| `BOMB_CHEESE` |
| `BOMB_FROGGY` |
| `BOMB_CANNONSHOT` |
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
| `BOMB_LAUNCH` |
| `BOMB_MINIMISSILE` |
| `BOMB_STAB` |
| `BOMB_STAB2` |
| `BOMB_LASER` |
| `BOMB_CORK` |
| `BOMB_REINFORCE` |
