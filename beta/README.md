# Just Livin’ — Reimagined

A playable single-player woodland homestead prototype, inspired by the exploration and crafting of [Just Livin](https://tonyispht.github.io/JustLivin/). This is a fresh implementation, not a complete port of the original.

## Play locally

Requires Node.js 20.19+.

```sh
npm install
npm run dev
```

Open the URL printed by Vite. For a production build, use `npm run build` and `npm run preview`.

## Controls

- **WASD / arrows:** camera-relative movement
- **Shift:** sprint, consuming regenerating energy
- **Space:** jump
- **Drag / scroll:** orbit camera / zoom
- **E:** gather wood, collect stones, chop trees, fish, rest, or warm up
- **1–6:** select tools; selecting berries eats one
- **Tab:** backpack
- **B:** crafting and building
- **M:** topographic map
- **J:** journal
- **P:** photo mode, including downloadable PNG captures
- **Escape:** close panels / leave photo mode

Touch devices have a virtual joystick, interaction button, and jump button.

## The first chapter

Gather **6 wood** and **4 stones** along the trail, then press **B** to craft your first campfire. Craft a bench or wildflower planter for the homestead, fish at the lakeside dock, or rest at the cabin to begin a new day. All crafted structures are placed in designated spots at the homestead.

Materials, experience, buildings, day, and position save to browser local storage. Settings includes a confirmed progress reset, adjustable time, graphics quality, weather atmosphere, camera distance, and optional synthesized nature ambience.

## Rendering

Three.js, physically based materials, dynamic sunlight, soft shadows, reflective animated water, procedurally sculpted terrain and mountains, wind-animated instanced grass, needled pine textures, wildflowers, and a skeletal animated traveler. Software renderers automatically use reduced resolution and shadow quality. All runtime assets and fonts are local.

## Scope

The current build focuses on peaceful exploration, gathering, fishing, and a small crafting loop. It does **not** include the original’s combat, multiplayer, full character creator, farming, or freeform building. The terrain is finite; the lake is not swimmable. Weather controls adjust lighting and fog rather than simulating precipitation. The day/night control is an atmospheric lighting approximation.

## Asset credits

- Three.js and its example traveler/Soldier model, water normals, and ground texture: https://github.com/mrdoob/three.js (see upstream asset and source licenses; the Soldier example is credited upstream to Ybot / Mixamo).
- Rock Face 03 diffuse texture: Poly Haven, CC0 — https://polyhaven.com/a/rock_face_03 (desaturated and brightened for use here).
- DM Sans and Libre Caslon Display: Google Fonts, SIL Open Font License.
- Interface icons: Lucide, ISC license.
- All vegetation textures, cabin geometry, map, world layout, and interface are generated or implemented in this project.
