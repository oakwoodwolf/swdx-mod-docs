# Animations

Animations after VictoryLoop vary wildly per-character. Names of animations themselves do not matter, only these enum names do for code, so you can call them whatever you want.

## Everyone

| AngelScript name       | Frames            | FPS | Notes                                                                            |
| ---------------------- | ----------------- | --- | -------------------------------------------------------------------------------- |
| `PLAYANIM_IDLE`        | 17                | 15  |                                                                                  |
| `PLAYANIM_WAIT`        | 70                | 21  | Transitions to/from Idle                                                         |
| `PLAYANIM_WALK`        | 17                | ~   | 33 frames if skates=1. Variable speed                                            |
| `PLAYANIM_JOG`         | 17                | ~   | 33 frames if skates=1. Variable speed                                            |
| `PLAYANIM_RUN`         | 17 (33 if skates) | ~   | 33 frames if skates=1. Variable speed                                            |
| `PLAYANIM_MACHRUN`     | 17 (33 if skates) | ~   | 33 frames if skates=1. Variable speed                                            |
| `PLAYANIM_SPIN`        | 9                 | 60  | Used for slides and cannons even if character is non-spin                        |
| `PLAYANIM_JUMP`        | 9 (0 if spins)    |     | 0 frames if not a non-spin character                                             |
| `PLAYANIM_CHARGE`      | 9 (0 if spins)    |     | 0 frames if not a non-spin character                                             |
| `PLAYANIM_ROLL`        | 9 (0 if spins)    |     | 0 frames if not a non-spin character                                             |
| `PLAYANIM_FALL`        | 9                 | 18  |                                                                                  |
| `PLAYANIM_FALLFAST`    | 9                 | 18  |                                                                                  |
| `PLAYANIM_FORWARD`     | 9                 | 18  |                                                                                  |
| `PLAYANIM_UP`          | 9                 | 18  |                                                                                  |
| `PLAYANIM_FLOAT`       | 9                 | 24  |                                                                                  |
| `PLAYANIM_BRAKE`       | 9                 | 18  |                                                                                  |
| `PLAYANIM_HURT`        | 9                 | 18  |                                                                                  |
| `PLAYANIM_DEAD`        | 1                 | 0   |                                                                                  |
| `PLAYANIM_DEADFALL`    | 1                 | 0   |                                                                                  |
| `PLAYANIM_GRIND`       | 9                 | 18  |                                                                                  |
| `PLAYANIM_GRINDSWITCH` | 9                 | 18  | Transitions from grind to grindfast. Plays in reverse when grindfast is released |
| `PLAYANIM_GRINDFAST`   | 9                 | 18  |                                                                                  |
| `PLAYANIM_SKYDIVE`     | 9                 | 18  |                                                                                  |
| `PLAYANIM_SKYDIVEFAST` | 9                 | 18  |                                                                                  |
| `PLAYANIM_CARRYIDLE`   | 9                 | 18  | Game uses `spine` bone to position held objects                                  |
| `PLAYANIM_CARRYWALK`   | 9                 | 18  | Game uses `spine` bone to position held objects                                  |
| `PLAYANIM_CARRYJUMP`   | 9                 | 18  | Game uses `spine` bone to position held objects                                  |
| `PLAYANIM_HOLD1`       | 9                 | 18  | Grab point is at the origin                                                      |
| `PLAYANIM_HOLD2`       | 9                 | 18  | Jump panel. Treat floor as wall and move the character roughly 1 unit above it   |
| `PLAYANIM_DRIFTL`      | 17                | 18  |                                                                                  |
| `PLAYANIM_DRIFTR`      | 17                | 18  |                                                                                  |
| `PLAYANIM_STOMP`       | 9                 | 18  |                                                                                  |
| `PLAYANIM_LAND`        | 9                 | 40  |                                                                                  |
| `PLAYANIM_TRANSFORM`   | 9                 | 18  |                                                                                  |
| `PLAYANIM_TRICK`       | 33                | 18  |                                                                                  |
| `PLAYANIM_VEHICLE`     | 9                 | 18  |                                                                                  |
| `PLAYANIM_BOARD`       | 9                 | 18  |                                                                                  |
| `PLAYANIM_BOARDFALL`   | 9                 | 18  |                                                                                  |
| `PLAYANIM_BOARDL`      | 9                 | 18  |                                                                                  |
| `PLAYANIM_BOARDR`      | 9                 | 18  |                                                                                  |
| `PLAYANIM_VICTORY`     | 140               | 30  |                                                                                  |
| `PLAYANIM_VICTORYLOOP` | 9                 | 10  |              
                                                                    |
Everything after this depends on either
- Jump Action used by mod
- Ori the mod is based on
- frames manually overridden in framecounts.xml

## Action Specific
### Jump Actions
=== "Fly, Levitate, Hover"
    | AngelScript name       | Frames            | FPS | Notes                                                                            |
    | ---------------------- | ----------------- | --- | -------------------------------------------------------------------------------- |
    | `PLAYANIM_FLY`         | 9                 |     | May be overwritten later by swimmers.                                            |
=== "Glide"
    | AngelScript name       | Frames            | FPS | Notes                                                                            |
    | ---------------------- | ----------------- | --- | -------------------------------------------------------------------------------- |
    | `PLAYANIM_GLIDE`       | 9                 |     |                                       |
    | `PLAYANIM_CLIMB`       | 17                |     |  Moving while climbing                                     |
    | `PLAYANIM_CLIMBIDLE`   | 17                |     |  Standing while climbing                                     |


=== "Sleet, Flutter, Slowglide"
    | AngelScript name       | Frames            | FPS | Notes                                                                            |
    | ---------------------- | ----------------- | --- | -------------------------------------------------------------------------------- |
    | `PLAYANIM_GLIDE`         | 9                 |     |                                       |
=== "Soar, Dive"
    | AngelScript name       | Frames            | FPS | Notes                                                                            |
    | ---------------------- | ----------------- | --- | -------------------------------------------------------------------------------- |
    | `PLAYANIM_FLY`           | 9                 |     | Soar ascending.                                            |
    | `PLAYANIM_GLIDE`         | 9                 |     | Soar descending.                                            |



### Homing Tricks
After the jump action frames, if the jump action is set to allow homing, it expects these three animations:

| AngelScript name       | Frames            | FPS | Notes                                                                            |
| ---------------------- | ----------------- | --- | -------------------------------------------------------------------------------- |
| `PLAYANIM_POSTHOM`     |  17               |     | Homing tricks if homing is `1`                                                   |
| `PLAYANIM_POSTHOM2`    |  17               |     | Homing tricks if homing is `1`                                                   |
| `PLAYANIM_POSTHOM3`    |  17               |     | Homing tricks if homing is `1`                                                   |

## Character specific
=== "Sonic"
    | AngelScript name       | Frames            | FPS | Notes                                                                            |
    | ---------------------- | ----------------- | --- | -------------------------------------------------------------------------------- |
    | `PLAYANIM_KICK`        |  17               | 60 | Sonic's Grounded SpinKick                                                        |
    | `PLAYANIM_KICKAIR`     |  9                | 24 |  Sonic's Air Boomkick. Loops                                                     |
=== "Shadow"
    | AngelScript name       | Frames            | FPS | Notes                                                                            |
    | ---------------------- | ----------------- | --- | -------------------------------------------------------------------------------- |
    | `PLAYANIM_THROWAIR`     | 9           |    30 (Air) 45 (Ground)   |  Shadow's Spear toss. Speed                                                     |


=== "Shadow Android"
    | AngelScript name       | Frames            | FPS | Notes                                                                            |
    | ---------------------- | ----------------- | --- | -------------------------------------------------------------------------------- |

=== "Espio"
    | AngelScript name       | Frames            | FPS | Notes                                                                            |
    | ---------------------- | ----------------- | --- | -------------------------------------------------------------------------------- |

=== "Charmy"
    | AngelScript name       | Frames            | FPS | Notes                                                                            |
    | ---------------------- | ----------------- | --- | -------------------------------------------------------------------------------- |
    | `PLAYANIM_POSTHOM2`    |  9                |     | Charmy's double jump                                                             |
    | `PLAYANIM_POSTHOM3`    |  17               |     | Charmy's Triple Jump                                                             |
=== "Blaze"
    | AngelScript name       | Frames            | FPS | Notes                                                                            |
    | ---------------------- | ----------------- | --- | -------------------------------------------------------------------------------- |

=== "Metal"
    | AngelScript name       | Frames            | FPS | Notes                                                                            |
    | ---------------------- | ----------------- | --- | -------------------------------------------------------------------------------- |

=== "Mighty"
    | AngelScript name       | Frames            | FPS | Notes                                                                            |
    | ---------------------- | ----------------- | --- | -------------------------------------------------------------------------------- |

=== "Jet"
    | AngelScript name       | Frames            | FPS | Notes                                                                            |
    | ---------------------- | ----------------- | --- | -------------------------------------------------------------------------------- |

=== "Gemerl"
    | AngelScript name       | Frames            | FPS | Notes                                                                            |
    | ---------------------- | ----------------- | --- | -------------------------------------------------------------------------------- |



## Framecounts.xml

This xml can do 1 of two things:

1. Import seperate animation files for each playanim. This is used for Sage and Tangle

- `folder` defines the folder relative to `model` while `path` is the name of the file **excluding the `.b3d` extension**

```xml title="framecounts.xml" linenums="1"
--8<-- "framecounts.xml"
```

2. Override framecounts for animations. Use this if you want all animations in one .b3d file.

```xml title="framecounts -anim.xml" linenums="1"
--8<-- "framecounts -anim.xml"
```