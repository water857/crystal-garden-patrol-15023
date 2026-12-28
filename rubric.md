# Acceptance and Agent play protocol

## Reproducible scoring (100 points, pass >= 85)
| Requirement | Binary checks (all required for points) | Score |
|---|---|---:|
| R1 run / readability | Godot 4.8 launches offline from reference/project.godot; 12×10 map, 3 roles, 3 beds, wells, countdown and controls visible. | 15 |
| R2 commands | 1/2/3, Shift, A, mouse selection, right click and arrows+Enter work; blocked cells rejected; group target positions distinct; shortest route goes around walls. | 20 |
| R3 simulation | On each tick move costs 1; no negative energy/zero energy movement; well idle +3 capped14; only correct role can repair, precisely 6 work pulses, no extra energy drain after completion; live state visible. | 25 |
| R4 finish/reset | Player-equivalent route wins within 60 simulation seconds and shows 3/3; idle time expires and loses; pause/resume preserve state; restart resets all relevant state. | 20 |
| R5 clarity / environment | Original color/number key; energy, mode and progress linked to each role; instructions clear; no third-party assets, network or paid dependency. | 10 |
| R6 evidence / source | Separate openable starter and reference, original brief, this rubric, runnable test.gd and real log; license and version stated. | 10 |

Mandatory gates (even if score >=85): reference opens; winning route possible; no unlicensed supplied materials. A headless pass alone cannot establish visual layout or full desktop input focus; inspect regular desktop run as R1/R5 manual step.

## Agent play
1. Start a normal Godot run (F5) without modifying code. Record engine version and starting screenshot. Locate coordinates using top-left index and 12×10 grid; (x,y) cells centered at (58+52x,181+52y) in logical canvas.
2. Try clicking a gardener, Shift+click another, press A; group order right-click (3,2), verify lines/targets are distinct. Right-click wall (4,1) and confirm invalid notice. Press R to reset.
3. Winning route (use role keys then right-click cell; command multiple roles quickly if desired; wait for arrival and full charge instead of exact real-time sleeps):
   - Moss 1 to (3,2); Fern 2 to (3,2); Dew 3 to (5,6). Wait for all energy 14.
   - Moss to (9,1); Fern to (5,6); Dew to (9,8). Wait until Moss and Dew say Restored, Fern is charged.
   - Fern to (10,5), wait for charged, then (10,4); all three must bloom. Capture winning state, seconds left, and actions.
4. Press R; send Fern to a wrong-color bed or test a boundary using executable fixture; confirm progress remains unchanged. Wells must refill only while stopped. Test pause by Space and observe countdown remains fixed; resume.
5. Press R, wait 60 simulated seconds without action; record loss, then press R and verify clean restart. Record screenshots for start/win/loss where available, along with observations mapped to rubric. Do not fabricate screenshots.
6. Run the provided automated suite and compare current output to the included real transcript. The suite loads main.tscn and pushes actual viewport key and mouse input, using deterministic tick advancement for repeated scenarios. The final assertion exercises the actual elapsed-time _process callback.

## Expected evidence fields
Engine build, command, status code, test count, win tick/time, failure case, criterion IDs and actual observations. Distinguish visual observations from automated state tests.
