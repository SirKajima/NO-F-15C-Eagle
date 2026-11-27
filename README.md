# F-15C Eagle for Nuclear Option (0.1.1)

A single-seat air-superiority fighter built on the Blueprinter framework. A BepInEx plugin, F15C.Systems, runs its animations and flight systems. It is built from the F-15E Strike Eagle 0.1.2 build: same War Thunder airframe family, same fixes, and a lighter F-15C game-feel profile.

## Install
Copy these into `Nuclear Option\BepInEx\plugins\F15C\`:
- `F-15C Eagle_0.1.1.nobp`: the aircraft. Needs the Blueprinter plugin.
- `F15C.Systems.dll`: animations, Stability Assist modes and the fixes. Needs BepInEx.
- `F15C.FlightDebug.dll` (optional): flight debug recorder.
  - For every sortie it writes `BepInEx\F15C_Debug\<date>_F15C\events.log` and `telemetry.csv`.
  - F8 drops a MARK; F9 toggles the on-screen readout.

It installs alongside the F-15E; each plugin only acts on its own jet.

Optional: Multi-Missile and the Aryx Weapon Pack. Their weapons appear in the loadout when those mods are installed, and are skipped when they are not. In multiplayer, every player needs the same mods.

## Changes in 0.1.1
- Smooth surface shading. The War Thunder model has flat, per-face normals and split vertices, which showed as stripes and checkered lines on the skin (most visible on the nose). Normals are now averaged across split vertices, including the left/right centreline seam, but only between faces within 40° of each other. Wing edges, intake lips and panel steps stay sharp. Geometry, UVs, liveries and the flight model are unchanged.

## Liveries (built in, selectable in the loadout screen for both BDF and PALA)
- Eagle Gray: the War Thunder F-15C MSIP II default
- Galm 1
- Galm 2
- Mobius 1

## What's in it
- War Thunder F-15C MSIP II model with working animations:
  - control surfaces, flaps, airbrake, canopy
  - landing gear: fold, oleo piston, wheel spin, nose-wheel steering
  - tail-hook fairing, afterburner nozzle petals
  - moving intake cowls, ramps and bypass doors; engine fans
- Landing gear stance:
  - On the ground the jet stands on the compressed (short) piston.
  - At liftoff the piston extends as the weight comes off, then the gear folds.
  - The visible wheels always sit on the physics wheels.
- 2 × F100-PW-220 (66 kN dry, 108 kN with afterburner each) with the FS-12 Revoker exhaust and the flame set deep in the nozzle.
- Stability Assist:
  - On: 9 g, AoA limiter at 30°.
  - Off: up to 11 g with no AoA limiter, plus extra nose authority for high-AoA manoeuvres.
  - Above about 12.6–13.4 g a wing tears off.
- Damage display with F-15C part silhouettes and two engine fire lamps.
- Weapon stations, all seated on the skin, the pylons or the LAU-7 rails:
  - wing rails (outboard and inboard), for AAMs
  - wing pylons, for tanks, bombs, AGMs and rockets
  - four fuselage AAM stations (forward and aft pairs) for AIM-7/AIM-120 class missiles
  - centreline, for tanks, bombs and pods
  - M61A1 20 mm gun
  - tail hook, as a loadout option you can add or remove
- Fixes carried over from the F-15E, Hornet and Tomcat:
  - gear ground-ray fix (no sinking or stuck spawns)
  - wheels spin about their real axle and in the right direction
  - speed-narrowed nose-wheel steering plus an anti-tip stabiliser
  - weight-scaled rotation assist
  - forward-shifted lift centre (no 200-kt takeoff, full AoA available)
  - high-speed rudder limiter
  - see-through canopy glass in first person; the cockpit near-clip fix
  - mounts never collide with the airframe
  - structure assist (no airframe shake)
  - clear targeting camera

## Game-feel profile vs the F-15E
| | F-15C | F-15E |
|---|---|---|
| Empty mass (game) | ~13.1 t | ~15.5 t |
| Internal fuel | 6,100 kg | 9,520 kg with CFTs |
| Max takeoff | 30.8 t | 36.7 t |
| Thrust each (dry / AB) | 66 / 108 kN | 79 / 129 kN |
| Rotation speed | ~112 kt light → 145 kt at max weight | 125 → 157 kt |
| AoA limiter (SA on) | 30° | 28° |

## Settings
Everything is in `BepInEx\config\f15c.eagle.systems.cfg`: animation toggles, g and AoA limits, rotation speeds, the transonic model, structure assist and the over-g failure.

## Credits
The 3D model, textures and the Galm/Mobius liveries come from War Thunder and its community. Mod coded with Claude's Opus 5.5.
