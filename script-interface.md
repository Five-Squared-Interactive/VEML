# The script interface

**Status:** started 2026-12-03. This document says how a document's script
runs, names the commands it has, and sorts them into the core and the
capability groups of the draft's §9. Each command's full behaviour, its value
types and its errors are not yet specified here (draft §12); a later revision
adds them, group by group.

A document's behaviour beyond its declarative bindings comes from scripts it
names (draft §8.3). This is what those scripts have.

## 1. How a script runs

- Each document's scripts run in one sandbox of their own, isolated from every
  other document's and from the page or window the shell runs in. A script has
  no access to the shell's interface, the network or the user's files except
  through the commands below.
- A document's scripts share their sandbox: what one defines, the next can use.
  A fresh document starts with a fresh sandbox.
- Timers are the shell's: a script's timer fires when the shell runs it, and a
  shell MAY slow or stop the timers of a world the user cannot see.
- An error in a script stops that script, or that callback, and nothing else:
  the world stays loaded and walkable, and the shell reports the error.
- The action bus (draft §8) is the script's: `world.actions.on` and
  `world.actions.fire`, on the document's own bus.

## 2. The core

The core needs no declaration. Every shell that runs scripts gives every
document's scripts all of it.

- **Values:** `Vector2`, `Vector3`, `Vector4`, `Quaternion`, `Color`,
  `UUID`.
- **The document's own things:** finding entities (`Entity.Get`,
  `Entity.GetByTag`, `Entity.GetAll`), making them (each entity kind's
  `Create`), and on any entity: position, rotation and scale; size; parent and
  children; visibility and highlight; text; whether it is solid
  (`GetSolid`, `SetSolid`); its interaction state when that state is
  `Static` or `Hidden`; deleting and comparing.
- **Lights, sky and environment:** `SetLightType`, `SetLightProperties`,
  `Environment.*`.
- **Characters:** `Move`, `Jump`.
- **Input:** `Input.GetMoveValue`, `Input.GetLookValue`, `Input.GetKeyValue`,
  `Input.IsVR`.
- **The view, read:** `Camera.GetRotation`.
- **Going elsewhere:** `World.LoadWorld`, `World.LoadWebPage`,
  `World.GetQueryParam`, `World.GetWorldLoadState`.
- **Requests to the shell:** `ClientHints.Get`, `ClientHints.Set`.
- **Services:** `console`, `Logging`, `Time`, `setTimeout`,
  `setInterval`, `clearTimeout`, `clearInterval`, `Context`,
  `WorldStorage` (for the visit only).
- **The system:** `world.supports`, `world.system` (§5).

## 3. The groups

A document lists each group its scripts use (draft §9.1).

| Group | Commands |
|---|---|
| `physics` | an entity's interaction state set to `Physical` or `Placing`; `SetPhysicalProperties`, `GetPhysicalProperties` |
| `sound` | `Sound.PlayFile` and the handle it returns (`Stop`, `SetVolume`); on an entity, `GetSoundNames`, `PlaySound`, `StopSound`, `SetSoundVolume` |
| `view-control` | `Camera.SetPosition`, `Camera.SetRotation`, `Camera.AttachToEntity`; on an entity, `PlaceCameraOn` |
| `shell-tools` | `Dock.AddTool`, `Dock.RemoveTool`, `Dock.ClearTools`; `Chat.Post`, `Chat.OnMessage` |

The commands that need a requested capability (draft §9.2) are in no group:

| Requested capability | Commands |
|---|---|
| `position-reporting` | `Camera.GetPosition`, `Camera.AddCameraFollower`, `Camera.RemoveCameraFollower`, `Input.AddRigFollower`, `Input.RemoveRigFollower`, `Input.GetPointerRaycast` |
| `persistent-storage` | `LocalStorage` |

Until the user allows one, its commands answer as if there were nothing to
give: `null`, or `false` for one that changes something.

## 4. When a document and a shell do not match

- **A group the shell lacks.** Each of its commands answers without doing
  anything: a command that reads or makes something answers `null`, and one
  that changes something answers `false`. On an entity, `GetSoundNames`
  answers an empty list. The shell reports `veml:9:unsupported-capability` once
  when the document lists the group.
- **A group the document does not list.** The command works, and the shell
  reports it once per group (draft §9.1).

## 5. What the system supports

`world.supports(name)` answers `true` when the shell has the named
capability or implements the named profile, and `false` otherwise, for any
name, a non-string included. `world.system` is the four facts of draft §9.3,
read fresh each time it is read, as an object the script cannot change:
`presentation`, `touch`, `quality`, `soundReady`.

## 6. Not yet placed

`MakeScreenCanvas` and `MakeWorldCanvas`, on an entity, are in neither the
core nor a group. As commands they do not yet do what their names say, and
whether to keep, change or remove them is open. A document SHOULD NOT rely
on them.
