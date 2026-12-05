# The `fog` profile

**Status:** specified 2026-12-02. Registry entry: draft §10, listed since the
first draft and deferred until now.

**Applies to:** flat and VR. Not AR, where the real air is the air (draft §10).

Air that can be seen: a mist along a street, the haze that softens a city's
far edge, the cone of light under a lamp at night. Core draws content in clear
air, however far away it is. This profile says how thick the air is, where,
and in what colour, for a whole world and for places in it.

It speaks the words the `planet` profile's fog speaks (`profiles/client-hints.md`,
the planet's fog and haze), without their `fog-` prefix, so that one world
and one author use one vocabulary whether or not the world is a planet.

## Declaration

```xml
<veml xmlns="http://www.fivesqd.com/schemas/veml/4.0"
      xmlns:fog="http://www.fivesqd.com/schemas/veml/4.0/profiles/fog"
      version="4.0">
  <metadata>
    <title>Harbour street at dusk</title>
    <profile>fog</profile>
  </metadata>
  <environment>
    <fog:fog amount="0.4" height="3" floor="0" color="#c9ced6ff" patchiness="0.5" haze="1"/>
    <entry-point id="default"><position x="0" y="0" z="0"/></entry-point>
    <entity tag="street-lamp">
      <transform><position x="4" y="0" z="-10"/></transform>
      <asset src="assets/lamp.glb"/>
      <entity tag="lamp-light">
        <transform>
          <position x="0" y="2.5" z="0"/>
          <scale x="3" y="5" z="3"/>
        </transform>
        <fog:volume shape="cone" density="0.15" color="#ffe2a8ff" falloff="0.5" glow="0.6"/>
      </entity>
    </entity>
  </environment>
</veml>
```

## Semantics

A document declaring `<profile>fog</profile>` may give the world one
`fog:fog` in its `environment`, and any number of `fog:volume`s.

### Thickness, and what it hides

Both elements describe air by its **thickness** at each point, in hidden
fraction per metre: along a line of sight, the thicknesses of everything the
line passes through **add**, and of what lies at the end of the line a
fraction of `1 − e^(−T)` is hidden, where `T` is the thickness summed along
the line. The line runs from the visitor's eye to the first opaque surface it
meets, or to the end of the world's sky. Fog seen through fog is therefore
thicker, the order things are drawn in never changes what is seen, and a
volume and the whole world's fog combine as one air. Where the line passes
through fogs of different colours, each colours what is hidden in proportion
to the thickness it contributed.

A shell MAY approximate this sum, but MUST keep two of its consequences:

- **The eye inside.** A visitor whose eye is inside a volume, or inside the
  world's fog, sees through it: the thickness counts from the eye, not from
  where the volume's surface would be seen from outside.
- **Surfaces inside.** Where opaque content stands inside a volume or a fog,
  only the air in front of that content counts. A wall that a volume passes
  through is fogged by the part of the volume in front of it, so the volume
  thins evenly to nothing where it meets the wall and never shows a hard edge
  along that line.

### `fog:fog`

The world's fog, at most one; a second is ignored with a warning
(`veml:fog:duplicate`). Its thickness at a point depends only on the point's
height and, with `patchiness`, on where it is.

| attribute | type | default | meaning |
|---|---|---|---|
| `amount` | number, 0..1 | `0` | how thick the fog is at its floor; `1` is 0.02 per metre, enough that half of what lies 35 m away is hidden |
| `height` | number, metres, 0.5..5000, or `none` | `none` | the fog thins by e for every `height` metres above its floor; `none` is the same thickness at every height |
| `floor` | number, metres | `0` | the height the fog lies on; below it the fog is as thick as at it |
| `color` | §4.5 color | `#d1d6dbff` | the fog's colour in full light |
| `patchiness` | number, 0..1 | `0` | how patchy the fog is: `0` the same everywhere, `1` some places clear |
| `haze` | number, 0..4 | `0` | the air's own haze, the same at every height: `1` is a clear day's, hiding half of what is 10 km away |

The figures have reasons. At `amount="1"` a visitor at the fog's floor still
sees the street ahead and loses what is a block away: thicker than that,
visitors lose their way in a world. A clear day's haze at 10 km leaves a city
readable and ends the view before most worlds' content does, which is what
haze is for. Patches SHOULD be about 50 m across, a distance a walker passes
through in under a minute, so that `patchiness` reads as weather rather than
as noise. `height` reaches down to half a metre for a mist lying about the
knees and up to the planet profile's 5000 m, so one range serves both.
Heights are the world's y (core §4.2). `color` is the fog's colour in full light; a shell MAY darken it
where the world is dark, as it darkens a surface of that colour.

Out-of-range numbers are clamped with a warning (`veml:fog:out-of-range`,
once per attribute), never a refused element. `amount="0"` and `haze="0"`
together are no fog.

### `fog:volume`

A place where the air is thicker: a cone of light under a lamp, a headlight's
beam, steam over a vent, a cloud in a valley. A volume is a child of an
entity, or of `environment`. As a child of an entity it is placed, turned,
scaled and moved by that entity's transform, so it goes where the entity
goes; in `environment` it stands in the world frame at the origin. An entity
may carry any number.

| attribute | type | default | meaning |
|---|---|---|---|
| `shape` | `box`, `sphere`, `cylinder` or `cone` | `box` | the volume's shape, the §4.5 primitive of that name: fitting a 1 m cube, centred, a cone's point up |
| `density` | number, 0..1 | `0.5` | how thick it is inside; `1` hides half of what lies 1 m into it |
| `color` | §4.5 color | `#ffffffff` | its colour |
| `falloff` | number, 0..1 | `0.3` | the fraction of the way from its surface to its middle over which it thickens from nothing to `density`, so it has no hard edge |
| `glow` | number, 0..1 | `0` | how much light it gives of its own colour, as a beam of light does; `0` is fog lit only by the world |

**A volume is never solid.** Whatever its entity's `solid` (core §4.1) says,
a volume is never collided with, never stood on, never met by a body, and
never what a press or a pointer selects. It changes only what is seen.

**No world may depend on a volume to hide anything.** A shell MAY draw fewer
volumes than a world places (nearest to the eye first), and a shell that
cannot draw them draws none (Degradation). A world that must hide something
hides it with content.

A `shape` outside the four is a `box`, with `veml:fog:shape`. Out-of-range
numbers clamp as for `fog:fog`.

### Sunbeams

How strongly the sun's beams show through gaps in content is a preference of
the view, not a property of the air: it is the `sunbeams` attribute of
`hints:view` (`profiles/client-hints.md`), which a visitor's settings and
device may override. Fog makes beams easier to see, and a shell that draws
beams SHOULD draw them stronger where the line toward the sun passes through
thicker air.

### With the `planet` profile

A planet's own fog and haze hints (`fog`, `fog-height`, `fog-floor`,
`fog-color`, `fog-patchiness`, `haze`) are the same quantities as `fog:fog`'s
`amount`, `height`, `floor`, `color`, `patchiness` and `haze`. Where a
planet's hint is left at `auto`, a shell reads `fog:fog`'s attribute of the
same meaning before falling back to its own choice, so a world that is also a
planet writes its fog once. Heights on a planet are altitudes. Volumes apply
on planets as anywhere.

## Degradation

1. **A shell without this profile.** `fog:fog` and `fog:volume` are elements
   in a foreign namespace, ignored with a warning (§2). The world is drawn in
   clear air, which is why no world may depend on fog to hide anything.
2. **A shell with this profile on a device that cannot draw all of it.** It
   MUST draw `fog:fog` at least as even fog of `amount` and `color`; it MAY
   drop `height`, `patchiness` and `haze`, in that order. It MAY draw fewer
   volumes, nearest first, or none.
3. **A `fog:volume` whose entity is not drawn** (hidden, or not loaded) is not
   drawn either.

**A shell that implements this profile MUST NOT emit `veml:2:unknown-element`
for the elements it implements** (`sky.md`, Degradation, says why). Where a
shell knows the profile and does not implement it:
`veml:fog:profile-not-implemented`.

## Conformance

Structural (§10): a document with `fog:fog` and volumes inside entities is
valid against the core schema and loads with its entities unchanged; a shell
without the profile emits one `veml:2:unknown-element` per element and
nothing else changes. A shell with it emits none for them, clamps and warns
as above, keeps every volume out of the walkable set and out of selection,
and reports a duplicate `fog:fog`. What is seen is human-audited (§10).

## Schema

Profile vocabulary is in its own namespace,
`http://www.fivesqd.com/schemas/veml/4.0/profiles/fog`, accepted by the core
schema's extension points: `environment`'s for both elements, and `entity`'s
for `fog:volume` (§4.1). A schema for the namespace is deferred, as for `sky`.

## Migration from 3.x

3.x's `lite-fog` (`fog-enabled`, `color`, `density`) is `fog:fog` with
`color` kept and `amount` its `density` divided by 0.02, clamped to 1, with
`height`, `patchiness` and `haze` left out: 3.x fog was even. A `lite-fog`
whose `fog-enabled` is false is no `fog:fog`.

## Bounds

- **Fog that moves on its own** (drifting banks, rising steam). A volume moves
  with its entity, and an author moves the entity.
- **Light shafts that cast shadows.** A volume's `glow` is its own light,
  unshadowed; a beam that is blocked partway is two volumes.
- **Fog that changes with the time of day.** A planet's fog does; a flat
  world's is as written, until a script can change it.
- **Shapes other than the four.** Compose them from several volumes.
