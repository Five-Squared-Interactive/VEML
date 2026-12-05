# The `vehicles` profile

**Status:** specified 2026-12-03, cars only. Registry entry: draft §10, listed
since the first draft and deferred until now. Aircraft remain unspecified.

**Applies to:** flat. VR and AR are not yet: a seat that turns the user's view
for them needs comfort rules this profile does not write (draft §10).

A car a visitor gets into and drives: along a street, round a block, from one
part of a world to another. Core moves a visitor on foot and moves entities a
script or physics moves. This profile adds one thing a visitor does with an
entity: sit in it and drive it.

Driving here is a game's driving, not an engineer's. The author says where the
driver sits, how fast it goes and which side the driver gets out, and the shell
does the rest: how it accelerates and turns, what the controls look like. A
world that needs a car to behave exactly as a real one does is a simulation,
and this profile does not try to be one.

## Declaration

```xml
<veml xmlns="http://www.fivesqd.com/schemas/veml/4.0"
      xmlns:vehicle="http://www.fivesqd.com/schemas/veml/4.0/profiles/vehicles"
      version="4.0">
  <metadata>
    <title>Harbour street</title>
    <profile>vehicles</profile>
  </metadata>
  <environment>
    <entry-point id="default"><position x="0" y="0" z="-6"/></entry-point>
    <asset tag="cab" id="cab" src="cab.glb">
      <transform><position x="0" y="0" z="0"/></transform>
      <vehicle:car seat="-0.4 1.15 0.1" speed="14" exit="left" wheels="wheel_*"/>
    </asset>
  </environment>
</veml>
```

The element sits in the entity it makes a car, through core's extension point
for profile elements on an entity (§4.1). The entity's own children, its model
included, go where the car goes, as they go anywhere their entity goes.

## Semantics

### `vehicle:car`

| Attribute | Value | Default | What it says, and why |
|---|---|---|---|
| `seat` | three numbers, metres | `0 1.2 0` | where the driver's eyes are, in the car's frame (core §4.2: +y up, +z forward). The default is a small car's driving seat at its middle; a model whose seat is elsewhere says so, so the driver looks out over its bonnet, not out of its roof. |
| `speed` | number, metres a second, 1 to 60 | `12` | its top speed. 12 m/s (43 km/h) is a town street: fast enough to cross a city block in a few seconds, slow enough to see it. 60 m/s is a motorway's top and more; above it a visitor sees nothing of the world but a blur. |
| `exit` | `left`, `right` or `back` | `left` | the side the driver gets out. Left is the driver's side of a car driven on the right of the road; a world whose cars drive on the left says `right`. |
| `wheels` | a name, `*` standing for any run of characters | none | the model's wheel nodes, by name (`wheel_*`). A car whose wheels neither turn nor steer looks like a model being dragged, so a shell that draws the car SHOULD spin these with its speed and turn the front pair, the half of them nearer its nose, with its steering. Without it the car drives just the same. |

A value outside its range is held to the nearest end of it, and one that is
not a value of its kind is replaced by the default; either way the shell warns
once.

### Getting in

A visitor gets in by **pressing the car** (core §6.1's ordinary activation of
an entity) from near it. How near is the shell's to say, and SHOULD be about
an arm's reach and a step from the car's nearest side. The press is also an
ordinary activation: whatever the world does with a press on that entity, it
still does.

Once in, the visitor's view is at the seat, carried with the car; the visitor
MAY look about freely while it drives.

### Driving

While the visitor is in it:

- **Forward and back** drive it forward and, once it has stopped, backward. A
  shell SHOULD reach the top speed in a few seconds, brake harder than it
  accelerates, and reverse more slowly than it goes forward.
- **Left and right** steer it. A shell SHOULD turn it less sharply the faster
  it goes.
- **The ground.** It keeps to the walkable surface under it (core §4.1 and the
  profiles that make ground), climbing what a visitor on foot could step up,
  and no more.
- **Solids.** It stops at anything solid in its way. It is solid itself, as
  any entity is unless it says otherwise.

### Getting out

A visitor MUST always be able to get out, by a control every input the shell
supports can reach: on a phone as on a desktop. Pressing again SHOULD get out
too.

The driver gets out on the `exit` side, on the ground beside the car. Where
that side is blocked, they get out on another, and where every side is
blocked, on top of the car. A shell MUST NOT put a visitor inside anything
solid.

### One driver

A car has one driver. Pressing a car someone else is driving does not get the
presser in.

In a world whose car is synchronized (core §7), driving it is what moving it
is: whoever drives a synchronized car is the participant moving it, and every
other participant's press is refused while they drive, however still the car
stands. The others see it driven, as they see any synchronized entity move.

## Degradation

1. **A shell without the profile** warns once for each `vehicle:car` (core
   §2) and draws the entity as any entity: a car that stays where it is.
2. **A shell that cannot seat a visitor** (VR and AR, for now) leaves the car
   parked, and says so.
3. **A car without `wheels`**, or whose names match nothing, drives with its
   wheels still.

## Conformance

A conformance entry, `parse-011`, places a `vehicle:car` in each of two
entities and checks that a shell without the profile loads every entity
unchanged and warns once per element. What a driven car does is human-audited (draft §10), as what is drawn
is.

## Schema

Profile elements, in the profile's own namespace, carried by core's extension
point on `entity` (`xs:any ##other lax`). This profile publishes no schema of
its own; a validator without one checks core and passes the element.

## Migration from 3.x

Version 3's `automobile` maps to an entity carrying `vehicle:car`: its mesh to
the entity's model, its wheel sub-meshes to `wheels` by their names. Its mass
and its engine type have no equivalent and are dropped, with a warning.
Version 3's `airplane` has no equivalent yet; it migrates to a plain entity,
flagged for manual review.

## Bounds

- **No aircraft.** A plane needs flight, which is not driving on the ground.
- **No physical simulation.** A car does not roll, skid or tip, and does not
  push what it meets: it stops.
- **No passengers.** One seat, the driver's.
- **Models carrying their own car.** The Open Metaverse Interoperability
  group's vehicle and seat extensions to glTF are the way a model will one day
  say it is a car, where it is driven from and where its wheels are. This
  profile tracks that work rather than leading it, and will read them when they
  settle.
