# Camera

The active game camera. Camera properties are read-only.

## Properties

| Type | Name | Description |
| ---- | ---- | ----------- |
| Vector | `position` | The camera's world position. |
| Vector | `rotation` | The camera's world rotation. |
| Vector | `alignment` | The camera's alignment vector. |

## Functions

| Returns | Name |
| ------- | ---- |
| Camera@ | `GetCamera()` |

### Camera@ GetCamera()

```c
    Camera @camera = GetCamera();
```

Returns a reference to the active game camera.

```c
    Camera @camera = GetCamera();
    float cameraX = camera.position.x;
    float cameraY = camera.position.y;
    float cameraZ = camera.position.z;
```
