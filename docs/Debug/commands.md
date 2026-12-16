# Debug Commands

With debug mode enabled, you can press F1 in-game or in a menu to enable debug mode. This lets you use this!

| command         | Area        | Description                                                                                               | Accepted Values                                                                                 | Invalidates Record |
| --------------- | ----------- | --------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------- | ------------------ |
| `andanyone`     | Menu        | Allows you to select a character on your team multiple times.                                             | none                                                                                            | no                 |
| `mods`          | Menu, Game  | Reloads all mods in the game. Same as disabling and re-enabling mods in options.                          | none                                                                                            | no                 |
| `debugmode`     | Menu, Game  | Toggles the debug mode setting off.                                                                       | none                                                                                            | no                 |
| `cinemamode`    | Game        | Toggles Cinema Mode, like F11 and the pause option                                                        | none                                                                                            | no                 |
| `loadconfig`    | Menu, Game  | Reloads your settings, useful if you edited them in a text editor.                                        | none                                                                                            | no                 |
| `themedata`     | Menu, Game  | Reloads your theme's settings, useful if you edited the theme's settings or art.                          | none                                                                                            | no                 |
| `reload`        | Game        | Reloads the stage, identical to the pause menu option.                                                    | none                                                                                            | no                 |
| `posreload`     | Game        | Reloads the stage, respawning the player at your last position                                            | none                                                                                            | yes                |
| `savepos`       | Game        | Saves a position, for you to warp to via `loadpos`                                                        | none                                                                                            | yes                |
| `loadpos`       | Game        | Loads a position from `savepos`, for you to warp to.                                                      | none                                                                                            | yes                |
| `mute`          | Menu, Game  | Sets master volume to 0, saving the old value.                                                            | none                                                                                            | no                 |
| `unmute`        | Menu, Game  | Sets master volume to the previous value if you used `mute`.                                              | none                                                                                            | no                 |
| `poschao`       | Chao Garden | Forces all your chao to your position, which can fix out-of-bounds Chao in custom gardens.                | none                                                                                            | no                 |
| `grow`          | Chao Garden | Forces all fruit to their full grown stage.                                                               | none                                                                                            | yes                |
| `mav`           | Menu, Game  | Intentionally closes your game, with an error popup stating "Memory Access Violation!"                    | none                                                                                            | no                 |
| `super`         | Game        | Sets your rings to 999 and transforms you.                                                                | none                                                                                            | yes                |
| `die`           | Game        | Kills the player                                                                                          | none                                                                                            | yes                |
| `kill`          | Game        | Kills the player. Same as `die`                                                                           | none                                                                                            | yes                |
| `goal`          | Game        | Clears the stage                                                                                          | none                                                                                            | yes                |
| `shop`          | Game        | Enables the shop mid-stage.                                                                               | none                                                                                            | yes                |
| `chars`         | Game        | Enables the character switcher mid-stage.                                                                 | none                                                                                            | yes                |
| `debug`         | Game        | Enables the Object Placer                                                                                 | none                                                                                            | yes                |
| `move`          | Game        | Enables the Move Player menu, a position-only version of Object Placer                                    | none                                                                                            | yes                |
| `shrink`        | Game        | Flattens the character for 5 seconds, matching Bark's technique                                           | none                                                                                            | yes                |
| `animtest [X]`  | Game        | Forces a player into an animation, depending on id X. For example, 1 would be idle, 2 would be wait, etc. | `[X]: number`                                                                                   | yes                |
| `mesh [X]`      | Game        | Scales all stage meshes by a value defined.                                                               | `[X]: number`                                                                                   | yes                |
| `set rings [X]` | Game        | Sets the ring to the number from 1-100                                                                    | `[X]: number`                                                                                   | yes                |
| `set score [X]` | Game        | Sets the score to the number from 1-100                                                                   | `[X]: number`                                                                                   | yes                |
| `set gauge [X]` | Game        | Sets the gauge to the number from 1-100                                                                   | `[X]: number`                                                                                   | yes                |
| `pause gauge`   | Game        | Disables gauge depletion                                                                                  | none                                                                                            | yes                |
| `npc [X]`       | Game        | Lets you play as an island npc with that id. buggy                                                        | `[X]: number`                                                                                   | yes                |
| `speed [X]`     | Game        | Pushes the player at a set speed, like a dashpad.                                                         | `[X]: number`                                                                                   | yes                |
| `give [X]`      | Game        | Gives the player one of the listed items                                                                  | `[X]: 'speedshoes' or 'shield' or 'eshield' or 'fshield' or 'bshield' or 'tshield' or 'invinc'` | yes                |
| `listfav`       | Game        | Lists your favourite commands                                                                             | none                                                                                            | no                 |

The following lets you edit an object without placing it again.

| command          | Description                                                                                  |
| ---------------- | -------------------------------------------------------------------------------------------- |
| `obj modify [X]` | if an object matches id X, it will select it, making it the target of any other obj commands |
| `set power [X]`  | Edits the object's power to value X                                                          |
| `set pitch [X]`  | Edits the object's x rotation to value X                                                     |
| `set yaw [X]`    | Edits the object's y rotation to value X                                                     |

i.e. `obj modify 43` would select the first matching obj with id=43. This may have undesirable effects on objects that dont have a unique id.

The following unlocks content, which will change your playstyle label to `Sandbox`

| command          | Description                                |
| ---------------- | ------------------------------------------ |
| `unlockall`      | Unlocks everything, same as sandbox        |
| `unlockchars`    | Unlocks all characters, excluding costumes |
| `unlockstages`   | Unlocks all stages and acts                |
| `unlockcostumes` | Unlocks all costumes                       |

## Favouriting commands
Don't want to re-type the command? Press up to go back in the command history.
Want to bind a command to a key, you can! Number keys 1 - 9 can be each bound to a command.

- `fav1 [x]` will make the 1 key activate ANY command you set it to.
- `holdfav1` will make it so whatever your favourite on 1 key is can be held down. Use the command again to make it press-only
- `fav1times 4` will make whatever your favourite on 1 key is activate 4 times whenever its pressed.

The default favourite commands given are:

1. `savepos`
2. `loadpos`
3. `move`
4. `hurt`
5. `info`
6. `give invinc`
7. `set gauge 100`
8. `set rings 50`
9. `goal`

These are equivalents to the commands on the F keys in legacy Sonic World!
