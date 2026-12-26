# Vector and Quaternion

`Vector` and `Quaternion` are the AngelScript types used for spatial values in SWDX. Their native AngelScript registrations are `AS_Vector` and `AS_Quaternion`.

## Vector

A `Vector` stores three floats, commonly used for positions, directions, velocity, and Euler rotations.

| Type  | Variable | Description |
| ----- | -------- | ----------- |
| float | `x`      | X value     |
| float | `y`      | Y value     |
| float | `z`      | Z value     |

These are very commonly used in-game. Anything with a X, Y and Z value uses this as a passthrough. For example, player.motion.velocity, player.obj.position.

### Constructor

Most player vectors are read-only. To use vectors to the fullest, you should create a vector with its constructor: 

```c
    Vector @targetVec = Vector(player.obj.position.x - 2, player.obj.position.y + 10, player.obj.position.z - 5);
```

This just needs the 3 float values, typically X, Y, Z positions.

### Functions

Some Angelscript functions allow you to directly use vectors for:

#### Entity Positioning

- [PositionEntity](globals.md#void-positionentityint-entity-vector-vec-int-global)
- [TranslateEntity](globals.md#void-translateentityint-entity-vector-vec-int-global)
- [MoveEntity](globals.md#void-moveentityint-entity-vector-vec)

#### Entity Rotation

- [RotateEntity](globals.md#void-rotateentityint-entity-vector-vec-int-global)
- [TurnEntity](globals.md#void-turnentityint-entity-vector-vec-int-global)
- [AlignEntityToVector](globals.md#void-alignentitytovectorint-entity-vector-align-int-axis-float-amount)

## Quaternion

A `Quaternion` stores a four-value rotation. Its variables are `x`, `y`, `z`, and `w`, each a `float`.

| Type  | Variable | Description |
| ----- | -------- | ----------- |
| float | `x`      | X value     |
| float | `y`      | Y value     |
| float | `z`      | Z value     |
| float | `w`      | W value     |

Quaternions represent rotations without the three-axis Euler representation used by `Vector`. Use a quaternion only with API members that specifically accept `Quaternion`.
