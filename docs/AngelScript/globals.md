# Globals

## Classes

### Input

#### Description

The in-game Input handler. Use this to check inputs. All functions and parameters are read-only!

#### Properties

| Type        | Name                                    |
| ----------- | --------------------------------------- |
| InputButton | [held](#inputbutton-held-const)         |
| InputButton | [pressed](#inputbutton-pressed-const)   |
| float       | [MovAnalogX](#float-movanalogx-const)   |
| float       | [MovAnalogY](#float-movanalogy-const)   |
| float       | [MovDir](#float-movdir-const)           |
| float       | [MovPressure](#float-movpressure-const) |
| float       | CamAnalogX                              |
| float       | CamAnalogX                              |
| float       | CamMouseAnalogY                         |
| float       | CamMouseAnalogY                         |
| float       | CamDir                                  |
| float       | CamPressure                             |

#### Functions

| Type             | Name                            |
| ---------------- | ------------------------------- |
| [@Input](#input) | [InitInput()](#input-initinput) |

#### Property Descriptions

##### InputButton held const

```c
    if (input.held.skill1 == 1) {

    }
```

Check if a button is held. Any that are held will return 1, otherwise 0.

##### InputButton pressed const

```c
    if (input.pressed.skill1 == 1) {

    }
```

Check if a button is pressed. Any that are pressed will return 1, otherwise 0.

##### float MovAnalogX const

The strength of the left/right inputs, with support for analog values.

##### float MovAnalogY const

The strength of the up/down inputs, with support for analog values.

##### float MovDir const

The resolved direction the analog input is facing towards, disregarding the camera. Same as:

```c
ATan2(input.MovAnalogY,input.MovAnalogX)
```

##### float MovPressure const

The overall strength of analog inputs. Same as:

```c
Sqrt(Pow(input.MovAnalogX,2)+Pow(input.MovAnalogY,2))
```

This value can be used to make a value vary based on how heavy the analog stick is pushed without worrying for direction.

#### Function Descriptions

##### @Input InitInput()

```c
    class TestMod : CharacterMod {
        Input @in
        // Sample added skill for skill 1
        TestMod() {
            @in = InitInput();
        }
        void Update(player @player) {
           if (player.action == ACTION_COMMON) {
                if (in.held.skill1 == 1) {
                    player.action = ACTIONS_TOTAL+1;
                }
            }
        }
    }
```

Returns a reference to the game's input system. Should be done on the constructor of your script and stored in an Input variable.

## Functions

| Returns | Function                                                                                                                               |
| ------- | -------------------------------------------------------------------------------------------------------------------------------------- |
| int     | [GetMembers()](#int-getmembers)                                                                                                        |
| int     | [GetStage()](#int-getstage)                                                                                                            |
| int     | [GetActNo()](#int-getactno)                                                                                                            |
| int     | [GetMission()](#int-getmission)                                                                                                        |
| int     | [GetMode()](#int-getmode)                                                                                                              |
| int     | [GetOnlineMode()](#int-getonlinemode)                                                                                                  |
| int     | [GetGameType()](#int-getgametype)                                                                                                      |
| int     | [GetRings()](#int-getrings)                                                                                                            |
| void    | [SetRings(int rings)](#void-setringsint-rings)                                                                                         |
| int     | [GetScore()](#int-getscore)                                                                                                            |
| void    | [SetScore(int score)](#void-setscoreint-score)                                                                                         |
| int     | [GetGauge()](#int-getgauge)                                                                                                            |
| void    | [SetGauge(int gauge)](#void-setgaugeint-energy)                                                                                        |
| int     | [GetTime()](#int-gettime)                                                                                                              |
| void    | [SetTime(int time)](#void-settimeint-time)                                                                                             |
| int     | [GetLife()](#int-getlife)                                                                                                              |
| void    | [SetLife(int life)](#void-setlifeint-life)                                                                                             |
| float   | [GetDeltaTime()](#float-getdeltatime)                                                                                                  |
| float   | [GetSecs()](#float-getsecs)                                                                                                            |
| float   | [TimerValue()](#float-timervalue)                                                                                                      |
| float   | [GetTimerValue()](#float-gettimervalue)                                                                                                |
| float   | [Abs(float num)](#float-absfloat-num)                                                                                                  |
| float   | [Min(float a, float b)](#float-minfloat-a-float-b)                                                                                     |
| float   | [Max(float a, float b)](#float-maxfloat-a-float-b)                                                                                     |
| int     | [PlaySound(int soundHandle)](#int-playsoundint-soundhandle)                                                                            |
| int     | [EmitSound(int soundHandle, int pivot)](#int-emitsoundint-soundhandle-int-pivot)                                                       |
| int     | [ChannelPlaying(int channelHandle)](#int-channelplayingint-channelhandle)                                                              |
| void    | [PauseChannel(int channelHandle)](#void-pausechannelint-channelhandle)                                                                 |
| void    | [ResumeChannel(int channelHandle)](#void-resumechannelint-channelhandle)                                                               |
| void    | [StopChannel(int channelHandle)](#void-stopchannelint-channelhandle)                                                                   |
| void    | [SetChannelVolume(int channelHandle, float volume)](#void-setchannelvolumeint-channelhandle-float-volume)                              |
| void    | [SetChannelPitch(int channelHandle, int hertz)](#void-setchannelpitchint-channelhandle-int-hertz)                                      |
| float   | [GetMusicVolume()](#float-getmusicvolume)                                                                                              |
| float   | [GetSoundVolume()](#float-getsoundvolume)                                                                                              |
| float   | [GetVoiceVolume()](#float-getvoicevolume)                                                                                              |
| float   | [GetAmbientVolume()](#float-getambientvolume)                                                                                          |
| int     | [CreatePivot(int parent)](#int-createpivotint-parent--0)                                                                               |
| int     | [CreatePrimitive(int primitive, int parent)](#int-createprimitiveint-primitiveint-parent--0)                                           |
| int     | [LoadModel(int id, int parent)](#int-loadmodelint-modelint-parent--0)                                                                  |
| void    | [FreeEntity(int entity)](#void-freeentityint-entity)                                                                                   |
| void    | [PositionEntity(int entity, float x, float y, float z, int global)](#void-positionentityint-entity-float-x-float-y-float-z-int-global) |
| void    | [PositionEntity(int entity, Vector vec, int global)](#void-positionentityint-entity-vector-vec-int-global)                             |
| void    | [ScaleEntity(int entity, float x, float y, float z, int global)](#void-scaleentityint-entity-float-x-float-y-float-z-int-global)       |
| void    | [GetEntityPosition(int entity, int global)](#void-getentitypositionint-entity-int-global)                                             |
| void    | [TranslateEntity(int entity, float x, float y, float z, int global)](#void-translateentityint-entity-float-x-float-y-float-z-int-global) |
| void    | [TranslateEntity(int entity, Vector vec, int global)](#void-translateentityint-entity-vector-vec-int-global)                           |
| void    | [MoveEntity(int entity, float x, float y, float z)](#void-moveentityint-entity-float-x-float-y-float-z)                                |
| void    | [MoveEntity(int entity, Vector vec)](#void-moveentityint-entity-vector-vec)                                                            |
| void    | [RotateEntity(int entity, float pitch, float yaw, float roll, int global)](#void-rotateentityint-entity-float-pitch-float-yaw-float-roll-int-global) |
| void    | [RotateEntity(int entity, Vector vec, int global)](#void-rotateentityint-entity-vector-vec-int-global)                                |
| void    | [TurnEntity(int entity, float pitch, float yaw, float roll, int global)](#void-turnentityint-entity-float-pitch-float-yaw-float-roll-int-global) |
| void    | [TurnEntity(int entity, Vector vec, int global)](#void-turnentityint-entity-vector-vec-int-global)                                    |
| float   | [GetEntityPitch(int entity, int global)](#float-getentitypitchint-entity-int-global)                                                   |
| float   | [GetEntityYaw(int entity, int global)](#float-getentityyawint-entity-int-global)                                                       |
| float   | [GetEntityRoll(int entity, int global)](#float-getentityrollint-entity-int-global)                                                     |
| float   | [GetEntityX(int entity, int global)](#float-getentityxint-entity-int-global)                                                           |
| float   | [GetEntityY(int entity, int global)](#float-getentityyint-entity-int-global)                                                           |
| float   | [GetEntityZ(int entity, int global)](#float-getentityzint-entity-int-global)                                                           |
| void    | [PointEntity(int entity1, int entity2, float speed, int yawonly)](#void-pointentityint-entity1-int-entity2-float-speed-int-yawonly) |
| int     | [GetBone(int entity, int name)](#int-getboneint-entity-int-name)                                                                       |
| void    | [AnimateEntity(int entity, int sequence, int mode, float speed, float lerp)](#void-animateentityint-entity-int-sequence-int-mode-float-speed-float-lerp) |
| int     | [IsAnimating(int entity)](#int-isanimatingint-entity)                                                                                  |
| int     | [SetCameraAnimation(int path)](#int-setcameraanimationint-path)                                                                        |
| void    | [SetCameraOverride(int value)](#void-setcameraoverrideint-value)                                                                       |
| int     | [GetCameraOverride()](#int-getcameraoverride)                                                                                          |
| void    | [ShakeCamera(float time)](#void-shakecamerafloat-time)                                                                                 |
| void    | [AlignEntityToVector(int entity, Vector align, int axis, float amount)](#void-alignentitytovectorint-entity-vector-align-int-axis-float-amount) |
| void    | [AlignEntityToVector(int entity, float x, float y, float z, int axis, float amount)](#void-alignentitytovectorint-entity-float-x-float-y-float-z-int-axis-float-amount) |
| float   | [PickedX()](#float-pickedx)                                                                                                            |
| float   | [PickedY()](#float-pickedy)                                                                                                            |
| float   | [PickedZ()](#float-pickedz)                                                                                                            |
| float   | [DrawControlTip(int tip, int action, int gap, int hold)](#float-drawcontroltipint-tip-int-action-int-gap-int-hold)                    |
| float   | [GetEntityDistance(int entity1, int entity2)](#float-getentitydistanceint-entity1-int-entity2)                                         |
| float   | [Cos(float angle)](#float-cosfloat-angle)                                                                                              |
| float   | [Sin(float angle)](#float-sinfloat-angle)                                                                                              |
| float   | [Tan(float angle)](#float-tanfloat-angle)                                                                                              |
| float   | [ACos(float x)](#float-acosfloat-x)                                                                                                    |
| float   | [ASin(float x)](#float-asinfloat-x)                                                                                                    |
| float   | [ATan(float x)](#float-atanfloat-x)                                                                                                    |
| float   | [ATan2(float y, float x)](#float-atan2float-y-float-x)                                                                                 |
| float   | [Lerp(float x, float y, float t)](#float-lerpfloat-x-float-y-float-t)                                                                  |
| float   | [Sqrt(float x)](#float-sqrtfloat-x)                                                                                                    |
| float   | [Pow(float value, float power)](#float-powfloat-value-float-power)                                                                     |
| float   | [EaseInSine(float t)](#easing)                                                                                                         |
| float   | [EaseOutSine(float t)](#easing)                                                                                                        |
| float   | [EaseInOutSine(float t)](#easing)                                                                                                      |
| float   | [EaseInQuad(float t)](#easing)                                                                                                         |
| float   | [EaseOutQuad(float t)](#easing)                                                                                                        |
| float   | [EaseInOutQuad(float t)](#easing)                                                                                                      |
| float   | [EaseInCubic(float t)](#easing)                                                                                                        |
| float   | [EaseOutCubic(float t)](#easing)                                                                                                       |
| float   | [EaseInOutCubic(float t)](#easing)                                                                                                     |
| float   | [EaseInExpo(float t)](#easing)                                                                                                         |
| float   | [EaseOutExpo(float t)](#easing)                                                                                                        |
| float   | [EaseInOutExpo(float t)](#easing)                                                                                                      |
| float   | [EaseInBack(float t)](#easing)                                                                                                         |
| float   | [EaseOutBack(float t)](#easing)                                                                                                        |
| float   | [EaseInOutBack(float t)](#easing)                                                                                                      |
| float   | [GetWindowScale()](#float-getwindowscale)                                                                                              |
| float   | [GetWindowWidth()](#float-getwindowwidth)                                                                                              |
| float   | [GetWindowHeight()](#float-getwindowheight)                                                                                            |
| float   | [GetWindowHeight()](#float-getwindowheight)                                                                                            |
| float   | [GetButtonPlace()](#float-getbuttonplace)                                                                                              |
| float   | [GetButtonPlaceTarget()](#float-getbuttonplacetarget)                                                                                  |
| void    | [SetButtonPlaceTarget(float target)](#void-setbuttonplacetargetfloat-target)                                                           |
| float   | [GetCardPlace()](#float-getcardplace)                                                                                                  |
| float   | [GetCardPlaceTarget()](#float-getcardplacetarget)                                                                                      |
| void    | [SetCardPlaceTarget(float target)](#void-setcardplacetargetfloat-target)                                                               |

### Gameplay Values

#### int GetMembers()

```c++
    if (GetMembers()<2) return;
```

Returns the number of players you have. 1 for solo, 2 for duo and 3 for a team.

#### int GetStage()

```c++
    // end early if in Chao Garden
    if (GetStage() == 999) {
        return;
    }
```

Returns the StageID. After official stages, its different for everybody, so only use for official stages/modes. Examples include

- -1 = Island
- 0 = Menu
- 1 = Bridge Lake
- 999 = Chao Garden

#### int GetActNo()

```c++
    // end early if in act 1
    i = GetActNo();
    if (i == 1) return;
```

Returns the act number you're on.

#### int GetMission()

```c++
    // run code only on normal goal acts
    if (GetMission() == 1) {
       //mission exclusive code here
    }
```

Returns the mission type. [Values are present here](/swdx-mod-docs/Stage/media/#mission-type).

#### int GetMode()

```c++
    // Time Attack sets rings to 0
    if (GetMode() == 1) {
       SetRings(0);
    }
```

Returns the mode.

Values include:

| No  | Mode                 |
| --- | -------------------- |
| 0   | Action Stages/Normal |
| 1   | Time Attack          |
| 2   | Chao Garden          |
| 3   | Island               |
| 4   | Tutorials            |
| 5   | Colosseum            |

#### int GetOnlineMode()

```c++
    // Time Attack sets rings to 0
    if (GetOnlineMode() == 3) {
     //
    }
```

Returns the online game-type.

Values include:

| No  | Mode        |
| --- | ----------- |
| 0   | Free Roam   |
| 1   | Tag         |
| 2   | Hide & Seek |
| 3   | Race        |

#### int GetGameType()

```c++
    if (GetGameType() == 3) {
     //
    }
```

Returns the online game-state. Best paired with [GetOnlineMode](#int-getonlinemode)

Values include:

| No  | State (Tag) | State (Race)        | State (H&S) |
| --- | ----------- | ------------------- | ----------- |
| 0   |             | Waiting for players |             |
| 1   | Mode Start  | Countdown           | Mode Start  |
| 2   | Hide & Seek | Race                | Hide        |
| 3   | Game Over   | Race Finished       | Seek        |
| 4   |             | Vote                | Game Over   |

This always returns 0 in Free Roam.

#### int GetRings()

```c++
    if (GetRings() == 67) {
        player.Die();
    }
```

Returns the number of rings collected.

#### void SetRings(int rings)

```c++
    if (GetRings() == 67) {
        SetRings(GetRings()+90);
    }
```

Sets the number of rings collected.

#### int GetScore()

```c++
    if (GetScore() > 67890) {
        player.Goal();
    }
```

Returns the score.

#### void SetScore(int score)

```c++
    if (GetRings() == 67) {
        SetScore(99999);
    }
```

Sets the score.

#### int GetGauge()

```c++
    if (GetGauge() <= 50) {
        player.action = 7;
    } else {
        player.action = 6;
    }
```

Returns the gauge energy. This can be used to lock moves behind gauge

#### void SetGauge(int energy)

```c++
    if (GetGauge() >= 50) {
        player.action = 6;
        SetGauge(GetGauge()-50)
    }
```

Sets the gauge energy.

#### int GetTime()

```c++
    if (GetTime() >= 180000) {
         // after 3 minutes
        player.Die();
    }
```

Returns the gameplay timer, in units of milliseconds.

#### void SetTime(int time)

```c++
    if (GetGauge() == 100) {
        SetTime(GetTime()/2);
        PlaySound(Sound_CharacterChange);
        SetGauge(0);
    }
```

Sets the gameplay timer, in units of milliseconds.

#### int GetLife()

```c++
    if (GetLife() < 2) {
        SetScore(GetScore()/10);
    }
```

Returns the number of lives left.

#### void SetLife(int life)

```c++
    //add a life at full gauge
    if (GetGauge() == 100) {
        SetLife(GetLife()+1);
        PlaySound(Sound_1Up);
        SetGauge(0);
    }
```

Sets the number of lives.

### Timing

#### float GetDeltaTime()

```c
   float speed = 9 * GetDeltaTime();
   // the player will move at 9 units a second
   player.SetSpeed(speed);
```

Returns a delta value, which is the time difference between the current and previous frame. Use this to make logic that does not vary by frame.

#### float GetSecs()

```c++
    player.flyTimer = 4*GetSecs();
```

Similar to [`GetDeltaTime`](#float-getdeltatime), but used internally for any timers.

#### float TimerValue()

```c++
    player.flyTimer -= TimerValue();
```

This is used internally for decrementing any timers. if making your own timers instead, use this instead:

```c++
    float sampletimer = 4;
    sampleTimer-=1*GetDeltaTime();
```

#### float GetTimerValue()

Returns the global timer value used internally by the game. This is generally the frame-independent seconds value, and is primarily intended for game-system timers. Use this to subtract or add to timers read by the game.

### Audio

#### int PlaySound(int soundHandle)

```c++
    int sampleChannel = 0;
    // Don't play if already playing
    if (ChannelPlaying(sampleChannel) == 1) {
        sampleChannel = PlaySound(Sound_Media);
    }
```

Plays `soundhandle`. This is a 2D sound. The int returned can be passed to a channel handle, which allows you to control audio playback using channel commands.

You can also use the [built in Sound Enum](enums.md#sound). The sound enum is the same as the sound's filename, without the `.ogg`, and prefixed with `Sound_`. i.e. `9` and `Sound_1Up` are both the same values.

#### int EmitSound(int soundHandle, int pivot)

```c++
    int sampleChannel = 0;
    // Don't play if already playing
    if (ChannelPlaying(sampleChannel) == 0) {
        sampleChannel = EmitSound(Sound_Media,player.obj.entity);
    }
```

Plays `soundhandle` at a pivot. The int returned can be passed to a channel handle, which allows you to control audio playback using channel commands.

You can also use the built in [Sound Enum](enums.md#sound).

#### int ChannelPlaying(int channelHandle)

```c++
    int sampleChannel = 0;
    // Don't play if already playing
    if (ChannelPlaying(sampleChannel) == 0) {
        sampleChannel = EmitSound(299,player.obj.entity);
    }
```

Returns `1` if a channel is playing a sound. Otherwise, returns `0`. Good for looping a sound if it stops playing, or having logic only run while a sound is playing.

#### void PauseChannel(int channelHandle)

```c++
    if (ChannelPlaying(sampleChannel) == 1) {
        PauseChannel(sampleChannel);
    }
```

Pauses the sound playing on the channel.

#### void ResumeChannel(int channelHandle)

```c++
    if (ChannelPlaying(sampleChannel) == 1) {
        ResumesChannel(sampleChannel);
    }
```

Resumes the sound playing on the channel from when it was paused.

#### void StopChannel(int channelHandle)

```c++
    // Stop playing a sound when a player jumps
    if (player.action == 2) {
        StopChannel(sampleChannel);
    }
```

Stops the sound playing on the channel.

#### void SetChannelVolume(int channelHandle, float volume)

```c++
    if (ChannelPlaying(sampleChannel) == 0) {
        sampleChannel = EmitSound(299,player.obj.entity);
        SetChannelVolume(sampleChannel,GetSoundVolume())
    }
```

Sets the volume of a channel. You should do this if you make a new channel, as otherwise it will be unaffected by volume settings! Use either [`GetMusicVolume`](#float-getmusicvolume), [`GetSoundVolume`](#float-getsoundvolume), [`GetVoiceVolume`](#float-getvoicevolume) or [`GetAmbientVolume`](#float-getambientvolume) depending on what best fits.

#### void SetChannelPitch(int channelHandle, int hertz)

```c++
    if (ChannelPlaying(sampleChannel) == 0) {
        sampleChannel = EmitSound(299,player.obj.entity);
        SetChannelPitch(sampleChannel,96000)
    }
```

Sets the pitch of a channel via its `hertz`. You will need to know the sample rate of the sound. For example, setting a pitch of 88000 to a channel with a 44000hz sound would double its pitch.

#### float GetMusicVolume()

```c++
    sampleChannel = PlaySound(299);
    SetChannelVolume(sampleChannel,GetMusicVolume())
```

Returns the music volume defined in the game's settings, in the range of 0 to 1.

#### float GetSoundVolume()

```c++
    sampleChannel = EmitSound(299,player.obj.entity);
    SetChannelVolume(sampleChannel,GetSoundVolume())
```

Returns the sound volume defined in the game's settings, in the range of 0 to 1.

#### float GetVoiceVolume()

```c++
    sampleChannel = EmitSound(299,player.obj.entity);
    SetChannelVolume(sampleChannel,GetVoiceVolume())
```

Returns the voice volume defined in the game's settings, in the range of 0 to 1.

#### float GetAmbientVolume()

```c++
    sampleChannel = PlaySound(24); // rain ambience
    SetChannelVolume(sampleChannel,GetAmbientVolume())
```

Returns the ambience volume defined in the game's settings, in the range of 0 to 1.

### Entity

#### int CreatePivot(int parent = 0)

```c
    int creatureTarget = CreatePivot();
    Vector @targetVec = Vector(player.obj.position.x - 2, player.obj.position.y + 10, player.obj.position.z - 5);
    PositionEntity(creatureTarget, @targetVec);
    float creatureDistance = GetEntityDistance(creaturePivot, creatureTarget);
    if (creatureDistance > 5)
    {
        PointEntity(creaturePivot, creatureTarget); //points the object to the target above the player
        MoveEntity(creaturePivot, 0, 0, creatureDistance/50 * GetDeltaTime()); // move to the target.
        RotateEntity(creature, 0.0, GetEntityYaw(creaturePivot), 0.0,1); //keeps the mesh upright.
    }
    FreeEntity(creatureTarget)
```

Creates a blank entity, returning its handle. If you want to make it a child of an entity, you can add a parent parameter.

Any entities created must also be freed with [FreeEntity](#void-freeentityint-entity) when done being used. Otherwise, you risk memory leaks!
Also make sure if your entity has children, i.e. particles, they are freed first, as otherwise it may crash.

#### int CreatePrimitive(int primitive,int parent = 0)

```c
    int creatureTarget = CreatePivot();
    int creature = CreatePrimitive(PrimitiveType_Cube,creatureTarget);
```

Creates a primitive, returning its handle. If you want to make it a child of an entity, you can add a parent parameter. This cube is 1 unit high and can be scaled with commands.

You can use the [PrimitiveType enum](enums.md#primitivetype) to determine the primitive.

Any entities created must also be freed with [FreeEntity](#void-freeentityint-entity) when done being used. Otherwise, you risk memory leaks!
Also make sure if your entity has children, i.e. particles, they are freed first, as otherwise it may crash.

#### int LoadModel(int model,int parent = 0)

```c
    int creatureTarget = CreatePivot();
    int creature = LoadModel(Mesh_Flicky1,creatureTarget);
    if (IsAnimating(creature) == 0) {
        AnimateEntity(creature,1,Playback_Loop,30); // animate the model if it is not already
    }
```

Adds a copy of a model already in the game and returns its handle. Unlike loading your own models, the scale and animations are pre-loaded, reducing performance cost.

You can use the [Mesh enum](enums.md#mesh) to determine the model.

Any entities created must also be freed with [FreeEntity](#void-freeentityint-entity) when done being used. Otherwise, you risk memory leaks!
Also make sure if your entity has children, i.e. particles, they are freed first, as otherwise it may crash.

#### void PositionEntity(int entity, float x, float y, float z, int global)

```c
    // for example if player is at x=100, y=64, z=1000
    int shield = LoadModel(Mesh_ShieldCyber);
    PositionEntity(shield, player.obj.position.x, player.obj.position.y + 2, player.obj.position.z);
    // shield is now positioned at 100,66,1000
```

Positions an entity in world space. `global` is an optional parameter, defaulting to 1. Setting it to 0 positions the entity relative to its parent's position.

#### void PositionEntity(int entity, Vector vec, int global)

```c
    Vector @posVec = Vector(100,66,1000);
    int shield = LoadModel(Mesh_ShieldCyber);
    //spawns at origin as no parent is specified
    PositionEntity(shield, @posVec);
    // shield is now positioned at 100,66,1000
    RotateEntity(shield, 0,90,0);
    //shield is now rotated 90 degrees.
    PositionEntity(shield, @posVec);
    // shield is still positioned at 100,66,1000
```

Positions an entity in world space. `global` is an optional parameter, defaulting to 1. Setting it to 0 positions the entity relative to its parent's position.

#### void TranslateEntity(int entity, Vector vec, int global)

```c
    Vector @posVec = Vector(100,66,1000);
    int shield = LoadModel(Mesh_ShieldCyber);
    //spawns at origin as no parent is specified
    TranslateEntity(shield, @posVec);
    // shield is now positioned at 100,66,1000
    RotateEntity(shield, 0,90,0);
    //shield is now rotated 90 degrees.
    TranslateEntity(shield, @posVec);
    // shield is now positioned at 200,132,2000
```

Translates an entity from its original position disregarding its rotation. `global` is an optional parameter, defaulting to 1. Setting it to 0 positions the entity relative to its parent's position.

#### void TranslateEntity(int entity, float x, float y, float z, int global)

```c
    int shield = LoadModel(Mesh_ShieldCyber);
    //spawns at origin as no parent is specified
    TranslateEntity(shield,100,66,1000);
    // shield is now positioned at 100,66,1000
    RotateEntity(shield, 0,90,0);
    //shield is now rotated 90 degrees.
    TranslateEntity(shield, 100,66,1000);
    // shield is now positioned at 200,132,2000
```

Translates an entity from its original position disregarding its rotation. `global` is an optional parameter, defaulting to 1. Setting it to 0 positions the entity relative to its parent's position.

#### void MoveEntity(int entity, Vector vec)

```c
    Vector @posVec = Vector(100,66,1000);
    int shield = LoadModel(Mesh_ShieldCyber);
    //spawns at origin as no parent is specified
    MoveEntity(shield, @posVec);
    // shield is now positioned at 100,66,1000
    RotateEntity(shield, 0,90,0);
    //shield is now rotated 90 degrees.
    MoveEntity(shield, @posVec);
    // shield is now positioned at 1100,132,900
```

Moves an entity from its original position disregarding its position, so a positive z axis would move an object forward relative to its own rotation.

#### void MoveEntity(int entity, float x, float y, float z)

```c
    int shield = LoadModel(Mesh_ShieldCyber);
    //spawns at origin as no parent is specified
    MoveEntity(shield, 100,66,1000);
    // shield is now positioned at 100,66,1000
    RotateEntity(shield, 0,90,0);
    //shield is now rotated 90 degrees.
    MoveEntity(shield, 100,66,1000);
    // shield is now positioned at 1100,132,900
```

Moves an entity from its original position disregarding its position, so a positive z axis would move an object forward relative to its own rotation.

#### void FreeEntity(int entity)

```c++
    if (player.action == Action_Die) {
        FreeEntity(creature);
    }
```

Frees the entity from memory, including all of its children. This will also set the value of its handle to 0.

WARNING. Make sure its children are not accessed later in the code, as it will crash!

#### float GetEntityDistance(int entity1, int entity2)

```c++
    if (GetEntityDistance(player.obj.entity, newobj.entity) < 1) {
        player.Hit();
    }
```

Returns the distance between two pivots.

#### void PointEntity(int entity1, int entity2, float speed, int yawonly)

Points `entity1` smoothly toward `entity2`. `speed` controls the turn rate and `yawonly` set to `1` limits the operation to yaw; set it to `0` to point in all axes.

```c++
    PointEntity(creature, player.obj.entity, 5.0, 1);
```

#### void ScaleEntity(int entity, float x, float y, float z, int global)

Scales an entity by the supplied x, y, and z factors. `global` defaults to `1`; set it to `0` to use local scaling.

#### void GetEntityPosition(int entity, int global)

Gets the entity's position. `global` defaults to `1`; set it to `0` to get the position relative to the entity's parent.

#### void RotateEntity(int entity, float pitch, float yaw, float roll, int global)

Sets an entity's pitch, yaw, and roll. `global` defaults to `1`; set it to `0` to rotate relative to the parent.

#### void RotateEntity(int entity, Vector vec, int global)

Sets an entity's rotation using a Vector. `global` defaults to `1`; set it to `0` to rotate relative to the parent.

#### void TurnEntity(int entity, float pitch, float yaw, float roll, int global)

Rotates an entity by the supplied pitch, yaw, and roll offsets. `global` defaults to `1`; set it to `0` for a local turn.

#### void TurnEntity(int entity, Vector vec, int global)

Rotates an entity by the offsets in `vec`. `global` defaults to `1`; set it to `0` for a local turn.

#### float GetEntityPitch(int entity, int global)

Returns the entity's pitch. `global` defaults to `1`; set it to `0` to get the local pitch.

#### float GetEntityYaw(int entity, int global)

Returns the entity's yaw. `global` defaults to `1`; set it to `0` to get the local yaw.

#### float GetEntityRoll(int entity, int global)

Returns the entity's roll. `global` defaults to `1`; set it to `0` to get the local roll.

#### float GetEntityX(int entity, int global)

Returns the entity's X position. `global` defaults to `1`; set it to `0` to get the local position.

#### float GetEntityY(int entity, int global)

Returns the entity's Y position. `global` defaults to `1`; set it to `0` to get the local position.

#### float GetEntityZ(int entity, int global)

Returns the entity's Z position. `global` defaults to `1`; set it to `0` to get the local position.

#### int GetBone(int entity, int name)

```c
{
  myBone = GetBone(player.obj.mesh, to_b3d_str("handR"));
  Vector @pos = Vector(GetEntityX(myBone),GetEntityY(myBone),GetEntityZ(myBone));
}
```

Returns the child entity handle matching the bone name. This can let you move that bone or create anything using its information. `to_b3d_str` must wrap the string.

#### void AnimateEntity(int entity, int sequence, int mode, float speed, float lerp)

Starts or changes the entity animation. `sequence` selects the animation id, `mode` uses a [Playback value](), `speed` is in frames per second, and `lerp` controls the transition amount.

#### int IsAnimating(int entity)

Returns `1` while the entity is animating, or `0` otherwise. Can be used to only make a sound/trigger an event once the animation finishes.

#### int SetCameraAnimation(int path)

Loads and plays an animated camera mesh relative to the current stage's `path`. This is a string converted via `to_b3d_str`. Returns the animation entity handle, `-1` if the filepath is invalid, or `0` if the file cannot be loaded.

#### void SetCameraOverride(int value)

When `value` is `1`, enables camera override mode. When `0`, restores the camera to the stage root.

#### int GetCameraOverride()

Returns `1` while camera override is enabled, or `0` otherwise.

#### void ShakeCamera(float time)

Shakes the active camera for `time` seconds.

#### void AlignEntityToVector(int entity, Vector align, int axis, float amount)

Aligns the entity toward `align`. `axis` selects the entity axis to align and `amount` controls how strongly the alignment is applied.

#### void AlignEntityToVector(int entity, float x, float y, float z, int axis, float amount)

Aligns the entity toward the vector `(x, y, z)`. `axis` selects the entity axis to align and `amount` controls how strongly the alignment is applied.

#### float PickedX()

Returns the x coordinate of the most recently picked point from Player's raycast.

#### float PickedY()

Returns the y coordinate of the most recently picked point from Player's raycast.

#### float PickedZ()

Returns the z coordinate of the most recently picked point from Player's raycast.

#### float DrawControlTip(int tip, int action, int gap, int hold)

```c++
    void ControlTip(Player @player, int start, int tipType) {
        int i = start;
        if (player.motion.grounded == 1.0) {
            i = DrawControlTip(to_b3d_str("Super Peelout"), BUTTON_SKILL1, i, 1);
        }
        else {
            i = DrawControlTip(to_b3d_str("Drop Dash"), BUTTON_SKILL1, i, 1);
        }
    }
```

Draws a control-tip button and returns the next vertical gap position. `tip` is converted to the displayed text, `action` selects the button icon, `gap` adjusts the tip position, and `hold` optionally controls held-button display.

### Math

#### float Abs(`float num`)

```c++
    float distance = Abs(-12.5); // 12.5
```

Returns the absolute value of `num`.

#### float Min(`float a, float b`)

```c++
    float value = Min(10.0, 4.0); // 4.0
```

Returns the smaller of `a` and `b`.

#### float Max(`float a, float b`)

```c++
    float value = Max(10.0, 4.0); // 10.0
```

Returns the larger of `a` and `b`.

#### float Cos(`float angle`)

```c++
    float a;
    a = Cos(0);  // a is 1.0
    a = Cos(180);// a is -1.0
    a = Cos(90); // a is 0.0
```

Returns the cosine of angle `angle` in degrees.

#### float Sin(`float angle`)

```c++
    float a;
    a = Sin(90); // a is 1.0
    a = Sin(270);// a is -1.0
    a = Sin(180);  // a is 0.0
```

Returns the sine of angle `angle` in degrees.

#### float Tan(`float angle`)

```c++
    float a;
    a = Tan(45); // a is 1.0
    a = Tan(-45); // a is -1.0
    a = Tan(0); // a is 0.0
```

Returns the tangent of angle `angle` in degrees.

#### float ACos(`float x`)

```c++
    float a;
    a = ACos(0);  // a is 1.0
    a = ACos(-1);// a is 180
    a = ACos(0); // a is 0.0
```

Returns the inverse cosine of `x`. It is in the range 0 to +180 degrees.

#### float ASin(`float x`)

```c++
    float a;
    a = ASin(1); // a is 90
    a = ASin(-1);// a is -90
    a = ASin(0);  // a is 0.0
```

Returns the iverse sine of `x`. It is in the range -90 to +90 degrees.

#### float ATan(`float x`)

```c++
    float a;
    a = ATan(1); // a is 45
    a = ATan(-1);// a is -45
    a = ATan(0);  // a is 0.0
```

Returns the iverse tangent of `x`. It is in the range -90 to +90 degrees.

#### float ATan2(`float y, float x`)

```c++
    float a;
    a = ATan2(0,-1); // a is 45
```

Returns the iverse tangent of `y`/`x`. It is in the range -180 to +180 degrees. Suppose you have two objects and you want to aim the first at the second. `ATan2( y2 - y1, x2 - x1 )` gives the proper orientation for object1.

Important note: The Y coordinate comes first, by convention.

#### float Lerp(`float x, float y, float t`)

```c++
    float x = 0.5;
    float y = 1.0;
    float t = 0.75;
    a = Lerp(x,y,t); // a is 0.875
```

Gets a linear interpolated value between x and y. Outputs `x` if `t`=0 and `y` if `t`=1.`t` must be between 0.0 and 1.0. for example, `t` at 0.5 would be halfway between `x` and `y`.

#### float Sqrt(`float x`)

```c++
    a = Sqrt(4); // a is 2
    a = Sqrt(100); // a is 10
```

Returns the square root of `x`.

#### float Pow(`float value, float power`)

```c++
    a = Pow(3,2); // a is 9
    a = Pow(3,3); // a is 27
    a = Pow(3,4); // a is 81
```

Returns the `value` to the power of `power`. the `^` operator that is used in some languages does not work, as thats reserved for bitwise operators.

#### Easing

These following functions return the interpolated value for float `t`. If your movements feel stiff, try passing the `t` value into one of these. To visualise the differences, use the [Easings Cheat Sheet](https://easings.net).

From the ones in that Cheat Sheet, the following are available to use:

- Sine
- Quad
- Cubic
- Expo
- Back

#### float GetWindowScale()

Returns the scale of the window. Multiply most values with this to have consistent UI scaling regardless of resolution.

#### float GetWindowWidth()

Returns the width of the window in pixels. Good for aligning UI to the left.

#### float GetWindowHeight()

Returns the height of the window in pixels. Good for aligning UI to the bottom.

#### float GetButtonPlace()

Returns the position of buttons in that menu style. This is what all things with horizontal transitions move with, so use this

#### float GetButtonPlaceTarget()

Returns the destination of buttons in that menu style. This is what all things with horizontal transitions move with, so use this to change where the button place should move when the menu is.

#### void SetButtonPlaceTarget(float target)

Sets the destination of buttons for the next transition. This is what all things with horizontal transitions move with, so use this to change where the button place should move when the menu is.

#### float GetCardPlace()

Returns the position of card in that menu style. This is what all things with vertical transitions move with, so use this

#### float GetCardPlaceTarget()

Returns the destination of card in that menu style. This is what all things with vertical transitions move with, so use this to change where the button place should move when the menu is.

#### void SetCardPlaceTarget(float target)

Sets the destination of card for the next transition. This is what all things with vertical transitions move with, so use this to change where the button place should move when the menu is.
