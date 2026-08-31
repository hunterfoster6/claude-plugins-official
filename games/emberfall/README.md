# Emberfall

A voxel survival game that runs entirely in a mobile browser from a single HTML file.
Ninety-nine nights in a blocky wilderness: the campfire is the only thing keeping the
husks and the cold away, and wood is the only thing keeping the campfire.

**Play:** open `index.html` in any browser. No build step, no assets, no server.
Three.js is the only dependency and it loads from a CDN.

## The loop

| Phase | What you do |
| --- | --- |
| Day | Chop trees for wood, mine stone, break leaves for apples |
| Dusk | Feed the campfire — fuel burns ~3x faster after dark |
| Night | Stay inside the firelight; husks recoil from it and close in as it dies |
| Dawn | The night counter ticks up, the husks burn away, repeat |

Let the fire go out at night and you take cold damage while the husks walk right in.
Torches (1 wood → 3) light the ground you build on; planks and stone build walls.

## Controls

Touch — left thumb is a floating joystick, right thumb looks around, on-screen buttons
for jump / mine / place / eat, and a FEED FIRE button that appears near the campfire.
Desktop — WASD, space, 1-6 to pick a slot, left click mines, right click places, F feeds, E eats.

## How it works

- **World** 96 x 44 x 96 voxels in a flat `Uint8Array`, generated from a seeded
  value-noise fbm with an island falloff and a raised mound under the camp.
- **Rendering** greedy-free face culling per 16x16 chunk, merged into three buffer
  geometries each (opaque / emissive / water) with baked face shading in vertex colors.
  Chunks re-mesh lazily, at most two per frame, when blocks change.
- **Lighting** per-vertex Lambert with a day/night hemisphere, a directional sun on a
  190-second cycle, a flickering campfire point light, and the three nearest torches.
- **Physics** axis-separated AABB sweep against the voxel grid, with auto-step so you can
  walk up single blocks without jumping. Block targeting is an Amanatides-Woo DDA raycast.
- **Performance** renders to a downscaled buffer with `image-rendering: pixelated` (which
  also gives the chunky look) and adapts the scale between 0.55x and 0.9x from measured FPS.

Best run is kept in `localStorage`.
