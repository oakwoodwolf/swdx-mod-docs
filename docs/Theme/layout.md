# Layouts

Starting in Version 2, some non-hardcoded menus can be edited per-theme. This is merely visual and does not affect menu navigation.

Layouts are stored in `Menus/MenuX.xml`. If one is absent, it falls back to DX's default layout. X is replaced with the id of the menu to be replaced. Replacable menus include:

| Id   | Name             |
| ---- | ---------------- |
| `-1` | Title Screen     |
| `0`  | Main Menu        |
| `1`  | Action Stages    |
| `39` | Multiplayer Menu |

```xml title="Menu.xml" linenums="1"
--8<-- "Menu.xml"
```

DX's own layouts is stored in:
`Data/Themes/DX Default/Menus`

## Macros

Unlike other xmls, the positions and text fields in the xml can take macros: shortcuts that point to a value in code. Additionally, it allows mathematical operators including +,-,\*,/ and supports brackets, allowing for complicated patterns.

| Macro | Use                                                                                                              |
| ----- | ---------------------------------------------------------------------------------------------------------------- |
| `w`   | Window width                                                                                                     |
| `h`   | Window height                                                                                                    |
| `s`   | Game scale _(multiply values with this to ensure the position is the same on all resolutions.)_                  |
| `cp`  | card (border) position. Use to anchor for vertical transitions.                                                  |
| `bp`  | button position. Use to anchor for horizontal transitions                                                        |
| `bp2` | button position 2.                                                                                               |
| `o`   | the current selected option in a menu. Use to offset based on current option, i.e. arrows pointing at an option. |
| `o2`  | the current selected option in a sub-menu                                                                        |

### Scene

```xml
<scene roundpos="0" music="main" background="1" showcards="1" controlstoshow="-1">
```

#### Roundpos

Determines the position of the round transition if [Round Transition](themes.md#round-transition) is on.

#### Music

This determines the music the menu uses.
Options include:

- `main`
- `intro`
- `options`
- `credits`
- `chao` (Chao transporter music)
- `stats`

#### Show Cards

This determines whether the top and bottom spikes are visible. Most menus aside from the title screen has this on by default.

#### Controls to Show

Determines the bottom tooltips to use. Usually at the same id as the menu itself. I.e. -1 is the title screen so it shows no tips.
