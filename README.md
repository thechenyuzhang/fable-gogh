# 抹茶堂（初夏モード）— three.js room

A from-scratch [three.js](https://threejs.org/) recreation of the cozy Japanese café room from [gogh.gg](https://gogh.gg), reproduced from a handful of screenshots. Walk around the interior in first person; step through the door onto the porch and into the garden at golden hour.

**Everything is generated in code** — geometry, textures (wood grain, rug, doodles, monstera leaves, flower petals, signage kanji), the sunset sky, the underwater TV animation, swimming aquarium fish, swaying wind chimes, drifting dust motes. No external assets, no build step.

![Screenshot](screenshot.png)

## Run it

It's a single self-contained `index.html`. Just open it in a browser:

```bash
open index.html          # macOS
# or double-click the file, or drag it onto a browser window
```

> three.js is loaded from a CDN, so the first load needs an internet connection.

## Controls

| Key | Action |
| --- | --- |
| **Click** | Lock the mouse / start looking around (`Esc` to release) |
| **W A S D** | Move forward / left / back / right |
| **E / Q** | Move up / down |
| **Shift** | Sprint |
| **Mouse** | Look around |

Walk toward the glowing doorway (under the 抹茶堂 sign) to head out onto the porch and into the garden. Wall collision keeps you inside the room unless you go through the door.

## What's in the scene

- **Interior:** timber-frame café with shoji windows, lattice screens, a clematis vine canopy with purple flowers along the beams, a red-rug lounge with sofa and retro TVs, a low table with matcha sweets, a long counter with a spinning vinyl player, piano, electric guitar, a bookshelf with an aquarium of swimming fish, a doodle "free space" wall, a birdcage, wind chimes, and pools of warm pendant/lamp light.
- **Window view:** an open doorway leads to a porch (table, tea set, candle lantern) and a garden with a gradient sunset sky, a tree, a stone lantern, stepping stones, bushes, a fence, and flower beds.
- **Atmosphere:** a god-ray light shaft from the door, floating dust, three named NPCs (a bunny-eared visitor, a headphoned illustrator, and フェイ in a hat), the 抹茶堂 sign, a live HUD clock, and a spinning "SAME" disc — small nods to the original UI.

## Debug shortcuts

Append to the URL hash:

- `#cam=x,y,z,yaw,pitch` — teleport the camera to a fixed pose
- `&noshadow` — disable shadow mapping
