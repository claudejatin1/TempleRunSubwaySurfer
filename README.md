# Relic Rush

An original 3D endless runner in the style of temple-escape games, built as **one HTML file** with no libraries. It has its own small WebGL engine, low-poly art made in code and synthesized music.

Run along a crumbling causeway above the jungle, turn at the corners, and stay ahead of the stone guardians.

## Play

* Open `index.html` in any modern browser (desktop or phone).
* Or turn on **GitHub Pages** (Settings → Pages → Deploy from branch → `main` / root) and play at `https://claudejatin1.github.io/TempleRunSubwaySurfer/`.

## Controls

| Action | Keyboard | Touch / mouse |
|---|---|---|
| Change lane / turn at a corner | ← → or A D | Swipe left / right |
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
