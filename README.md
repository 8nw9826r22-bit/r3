# M2 CS on the winter road

The BMW M2 CS simulator and the winter road demo, joined. A 6.7 km loop round an empty town, by day or by moonlight. All files sit in one folder. No sound.

## Put it online
1. Unzip.
2. On GitHub, make a repository, choose Add file, Upload files, and drag in **all the files** (not the zip, not a folder). There are fewer than 100 and none is over 25 MB.
3. Settings, Pages, Deploy from a branch, `main`, `/ (root)`, Save. The address appears after a minute or two.

Opening index.html by double-click does not work: browsers block it. To try it at home, run `python3 -m http.server` in the folder and open http://localhost:8000.

## Controls
| Key | What it does |
|---|---|
| W S A D or arrows | throttle, brake, steer (let go and it returns to straight) |
| V | next camera: chase, driver, dash cam, wheel (roadside and helicopter during autodrive) |
| G | **Limits**: what the tyres are doing now, a list of your slides, and a report to copy |
| Space | mark this moment in the report |
| C | day or night |
| I | dash-cam picture on or off (it comes on by itself in the dash cam view) |
| Backspace | put the car back on the road where it is |
| Y | autodrive |
| U, O | drive presets, full M Setup menu |
| M, E, Q, 1 to 8, N, R | automatic or sequential, gears |
| H, F, Z, [ ], X | parking brake, start, cruise control, its speed, next dashboard page |
| L, B, comma, full stop, J | lights, high beam, indicators, hazards |
| P, T, K | data panel, hide the readout, key list |

**Places** jumps to ten spots on the loop. **Setup** has units, frames per second, mirrors, sharpness, haze, detail level, tyre temperatures, steering wheels and recording. Phone: hold it sideways and use the sliders. Phones start in light detail. `?q=full`, `?q=light` and `?night` at the end of the address force a choice.

## The Limits panel
It fills itself in. When a tyre slides for more than a moment, the panel notes the speed, the bend, which end went first and what the car did. Tap how it felt ("too early", "too suddenly"), add your own words, press **Copy the report** and paste it into a message. The chart shows where the car lets go against bend radius, with a yellow dot for you.

## What the road is, for the tyres
Old, cracked, patched tarmac on a cold dry winter day, 4 °C.

- **Shape.** Wheel tracks, 200 or so potholes, tar repairs that stand up or have sunk 3 to 12 mm, a 780 m stretch of concrete slabs with a step and a gap every 6 m, and fine roughness from 3.2 m down to 0.1 m long. The picture and the physics use the same height function (`world.js`). The tyres feel it on a 5 x 7 cm grid; the drawn mesh is coarser (28 x 50 cm), so the smallest bumps are felt but not seen.
- **Roughness.** Average International Roughness Index 6.2 m/km, computed with the standard quarter-car model over four wheel paths; 200 m stretches run from 3 to 10. Published scales give about 2.2 to 5.7 for older pavements and 4 to 11 for damaged ones. The spectrum sits around ISO 8608 class C.
- **Grip.** Each wheel looks up what it stands on, with the same formulas that draw it. Compared with the warm, clean test track (1.00): old tarmac 0.88, cracked 0.85, newer 0.93, slabs 0.86, tar repairs 0.82, grit and leaves 0.62, moss 0.55, inside potholes 0.60, gravel verge 0.46, grass 0.40, forest floor 0.38. **These are estimates**, placed inside the wide ranges that crash-investigation tables give for worn asphalt, gravel and grass.
- **Cold tyres.** The Cup 2 is a warm-weather tyre. The loss at low temperature here (about 9% at 20 °C, 14% at 4 °C) is an estimate: I found many warnings that it loses grip, and no measured curve.
- **Not modelled:** wet grip. Damp patches and puddles are drawn, but the tyres treat them as dry.

## Where the car lets go on this road
Measured by driving the physics without graphics on level old tarmac of this roughness, 4 °C, tyres 20 °C at the start.

| Bend radius | Lets go at | Sideways g |
|---|---|---|
| 15 m | 25 mph | 0.85 |
| 30 m | 36 mph | 0.90 |
| 50 m | 46 mph | 0.88 |
| 75 m | 54 mph | 0.79 |
| 113 m (about the tightest here) | 70 mph | 0.88 |
| 170 m | 87 mph | 0.90 |
| 250 m | 103 mph | 0.86 |
| 400 m | 130 mph | 0.86 |

The numbers wobble by a few percent because each run meets different bumps. On the real loop, slopes, banking and potholes shift them too.

- **Stability control on:** no spin in any test: full throttle, lifting off or full braking in a bend up to its limit, and swerves up to 110 mph.
- **Stability control off, full throttle in a bend, hands still:** it spun in 31 of 32 runs, starting from half the limit speed. In bends of 30 to 50 m it takes about half throttle.
- **Off, sudden swerve:** spins from 70 mph with 90 degrees of steering each way, from 50 mph with 150 degrees.
- **Lifting off or braking in a bend, up to 95% of the limit:** no spin, on or off.
- **Stopping from 60 mph:** 44 m on clean tarmac, 62 m in grit, 81 m on the verge. The same car needs 34 m on the warm test track.
- **0 to 60 mph:** 5.3 s here with cold tyres, 3.3 s on the test track.

## What is new in the scene
- Night from a real photographed night sky (Poly Haven, CC0), with the moon as the light. Lit windows, street lamps and chimney lights in the town.
- The car's lamps light everything: road, grass, trees, reflectors on posts and signs.
- The far flats have depth: balconies stand out and windows sit back, from a second picture that stores how deep each point lies. Roofs have shafts, aerials and edges. The power station smokes.
- Barriers, trees, poles, stones, signs, the bus shelter and houses are solid. Saplings give way.
- Sliding tyres leave black marks.

## Known weak spots
- Speed on a real graphics card or phone has not been measured. The counter is on the screen, top left.
- Headlights cast no shadows, and shine through thin things.
- Crashes stop the car but do not dent it. Barriers and trees do not break.
- The car's paint reflects the sky and a general picture of the woods, not the exact surroundings.
- Trees, grass and far buildings have the limits listed in the winter road demo: flat pictures at a distance.
- The car data: 51 figures measured, 41 derived, 245 estimated (`m2cs-data.json`).

## Files
`world.js` place and road shape, `surface.js` road under the tyres, `physics.js` and `electronics.js` car, `contact.js` solid things and tyre marks, `main.js` screen and controls, `limits.js` and `limits-data.js` the Limits panel, `lamps.js` and `lights.js` lamps, `gfx.js`, `ground.js`, `things.js`, `plants.js`, `post.js` the picture. The rest are helpers, pictures and models.

## Car model
"2026 BMW M2 CS" by Ddiaz Design, https://sketchfab.com/3d-models/2026-bmw-m2-cs-c1d48a2fad5146948f9297d38aaf0df9, CC BY-NC-SA 4.0 (http://creativecommons.org/licenses/by-nc-sa/4.0/). The licence requires this credit, does not allow commercial use, and applies to adapted versions too. The file is unchanged; the page separates wheels, discs, lamps, mirrors, screens and steering wheel when it loads. This is a hobby project with no connection to BMW.

## Sources
Poly Haven and ambientCG publish everything under CC0 (no conditions). The files were fetched from a public GitHub copy of both libraries (github.com/zuujis-cc0), then resized and recoloured. Links lead to the originals.

| Item | Library | Author | Used for | Page |
|---|---|---|---|---|
| asphalt_02 | Poly Haven | Rob Tuytel | road, long cracks | https://polyhaven.com/a/asphalt_02 |
| asphalt_04 | Poly Haven | Jenelle van Heerden, Sergej Majboroda | road | https://polyhaven.com/a/asphalt_04 |
| barrel_03 | Poly Haven | Serhii Khromov | barrels | https://polyhaven.com/a/barrel_03 |
| boulder_01 | Poly Haven | Rico Cilliers | boulders | https://polyhaven.com/a/boulder_01 |
| brown_mud_02 | Poly Haven | Rob Tuytel | ditch and mud | https://polyhaven.com/a/brown_mud_02 |
| concrete_road_barrier | Poly Haven | Amal Kumar | barriers | https://polyhaven.com/a/concrete_road_barrier |
| concrete_road_barrier_02 | Poly Haven | Amal Kumar | barriers | https://polyhaven.com/a/concrete_road_barrier_02 |
| damaged_plaster | Poly Haven | Amal Kumar | cottage walls | https://polyhaven.com/a/damaged_plaster |
| dead_tree_trunk | Poly Haven | Rob Tuytel | logs | https://polyhaven.com/a/dead_tree_trunk |
| dead_tree_trunk_02 | Poly Haven | Jenelle van Heerden, Rico Cilliers | logs | https://polyhaven.com/a/dead_tree_trunk_02 |
| dry_branches_medium_01 | Poly Haven | Rico Cilliers | branches | https://polyhaven.com/a/dry_branches_medium_01 |
| dry_decay_leaves | Poly Haven | Amal Kumar | forest floor | https://polyhaven.com/a/dry_decay_leaves |
| fir_sapling_medium | Poly Haven | Rico Cilliers, Rob Tuytel | fir trees (pictures) | https://polyhaven.com/a/fir_sapling_medium |
| fir_tree_01 | Poly Haven | Rico Cilliers, Rob Tuytel | spruce (pictures) | https://polyhaven.com/a/fir_tree_01 |
| forest_leaves_03 | Poly Haven | Dimitrios Savva, Rob Tuytel | forest floor | https://polyhaven.com/a/forest_leaves_03 |
| grass_medium_01 | Poly Haven | Rico Cilliers, Rob Tuytel | grass tufts | https://polyhaven.com/a/grass_medium_01 |
| grass_medium_02 | Poly Haven | Rico Cilliers | grass tufts | https://polyhaven.com/a/grass_medium_02 |
| modular_electricity_poles | Poly Haven | James Ray Cock | wooden poles in the hamlet | https://polyhaven.com/a/modular_electricity_poles |
| modular_factory_facade | Poly Haven | James Ray Cock | the empty factory (picture on a simple shape) | https://polyhaven.com/a/modular_factory_facade |
| old_tyre | Poly Haven | MP | tyres | https://polyhaven.com/a/old_tyre |
| overcast_soil_puresky | Poly Haven | Jarod Guest, Sergej Majboroda | sky and all the light | https://polyhaven.com/a/overcast_soil_puresky |
| painted_wooden_bench | Poly Haven | Kirill Sannikov | bus shelter bench | https://polyhaven.com/a/painted_wooden_bench |
| pine_tree_01 | Poly Haven | Rico Cilliers, Rob Tuytel | pine trees (pictures) | https://polyhaven.com/a/pine_tree_01 |
| qwantani_moon_noon_puresky | Poly Haven | Greg Zaal, Jarod Guest | night sky and moonlight | https://polyhaven.com/a/qwantani_moon_noon_puresky |
| rock_face_01 | Poly Haven | Dario Barresi | rock cuttings | https://polyhaven.com/a/rock_face_01 |
| rock_moss_set_01 | Poly Haven | Kless Gyzen | stones | https://polyhaven.com/a/rock_moss_set_01 |
| rock_moss_set_02 | Poly Haven | Kless Gyzen | stones in the hills | https://polyhaven.com/a/rock_moss_set_02 |
| rocky_trail | Poly Haven | Amal Kumar | shoulder and potholes | https://polyhaven.com/a/rocky_trail |
| roof_09 | Poly Haven | Rob Tuytel | roofs | https://polyhaven.com/a/roof_09 |
| root_cluster_01 | Poly Haven | Jenelle van Heerden, Rico Cilliers | roots on earth banks | https://polyhaven.com/a/root_cluster_01 |
| rough_concrete | Poly Haven | Dimitrios Savva | concrete | https://polyhaven.com/a/rough_concrete |
| rusty_metal_02 | Poly Haven | Rob Tuytel | heating pipe | https://polyhaven.com/a/rusty_metal_02 |
| sparse_grass | Poly Haven | Amal Kumar | verge | https://polyhaven.com/a/sparse_grass |
| tarred_gravel | Poly Haven | Dimitrios Savva | road, dark repairs | https://polyhaven.com/a/tarred_gravel |
| trashbag | Poly Haven | Benny Weimer | rubbish | https://polyhaven.com/a/trashbag |
| tree_stump_01 | Poly Haven | Rob Tuytel | stumps | https://polyhaven.com/a/tree_stump_01 |
| tree_stump_02 | Poly Haven | Rob Tuytel | stumps | https://polyhaven.com/a/tree_stump_02 |
| utility_box_01 | Poly Haven | James Ray Cock | roadside cabinets | https://polyhaven.com/a/utility_box_01 |
| weathered_brown_planks | Poly Haven | Dimitrios Savva, Rico Cilliers | cottage boards | https://polyhaven.com/a/weathered_brown_planks |
| weathered_planks | Poly Haven | Dario Barresi, Dimitrios Savva | cottage boards | https://polyhaven.com/a/weathered_planks |
| withered_grass | Poly Haven | Charlotte Baglioni | verge | https://polyhaven.com/a/withered_grass |
| wood_peeling_paint_weathered | Poly Haven | Dimitrios Savva, Rob Tuytel | cottage trim and doors | https://polyhaven.com/a/wood_peeling_paint_weathered |
| worn_mossy_plasterwall | Poly Haven | Amal Kumar | cottage walls | https://polyhaven.com/a/worn_mossy_plasterwall |
| worn_plaster_wall | Poly Haven | Dimitrios Savva | cottage trim | https://polyhaven.com/a/worn_plaster_wall |
| Asphalt021 | ambientCG |  | road, crazed | https://ambientcg.com/a/Asphalt021 |
| Bark007 | ambientCG |  | bark | https://ambientcg.com/a/Bark007 |
| Bark012 | ambientCG |  | bark | https://ambientcg.com/a/Bark012 |
| Bark014 | ambientCG |  | base of birch bark | https://ambientcg.com/a/Bark014 |
| Foliage002 | ambientCG |  | dry stalks | https://ambientcg.com/a/Foliage002 |
| LeafSet030 | ambientCG |  | fallen leaves | https://ambientcg.com/a/LeafSet030 |

three.js 0.170.0, MIT licence, see three-LICENSE.txt.
