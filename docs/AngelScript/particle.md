# Particle and Emitter

A Particle is a particle type loaded from an XML particle definition.

An Emitter uses a Particle type to create particles at an entity pivot.

To emit custom particles, both types will be needed.

## Particle Constructors

| Signature |
| --------- |
| `Particle@ Particle()` |
| `Particle@ Particle(int file, int folder)` |

### Particle@ Particle()

Creates an empty particle reference. Do not use this, please use the one with parameters.

### Particle@ Particle(int file, int folder)

```c
    Particle @tauntParticle;
    @tauntParticle = Particle(to_b3d_str("Taunt.xml"), to_b3d_str(from_b3d_str(player.Path())+"Particles/"));
```

Loads a particle definition from `folder + file`. Unlike particles called via enum, these are handled by Angelscript and not the game.
Particle definitions are handled via XML. If you're unsure of how to make one, take a game one from `Data/Particles` and mess around with it!

## Emitter

### Emitter Constructors

| Signature |
| --------- |
| `Emitter@ Emitter()` |

Creates an empty emitter, best put in your constructor.

### Functions

| Returns | Name |
| ------- | ---- |
| void | `Emit(Particle@ p, int pivot, int parented, float size, float alpha, int interval, int character, int insidetype, float timer, int freeOnLifetimeEnd)` |

#### void Emit(...)

```c
    Particle @tauntParticle;
    @tauntParticle = Particle(to_b3d_str("Taunt.xml"), to_b3d_str(from_b3d_str(player.Path())+"Particles/"));
    Emitter @machParticle = Emitter();
    machParticle.Emit(@tauntParticle,player.obj.mesh,0,1,1,0,0);
```

Emits particles from `p` at `pivot`.

| Parameter | Default | Description |
| --------- | ------- | ----------- |
| `p` | - | Particle type to emit. |
| `pivot` | - | Entity used as the particle origin. |
| `parented` | `1` | Whether emitted particles should follow or inherit their pivot. |
| `size` | `1.0` | Particle size multiplier. |
| `alpha` | `1.0` | Particle transparency multiplier. |
| `interval` | `0` | Particle emission interval. |
| `character` | `0` | Character-color value. Will recolor the particle to the character's `trailcolor` |
| `insidetype` | `0` | Internal particle emission type value. Leave this unused |
| `timer` | `0.01` | Particle lifetime timer setting. Adjust if particles start at the wrong time. |
| `freeOnLifetimeEnd` | `0` | Automatically frees emitted particles after their lifetime ends. |

WARNING. Make sure the emitter exists. If using a freeOnLifetimeEnd particle, make sure it doesn't call it again, or you will CRASH!
