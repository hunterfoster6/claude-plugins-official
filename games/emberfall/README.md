# Emberfall

A cozy fire-tending voxel survival game that runs entirely in a mobile browser from a
single HTML file. Ninety-nine nights in a blocky wilderness, with no enemies and no
hunger meter — the tension is cold and light. Fuel burns about 3x faster after dark,
and if the fire goes out you take cold damage until you get it lit again.

**Play:** open `index.html` in any browser. No build step, no assets, no server.
Three.js is the only dependency and it loads from a CDN.

## The loop

| Phase | What you do |
| --- | --- |
| Day | Chop trees, mine stone, break leaves for apples, explore |
| Dusk | Come back and feed the fire |
| Night | Stay inside the firelight — the radius shrinks as fuel drops |
| Dawn | The night counter ticks up, repeat |

Darkness itself is disorienting, not dangerous. Nothing hunts you. The only way to die
is to let the fire go out after dark and stay cold.

- **Fire & fuel** — the lit radius is real: a full fire lights ~11 blocks, a fire at a
  quarter fuel lights under 5. Standing in it warms you back up.
- **Rain** — storms roll through and drink the fire twice as fast, unless you roof it.
  That is what building is for.
- **Building** — planks and torches from wood (1 wood → 4 planks, or → 3 torches),
  walls from stone, torches to light the ground you have claimed.
- **Apples** — from breaking leaves. A minor heal, not a survival stat.
- **Progression** — nights survived count toward 99; best run saved on the device.

## Controls

Touch — left thumb is a floating joystick, right thumb looks around, on-screen buttons
for jump / mine / place / eat, and a FEED FIRE button that appears only near the campfire.
Desktop — WASD, space, 1-6 to pick a slot, left click mines, right click places, F feeds, E eats.

## How it works

- **World** 96 x 44 x 96 voxels in a flat `Uint8Array`, generated from a seeded
  value-noise fbm with an island falloff and a raised mound under the camp.
- **Rendering** face culling per 16x16 chunk, merged into three buffer geometries each
  (opaque / emissive / water) with baked face shading in vertex colors. Chunks re-mesh
  lazily, at most two per frame, when blocks change.
- **Lighting** per-vertex Lambert with a day/night hemisphere, a directional sun on a
  190-second cycle, a flickering campfire point light, and the three nearest torches.
- **Physics** axis-separated AABB sweep against the voxel grid, with auto-step so you can
  walk up single blocks without jumping. Block targeting is an Amanatides-Woo DDA raycast.
- **Performance** renders to a downscaled buffer with `image-rendering: pixelated` (which
  also gives the chunky look) and adapts the scale between 0.55x and 0.9x from measured FPS.
