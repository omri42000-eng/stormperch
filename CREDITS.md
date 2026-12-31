# Credits

## The four snipers
Maya, Rook, Zuri and Kenji are built from **MakeHuman** data, which its makers released into the public domain (**CC0 1.0**, http://www.makehumancommunity.org): Data Collection AB, Joel Palmius, Jonas Hauquier. The files were read from the npm package `ara3d-data` 1.4.0, whose licence file says the same.

| Taken from there | Made here on top |
|---|---|
| Body shape and its variations, skins, eyes, brows, lashes, four outfits, four pairs of shoes | proportions, muscle growth, field cloth, folds, pores, plate carriers, pouches, backpacks, headsets, goggles, texture and relief sheets, a 27-bone skeleton |
| Hair: ponytail 01, short 02, short 04, afro 01 (MakeHuman); French braid variation (Elvaerwyn), hair 01, 02 and 05 (culturalibre), low bun (RehmanPolanski), two bobs (Margaret Toigo), all CC0 | new hair colours, one grey texture for all styles, shade |

`tools/blender/make_people.py` builds `public/people/`. All movement (running, crouching, aiming, cheering, falling) is worked out by the game's own code in `src/render/person.ts` and `ragdoll.ts`.

## Everything else is made for this game
| What | Where it is made |
|---|---|
| Bricks, barrels, crates, cacti, boats, lighthouse, balloons, flags | `tools/blender/make_props.py`, `kit.py` |
| Skies with clouds: light scattered in air and in clouds with volume, computed point by point | `tools/art/sky.c`, `pictures.py` |
| Leaves, grass and flowers, modelled blade by blade and drawn onto one sheet; palms, bushes, ferns built from it | `tools/art/leaves.py`, `plants.py` |
| Sand, rock, stone, wood, bark, soil, tree tops, waves and foam, worked out from shapes and noise; the meadow is drawn from 24,000 blades | `tools/art/surf.py`, `leaves.py` |
| The islands, cliffs, rocks and stone pillars; the far islands | `tools/blender/make_ground.py`, `tools/art/land.py` |
| Five rifles, the bonus rifle, shotgun, rocket launcher, medkit, ammunition, cash. The rifles follow the proportions and parts of real kinds of sniper rifles; no photo, drawing, name or mark of a maker is used | `tools/blender/make_props.py` |
| Gloved hands and cuffs | `tools/blender/make_gloves.py` |
| Portraits and weapon pictures in the menus | `tools/blender/make_icons.py`, drawn from the models above |
| Sea, sky, sunlight, smoke, fire, dust, bullet trails | `src/render/materials.ts`, `effects.ts`, `particles.ts`, `trail.ts` |
| All sound effects and the music; the gunshots | `src/audio/engine.ts` (Web Audio), `guns.ts` |
| The songs of the crowd: words, tunes, drums and seventy singers worked out from a speech program. No recording and no existing song is used | `tools/crowd/make_songs.py` |
| The boxing glove, the frying pan and the fish; the tongue | `src/render/trump.ts`, `tongue.ts` |
| Icon | drawn as SVG inside `index.html` |

The course of a match is modelled on the mobile game Snipers Duel (Voodoo): hide behind a brick wall, three bullets, change over. No picture, model, sound, text, name or code of that game is used here.

The interface uses fonts already on the player's device. A photo that a player chooses is read on their own device and kept in that browser. It leaves the device in one case only: in a duel with a friend online, the friend's game receives the face to show it.

The people in `tests/photos` are drawn (MakeHuman data, `tools/blender/make_test_faces.py`). None of them exists.

## Reading faces
| What | From | Licence |
|---|---|---|
| BlazeFace and FaceMesh models (`public/face/`) | Google MediaPipe, taken from the npm package `@vladmandic/human` 3.3.6 (MIT) | Apache-2.0, text in `public/face/LICENSE.txt` |
| Shaping the head and laying the photo over it | made here, `src/face/` | - |

## Libraries
| Library | Licence | Used for |
|---|---|---|
| three.js | MIT | 3D drawing (WebGPU and WebGL 2), with its FXAA and its version of AMD FSR 1 (MIT) |
| Rapier (`@dimforge/rapier3d-compat`) | Apache-2.0 | loose bricks |
| TensorFlow.js (core, converter, CPU backend) | Apache-2.0 | running the two face models, loaded with the first photo |
| `@noble/ciphers`, `@noble/curves`, `@noble/hashes` | MIT | encrypting what goes to a friend far away |
| Blender (as the Python module `bpy`), scikit-image | GPL, BSD | making the models; not part of the game |
| meshoptimizer | MIT | making the lighter models; not part of the game |
| eSpeak NG, WORLD (pyworld) | GPL-3.0, BSD | speaking the syllables of the crowd's songs and putting them on notes; not part of the game |
| Vite, TypeScript, Vitest, Playwright, aedes, ws | MIT / Apache-2.0 | building and testing only |

## Movements of the people
The walks, runs, jumps, punches, kicks, falls, the chicken dance and the way back onto the feet were recorded on living people. The data used in this project was obtained from mocap.cs.cmu.edu. The database was created with funding from NSF EIA-0196217. It is free for all uses, also commercial ones. The files were read in the BVH form made by B. Hahne (cgspeed). `tools/motion/moves_list.py` names every recording that is used.

## Services used in a duel by code
Public and free, without an account: the MQTT brokers of EMQX, HiveMQ, Mosquitto and Eclipse, and the Nostr relays damus.io, primal.net, offchain.pub and snort.social pass on encrypted notes; the STUN servers of Google and Cloudflare help to open the direct line. They are contacted only after a player makes or types a code.
