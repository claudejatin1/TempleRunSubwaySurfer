# Relic Rush

An original 3D endless runner in the style of temple-escape games, built as **one HTML file** with no libraries. It has its own small WebGL engine, low-poly art made in code and synthesized music.

Run along a crumbling causeway above the jungle, turn at the corners, and stay ahead of the stone guardians.

## Play

* Open `index.html` in any modern browser (desktop or phone).
* Or turn on **GitHub Pages** (Settings → Pages → Deploy from branch → `main` / root) and play at `https://claudejatin1.github.io/TempleRunSubwaySurfer/`.

## Install it

On the [live page](https://claudejatin1.github.io/TempleRunSubwaySurfer/), choose **Install app** or **Add to Home screen** in the browser menu. On an iPhone use Share, then *Add to Home Screen*. The game gets its own icon, opens full screen and works offline.

`manifest.webmanifest`, `icons/` and `sw.js` make this work. `sw.js` fetches new files whenever there is a connection, so it needs no change when the game is updated.

## Controls

| Action | Keyboard | Touch / mouse |
|---|---|---|
| Move across the path | Hold ← → or A D | Tilt the phone (drag if no tilt sensor) |
| Turn at a corner | Tap ← → or A D | Swipe left / right |
| Jump | ↑, W or Space | Swipe up |
| Slide (fast-drop while airborne) | ↓ or S | Swipe down |
| Pause | P or Esc | ⏸ button |

## Features

* Path that turns 90° at corners, with an arrow on the end wall that glows to show the direction
* Obstacles: fallen trunks, stone arches, idol blocks, fire vents, gaps and loose rubble (rubble makes you stumble)
* Two stone guardians chase you. Stumble twice in a row and they catch you
* Coins, a score multiplier that grows with distance, and revives paid for with coins
* Power-ups: Magnet, Shield, Wind Dash (auto-turns) and Coin Doubler
* Outfitter shop: upgrade how long power-ups last and unlock 5 outfits
* First-run tutorial, procedural drum soundtrack and sound effects, and saved high scores and coins (localStorage)

## Design-sheet update

* Bronze-framed HUD: coin and gem counters, framed pause button, power-up tiles with timers
* Gems: a rare collectible used to revive (1, 2, then 4 gems), with coins as a fallback
* New obstacles: rolling boulders, spike traps, wooden barriers between torch posts, and rope bridges with missing planks
* Crenellated stone parapets along the path, stepped temple complexes with carved guardian faces on the horizon, more waterfalls
* Tilt steering: tilt the phone to move across the path and collect coins, swipe left/right only to turn at corners (desktop: hold ← → / A D). Uses the orientation sensor with a motion-sensor fallback, recentres at the start of each run, has an on-screen tilt meter and a Tilt sensitivity setting (Low / Normal / High). Tilt needs the game opened as its own page (GitHub Pages link above), not inside an embedded preview
* Environment picker: Golden Temple, Jungle Valley, Moonlit Ruins, Frozen Peaks (snow-covered surfaces, falling snow, icy river) or Endless Day (the day–night cycle)

## Graphics

* Procedurally generated textures (weathered stone with cracks and lichen, bark, moss) with normal maps, projected onto every surface from three directions (triplanar mapping)
* Physically based lighting (GGX specular, Fresnel, skin and leaf translucency) with ACES filmic tone mapping
* Screen-space ambient occlusion (contact shadows), sun light shafts, filmic grain
* A reflective, wind-rippled river in the gorge below with sun glints
* Ivy-covered columns, weeds between flagstones, ferns at column bases, woven fabric and hair shading on the hero, live sparks from torches
* Foliage made from alpha-cut leaf cards: dense tree canopies, ferns, grass, palm fronds and hanging vines that cast dappled shadows

* Real-time sun/moon shadow maps with soft (PCF) edges
* Flickering torchlight point lights, glowing runes, fire and coins with bloom, FXAA, vignette and colour grading
* Time of day that keeps cycling as you run: golden afternoon → sunset → moonlit night with stars and fireflies → dawn
* Procedural sky with drifting clouds, layered mist over the jungle abyss, falling leaves and floating light motes
* Smooth-shaded, rounded models with bump-mapped stone, bark and foliage: a realistically proportioned explorer, rock-hewn guardians, round carved columns, curved stone gateways, irregular flagstones, giant guardian statues, waterfalls, palms, ferns and lush canopy trees
* Graphics setting (Auto / High / Medium / Low). Auto picks a level for your device and drops to a lower one if the frame rate falls
