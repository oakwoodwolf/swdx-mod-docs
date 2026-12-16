# Sound

A Sound acts like both the Channel and Sound that the internal Blitz3D sounds use. You can use these to load custom sounds. To use default sounds, use [PlaySound](./globals.md#int-playsoundint-soundhandle) and [EmitSound](./globals.md#int-emitsoundint-soundhandle-int-pivot) instead.

## Constructors

| Signature |
| --------- |
| `Sound@ Sound()` |
| `Sound@ Sound(int file, int folder, int category)` |

### Sound@ Sound()

Creates an empty sound reference. Do not use this.

### Sound@ Sound(int file, int folder, int category)

```c
    @tauntSound = Sound(to_b3d_str("Taunt"), to_b3d_str(from_b3d_str(player.Path())+"sounds/"));

    int channel = effect.Play();
```

Loads `folder + file + ".ogg"`. `category` selects the [volume slider](./enums.md#volumetype) it respects and defaults to `VOLUMETYPE_SOUND`, meaning it follows the Sound volume slider

## Properties

| Type | Name | Description |
| ---- | ---- | ----------- |
| int | `id` | ID of the loaded sound. |
| int | `channel` | Most recently created playback channel. |
| int | `category` | [Volume category assigned when the sound was created.](./enums.md#volumetype) |
| float | `volume` | Sound volume multiplier, on top of the volume of the slider. |

## Functions

| Returns | Name | Description |
| ------- | ---- | ----------- |
| int | `Emit(int pivot)` | Plays the sound as a 3D point and returns its channel handle. |
| int | `Play()` | Plays the sound as a 2D sound and returns its channel handle. |
| int | `SoundPlaying()` | Returns `1` if the sound's channel is playing, otherwise `0`. |
| void | `Pause()` | Pauses the sound's current channel. |
| void | `Resume()` | Resumes the sound's paused channel. |

The channel handle returned by Play and Emit can be passed into the Channel functions in globals such as [SetChannelPitch](./globals.md#void-setchannelpitchint-channelhandle-int-hertz)

## Volume Types

| Enum | Value |
| ---- | ----- |
| `VOLUMETYPE_SOUND` | `1` |
| `VOLUMETYPE_VOICE` | `2` |
| `VOLUMETYPE_MUSIC` | `3` |
| `VOLUMETYPE_AMBIENT` | `4` |
