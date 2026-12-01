# Thimblewick — a pop-up papercraft village

A walkable 3D pop-up book scene of a fantasy village at dusk, built in printed card with three.js.

**Three chapters**, one apprentice:
1. **Thimblewick** (sunset) — help the wizard Melvin brew a star potion: 8 items, 3 hidden under houses.
2. **Lanternmere** (dusk) — a canal town whose lanterns went out: cross the bridges, help the boatwoman Marta (7 items, 2 hidden).
3. **Starhollow** (night) — fallen stars in a star-gazers' town: return them with the astronomer Orion (7 items, 2 hidden).

Hidden items only stand up while the book is **folded** — fold it and walk across the flattened town to reach them.
Chapters open in turn (progress is kept in the browser); `#level-2` / `#level-3` in the address jumps to a chapter.

- WASD / arrows (or the on-screen stick on phones): walk
- drag: look around
- click: fold the book flat
- buttons: golden hour / dusk / night

Serve the folder over http (e.g. `npx serve .`) and open `index.html` (ES modules don't load from file://).

## Hero model

`hero.glb` (~0.5 MB) is the rigged apprentice with three clips (idle, walk, victory), merged from three Meshy/Mixamo exports (~47 MB each): one shared mesh and skeleton, a 1024 px WebP colour map, no normal or metal-roughness maps, meshopt compression. Walk is driven by the distance walked; victory plays on each find.
