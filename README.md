# Crystal Garden Patrol | 水晶园的巡游队

An original, non-combat real-time tactics sample for ClawHunt order #15023.
Guide three gardeners, coordinate routes and recharge at wells to restore three crystal beds within 60 simulation seconds.

## Contents
- `brief.md` — original synthetic commission and exact input map / requirements.
- `starter/` — self-contained Godot starter with a static editable map, deliberately no complete game mechanics.
- `reference/` — self-contained playable reference project, including `garden.gd` simulation, `main.gd` drawing and input, and executable `test.gd`.
- `rubric.md` — explicit scored acceptance checklist and Agent play protocol.
- `test-results.txt` — actual clean-environment test log.
- `LICENSE.md` — provenance and permitted uses.

## Run
Get Godot 4.8 stable (tested Linux x86_64, 4.8.stable.official.6b1d9928d). No internet, addons, assets or paid APIs are needed to run these source files. Open reference/project.godot in Godot Project Manager and press F5, or run from a terminal:

```sh
godot --path reference
godot --headless --path reference --script test.gd
godot --headless --path starter --quit-after 8
```

If your container has a read-only home directory, set XDG_CONFIG_HOME, XDG_CACHE_HOME, XDG_DATA_HOME to writable directories before launching. On Linux, run the non-headless command in a desktop session to see graphics. The acceptance log records a headless window/scene test, not a graphical screenshot.

## Play
Select with left click/1–3, Shift to toggle multi-selection, A for all.
Right-click a tile to order a route (or arrows + Enter). Click role cards to select. The pale border identifies selection and colored paths show planned movement. Pause with Space/P or the Pause button. Restart with R or Restart.
Each move costs one energy; wells restore three while stationary. If energy reaches zero away from a well, restart and plan a shorter path. Restore the bed of the matching gardener color with six pulses.
Use the winning route in rubric.md or explore your own.

## Implementation
Deterministic 0.25 s simulation, breadth-first search, distinct group goal cells, role-specific repair, recovery wells, atomic order validation, terminal game states, pause/restart. Drawing and input separated from the simulation. Allies may cross or share cells; paths and group goal cells, not collision avoidance, are the mechanics under evaluation. No music or audio assets.

## Verification boundary
The automated tests verify scene input dispatch, simulation and real fixed-step time behavior, including a full player-equivalent win. A non-headless visual capture was not available on the test host, so visual manual verification is explicitly listed in the rubric rather than represented as a completed screenshot. Actual test output is included.
