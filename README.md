# Thimblewick — a pop-up papercraft village

A walkable 3D pop-up book scene of a fantasy village at dusk, built in printed card with three.js.

**Quest:** find the wizard Melvin by his tower, collect five glowing ingredients round the village (moon crystal, starcap, golden pumpkin, owl feather, lantern-fruit) and bring them back for the star potion.

- WASD / arrows (or the on-screen stick on phones): walk
- drag: look around
- click: fold the book flat
- buttons: golden hour / dusk / night

Serve the folder over http (e.g. `npx serve .`) and open `index.html` (ES modules don't load from file://).

## Hero model

`hero.glb` (~0.5 MB) is the rigged apprentice with three clips (idle, walk, victory), merged from three Meshy/Mixamo exports (~47 MB each): one shared mesh and skeleton, a 1024 px WebP colour map, no normal or metal-roughness maps, meshopt compression. Walk is driven by the distance walked; victory plays on each find.
