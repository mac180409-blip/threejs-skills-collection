# Katalog aller Three.js/3D/Game-Skills

Aufruf: `Skill` mit exaktem Namen. Eine Zeile pro Skill.


## Grundlagen & Engine (CloudAI-X, gamedev)

- `threejs-animation` — Keyframe, skeletal and morph-target animation, procedural motion and clip blending, on WebGL or with WebGPU and TSL.
- `threejs-asset-pipeline` — Shrinking glTF assets for three.js with gltf-transform: inspect, validate and optimize commands, Draco, meshopt and quantization, KTX2, WebP and AVIF textures, the loader
- `threejs-fundamentals` — Three.js scene setup: scenes and fog, cameras, the renderer and tone mapping, the animation loop, object hierarchies, transforms, core math and cleanup, on WebGL or with 
- `threejs-geometry` — Creating and shaping three.js geometry: built-in shapes, 3D text, vertex buffers and attributes, merging, instancing, batching, point clouds and lines, on WebGL or with W
- `threejs-gltf-loading` — >
- `threejs-interaction` — Picking with raycasting, camera controls, transform gizmos, drag, hover and box selection for three.js, identical under WebGL and WebGPU.
- `threejs-lighting` — Light types and physical units, shadow maps, HDR environment lighting, light probes, and lighting performance, on WebGL or with WebGPU and TSL.
- `threejs-loaders` — Loading three.js assets: glTF with Draco, meshopt and KTX2 compression, other model formats, textures, HDR and EXR environments, progress, caching, cloning and disposal.
- `threejs-materials` — Choosing and configuring three.js materials - unlit, diffuse, specular, PBR, toon, point and line materials - shared properties like blending and stencil, environment res
- `threejs-materials-lighting` — >
- `threejs-performance` — Measuring and optimizing three.js speed: render statistics, memory counters, fewer draw calls via merging, instancing, batching and LOD, fill rate, shadows, CPU work per 
- `threejs-postprocessing` — Three.js post-processing: composer pass chains, built-in renderer effects, and the WebGPU/TSL node pipeline — bloom, depth of field, ambient occlusion, custom screen effe
- `threejs-react-three-fiber` — Building three.js scenes from React with React Three Fiber and drei: renderer setup, the scene graph as JSX, frame-loop, state and loading hooks, pointer events, and adap
- `threejs-scene-setup` — >
- `threejs-shaders` — Custom GLSL vertex and fragment shaders: uniforms, varyings, shader chunks, extending built-in materials, instanced attributes, plus the same effects as node materials wi
- `threejs-textures` — Three.js textures: image loading, color spaces, UV channels and transforms, texture types from canvas to HDR and KTX2, render targets, texture memory.

## Game-Gesamtworkflow (majidmanzarpour)

- `threejs-3d-generator` — Generate, texture, rig, animate, decimate, convert, and download 3D assets for Three.js games via the Tripo OpenAPI v3.
- `threejs-aaa-graphics-builder` — Upgrade Three.js games from prototype visuals to premium browser graphics: art-direction critique, procedural hero/world model kits, PBR material and texture libraries, l
- `threejs-aaa-vfx-builder` — Author AAA real-time Three.js game VFX: combat abilities, spells, weapon fire, melee slashes, explosions, shields, portals, boosts, and environmental FX.
- `threejs-audio-generator` — Generate, convert, clean, and integrate audio for Three.js browser games with ElevenLabs: sound effects, looping ambience, music tracks and loops (menu, gameplay, boss, v
- `threejs-debug-profiler` — Debug and profile Three.js browser games: blank canvases, HDR bloom NaN blackouts, composer/depth feedback bugs, render and runtime errors, asset and audio loading, anima
- `threejs-game-director` — Entrypoint for building, upgrading, and finishing Three.js browser games.
- `threejs-game-ui-designer` — Design premium Three.js game UI: HUDs, menus, overlays, pause/win/lose screens, settings, icon controls, touch UI, typography, responsive layout, safe areas, text fit, an
- `threejs-gameplay-systems` — Build and iterate playable Three.js game systems: starter scaffold, architecture, design briefs, core loops, level and encounter design, entities, input, camera, collisio
- `threejs-image-generator` — Generate and edit 2D image assets for Three.js games with Google's Gemini image API: concept sheets, image-to-3D inputs, texture and material references, sky and backgrou
- `threejs-qa-release` — Verify and release Three.js browser games: playtest QA, automated bot playtests, mobile and responsive checks, production builds, static-hosting base paths, debug gating,

## Materialien & Realismus

- `3d-cloth-material` — Build convincing woven cloth in Three.js, with a thread-level weave normal map, sheen and anisotropic highlights, folds that never stretch the texture, hems with thicknes
- `3d-high-poly-models` — Create or integrate highly detailed 3D models with smooth silhouettes, shaped surfaces, believable bevels, and close-up geometry, then prepare suitable runtime LODs and l
- `3d-high-resolution-textures` — Build sharp, physically coherent high-resolution materials for 3D rendering with appropriate PBR maps, texel density, UV direction, mipmaps, anisotropic filtering, and pr
- `3d-kasumidera-ultra-realism` — Build or art-direct walkable Three.js environments in Kasumidera’s painterly ultra-realism style.
- `3d-metal-material` — Build hyperrealistic PBR metal in Three.js: steel, brass, gold, copper and iron as true conductors (metalness 1, measured F0 tint, no albedo) with roughness-varied finish
- `3d-paper-material` — Build a paper sheet in Three.js that reads as paper up close — washi, cotton rag or kraft with baked fibre and tooth relief, laid and chain lines, a torn deckle edge with
- `3d-realism-with-dream-loop` — Raise a three.js scene toward a realism target with a scored loop, the way Andon's 3D home was pushed toward "8 out of 10 in terms of quality and realism".
- `3d-retina-resolution` — Render a 3D canvas sharply on Retina and HiDPI displays, including explicit 200 percent resolution, synchronized renderer and post-processing sizes, correct pointer coord
- `3d-wood-lighting-scorecard` — Light carved wood in a dark room in three.js, with procedural grain and pores, one warm key through a window, soft shadows that touch, light shafts, background rays and d
- `3d-wood-material` — Build convincing timber for Three.js as one procedural MeshPhysicalMaterial with growth rings, cathedral figure, pores, medullary rays, checks, tool marks, end grain, and
- `light-photorealistic-threejs-sets` — Bring a Three.js film set toward photographic realism through scale, geometry, material wear, grounding and lighting.
- `texture-3d-game-landscapes` — Texture navigable 3D landscapes with grounded transitions between meadow, gravel, rock, water margins and snow.

## Wetter, Wasser, Himmel, Natur

- `3d-falling-leaves` — Build recognizable falling leaves in world space using instanced geometry, independent tumble, coupled sideways drift, shared wind, scene occlusion, and camera-aware recy
- `3d-four-seasons` — Add coordinated spring, summer, fall, and winter states to a 3D scene, blending foliage, sunlight, sky, ground materials, snow, and particles without rebuilding the world
- `3d-harbour-water` — Build sheltered waterfronts in Three.js with depth-aware reflections of docks and signs, rain rings, boats that ride the swell, and wakes that follow turns.
- `3d-sky-background` — Create a camera-correct sky background for a 3D scene with a procedural atmosphere or panorama, horizon haze, aligned sunlight, and coherent environment lighting.
- `3d-sky-rays` — Add sun shafts and crepuscular rays to a Three.js or equivalent 3D scene, using scene occlusion, a projected sun position, controlled foreground spill, and scalable post-
- `3d-ultra-realistic-water` — Build an ultra-realistic open ocean in Three.js with a deep-water Gerstner spectrum shaded per pixel from analytic derivatives, each wave faded at its own pixel footprint
- `3d-underwater-god-rays` — Add volumetric underwater god rays to a Three.js scene, marching one drifting swell field along every view ray at half resolution so the light shafts converge on the sun,
- `animate-procedural-birds` — Build and animate a small bird in Three.js with a recognizable species silhouette, folding wings, independent head and tail motion, grounded toes and a shadow that holds 
- `build-lens-raindrops` — Add camera-space water drops, rain on glass and windshield beads that bend the live scene.
- `forest-floor-specimen` — Model an animated 3D botanical study with fern fronds, folded pinnae, a moss cushion and grounded stones for a light editorial Journey section.
- `light-shallow-focus-groves` — Compose a three-dimensional woodland behind a portrait or product hero.
- `perching-butterfly` — Animate a small 3D butterfly that banks in flight, approaches an actual plant surface, settles with hinged wings and takes off when disturbed.
- `render-depth-snow` — Build small, windblown Three.js snow with optical depth, irregular translucent ice, bokeh and shutter trails.
- `ride-particles-and-clouds` — Use for forward motion through pollen, seeds or rain below moving 3D cloud layers.
- `threejs-landscape` — Build a live Three.js landscape that stays quiet behind a subject — a noise heightfield on a polar grid so resolution follows the lens, ground coloured by slope and moist
- `threejs-weather` — Put weather into a Three.js scene that reads as weather — rain anchored inside the frustum, a storm that is the rain leaned on rather than a second system, lightning on i
- `woodland-chapter-cameras` — Stage a live Three.js valley with a creek, instanced trees and layered fog across a hero, story chapter and footer using distinct scroll-driven camera poses.

## VFX & Skill-Effekte

- `3d-survey-scan` — Add a replayable world-space survey pulse to an existing Three.js scene.
- `build-interactive-particle-trail` — Build a cursor or touch particle interaction that emits by distance along the traveled segment into a recycled GPU point pool, with optional keyboard-triggered bursts.
- `build-point-cloud-scan` — Build animated 3D scans from actual mesh topology in Three.js or WebGL.
- `build-wireframe-scan-reveal` — Reveal Three.js geometry with an expanding world-space scan whose wire cage leads the solid surface, then burns away.
- `create-game-vfx` — Create readable, performance-safe Three.js game visual effects.
- `fire-smoke-skill-vfx` — Build the effects of a fire skill as one visual language in Three.js.
- `globe-gl` — Use when implementing globe.gl (Globe.GL) for 3D globe data visualization with WebGL/ThreeJS, including setup, data layers (points, arcs, polygons, labels), and integrati
- `globe-particles` — Create a globe-like 3D particle visualization with a dense luminous spherical core and thinner orbital ring or flattened disc.
- `hover-particle-dissolve` — Make a hovered 3D surface break into grains around the actual pointer hit and reassemble when the pointer leaves.
- `ice-frost-skill-vfx` — Build the effects of an ice and frost skill as one visual language in Three.js.
- `lightning-energy-skill-vfx` — Build the effects of a close-combat energy skill as one visual language in Three.js.
- `project-scan-ui` — Animate a laser-like optical scan from a Three.js subject into a glass UI, with a shared reveal edge, directional motion blur, timed words and rules, and a usable held st
- `project-surface-dot-grids` — Create perspective-correct dotted scans on windows, walls and floors in Three.js or tracked footage.
- `water-crystal-skill-vfx` — Build the effects of a water and crystal skill as one visual language in Three.js.

## Welten, Gebäude, Props

- `3d-construction-sequence` — Animate existing Three.js architecture or equipment assembling from a structural wireframe into finished solids.
- `3d-feature-objects` — Build a responsive feature grid with individual lit 3D objects that turn on hover and ease back into their composed poses.
- `3d-floorplan-intro` — >-
- `3d-modular-buildings` — Model human-scale buildings for a real-time 3D environment.
- `3d-orbit-inspect-demo` — Make a 3D object lean around on hover and open a full inspect view on click.
- `3d-virtual-tour` — Build guided and interactive virtual tours through a 3D environment with authored camera paths, room and floor-plan navigation, orbit inspection, smooth mode handoffs, an
- `animate-3d-construction` — Animate the assembly of placeable structures and upgrades in a 3D game.
- `animate-a-station-sign` — Build an illuminated station sign in a Three.js room with a Japanese title, sweeping text changes, cached weather and air quality.
- `build-a-cyberpunk-room` — Build a compact, explorable cyberpunk room in Three.js with practical lighting, a lived-in workbench, a moving exterior and walk-up interactions.
- `build-custom-car-garages` — Build an in-game garage with real-time car customization.
- `build-japanese-driving-towns` — Build a driveable Japanese town in a 3D game.
- `build-readable-3d-books` — Build an interactive bookshelf in a 3D scene.
- `build-retrofuturistic-3d-worlds` — Build a realistic retrofuturistic Three.js district from code, from reference and road layout to period architecture, wet materials, lighting, cockpit presentation and re
- `build-ultra-realistic-game-interiors` — Build or refine photoreal, walkable first-person interiors in Three.js.
- `inspect-game-cartridges` — Build a collectible game cartridge in Three.js that lifts from a shelf, turns through 360 degrees and returns to its slot.
- `light-a-threejs-workspace` — Construct a procedural Three.js desk interior with textured furniture, a window and blinds, shadowed volumetric daylight, and coupled lighting presets.
- `model-procedural-3d-cars` — Model a playable fleet directly in Three.js from front, side and rear references.
- `model-retro-consoles` — Model a display of vintage consoles, wired controllers and a beige CRT computer in Three.js.
- `model-threejs-control-icons` — Model and light detailed Three.js icons for small interface controls.
- `sculpt-wax-seals` — Make a floating, hand-pressed wax logo in Three.js with an incised mark, rolled edges, subtle morphs and thickness-dependent sunlight.
- `site-3d-game-structures` — Build placeable houses, castles, walls and bridges for a 3D game.
- `threejs-towers` — Generate architecture procedurally in Three.js and film it assembling — a small geometry vocabulary that builds pagodas, castles, domes and spires from parameters instead
- `webgl-3d-object` — Create a real 3D WebGL object with geometric mesh depth, physically based material, directional and ambient lighting, perspective camera, subtle rotation, and floating mo

## Charaktere, Rigs, Kampfanimation

- `build-3d-character-selector` — Make an original 3D cast from identity and full-body references, prepare textured GLBs for the browser, and build a full-body character selection screen with rotation, ma
- `build-game-monster-system` — Build, integrate, audit, or refactor rigged monsters for Three.js and web action games.
- `build-rigged-game-assets` — Create, integrate, or audit production-ready rigged 3D characters and monsters with a main model, skeleton, animation library, sockets, collision contracts, separate char
- `character-turnaround-sheet` — Design an original game or web character and make the pictures a 3D model is built from - a written brief, a mood board made from words, a few concepts, a clean turnaroun
- `game-dev-character-model` — Create a realistic, AAA-looking 3D character model for a game or web scene, from a description or a reference video/image, as a textured, rigged GLB standing in a relaxed
- `game-dev-combat-animation` — Build, fix and review character combat animations (melee strikes, bow shots, spell casts, skills, monster attacks, whole move sets) so they read like Diablo IV, Baldur's 
- `game-dev-combat-skill-polish` — Score a game's combat skills and spells out of 10 with blind judges, then raise the weakest to a bar, for timing and readability (does a skill read as itself, does the bl
- `image-to-3d-character` — Turn an approved character image into a consistent multiview reference, a textured Tripo master, and a grounded, rigged character with a verified idle for a Three.js game
- `image-to-rigged-character` — Turn a character's front (and back) view into a textured, rigged, animated 3D model that plays idle, walk and run in three.js.
- `rig-modular-characters` — Turn an existing character design into a modular, animated 3D character with separate face and hair, fitted armor, a Blender control rig, baked hair and cloth, a Three.js
- `stage-3d-portraits` — Fit and light an interactive, shoulder-cropped 3D portrait in Blender and Three.js.

## Gameplay-Systeme

- `author-game-foley` — Design and integrate short, synchronized gameplay sound effects for actions such as building, harvesting and mining.
- `author-game-levels` — Author or revise readable, flat-world Three.js game levels.
- `block-first-person-camera-motion` — Animate a first-person Three.js camera for motivated head turns, tabletop push-ins and precise landings.
- `build-first-person-spellblade` — Build or repair first-person sword and spell controls in a Three.js game.
- `build-game-audio-feedback` — Design or implement responsive audio feedback for a Three.js or web game.
- `build-game-camera-controls` — Implement or tune Three.js game cameras.
- `build-game-cooking` — Build a cooking system for a village builder, survival game or RPG.
- `build-game-farming` — Build or improve farming in a village builder or life simulation game.
- `build-game-fishing` — Build or improve fishing in a video game.
- `build-game-inventory` — Build or repair game inventory, loot, equipment, tooltips, drag-and-drop, persistence, and progression systems.
- `build-game-map-editor` — Build, extend, or audit production-linked browser map editors for Three.js and isometric games.
- `build-hybrid-game-assets` — Plan, create, integrate, or audit a hybrid asset pipeline for a Three.js or web game.
- `build-isometric-arpg` — Build or extend a playable isometric action RPG in Three.js, React, or similar web technology.
- `build-mobile-threejs-games` — Build, tune, or test a Three.js game for mobile web.
- `build-threejs-enemy-systems` — Build or refactor reusable, data-driven enemy archetype and moveset systems for Three.js action games.
- `build-wayfinder-hud` — Design and implement a responsive fantasy game HUD with a compass minimap, character portrait and vitals, equipped skill icons and a transparent game logo.
- `design-action-combat` — Design, implement, tune, or test readable tactical action combat for web games.
- `design-game-encounters` — Design, implement, tune, or test Three.js action-game encounters.
- `design-glass-game-hud` — Design translucent toolbars, anchored inspectors and upgrade menus over moving 3D gameplay.
- `implement-fog-of-war` — Implement, tune, debug, or validate soft wall-aware fog of war and gameplay perception in Three.js action games.
- `tune-enemy-ai` — Build, debug, balance, or test combat enemy AI for playable action games.

## Scroll, Kamera, Landing-Pages

- `add-mouse-driven-orbit` — Add restrained mouse-driven orbit and parallax depth to a Three.js hero by damping one pointer target and splitting it across camera translation, look-at, and small objec
- `background-grid-webgl` — Create a perspective WebGL background grid with fading lines, subtle particle haze, slow forward drift, and gentle camera parallax.
- `build-threejs-scroll-worlds` — Build rich, scroll-controlled real-time Three.js experiences as one persistent 3D world whose camera, lighting, atmosphere, materials, objects, DOM story, and interaction
- `control-camera-lenses` — Add photographic focal length, sensor fit, subject tracking and depth-aware shallow focus to a Three.js scene.
- `light-threejs-backgrounds` — Build a real Three.js background with directional light, atmospheric depth and restrained pointer parallax while keeping live foreground headings and controls readable.
- `scroll-3d-scene-tour` — >-
- `scroll-fisheye-dolly-zoom` — Use for a scroll or pinch camera that widens from a normal lens into a mild fisheye while the rider, vehicle or portrait stays framed.
- `scroll-mesh-survey` — Scrub a narrow topology scan across a visible 3D object and its companion editorial figures.
- `scroll-world-storytelling` — Turn an article, case study, brand narrative, product journey, or long-form story into a cinematic scroll-driven landing page using one of three renderers: scrubbed video
- `vantajs` — Use when adding animated WebGL background effects with Vanta.js (setup, parameters, resizing, performance, integration in React/Next.js).
- `webgl-landing-steering` — Use when creating or refining WebGL-heavy landing pages and you need to steer toward a specific visual outcome (premium, technical, playful, cinematic) while balancing co

## Performance, Test, Release, Apps

- `build-mac-app-with-threejs` — Build a native SwiftUI Mac app that hosts a three.js scene in a WKWebView, the way Andon (a Mac smart-home app that shows the whole home as a live 3D model) was built wit
- `img2threejs` — Turn an object or character reference image into a quality-gated, animation-ready procedural Three.js model built in code.
- `optimize-threejs-games` — Profile, diagnose, and improve Three.js or WebGL game performance without regressing gameplay.
- `ship-web-games` — Package, deploy, and verify a playable Three.js or web game.
- `test-playable-web-games` — Test a playable browser game end to end with deterministic fixtures and real browser evidence.

## Engine-neutrale Gamedev-Skills (Fallback, auch für three.js nutzbar)
- `game-loop` — komplettes spielbares Spiel aus kurzer Idee bauen und iterativ verbessern
- `game-feel` — Juice: Screen-Shake, Hit-Stop, Tweens, Squash & Stretch
- `game-ai` — FSM, Behavior Trees, Wahrnehmung, A*-Pfadfindung
- `ai-behavior-trees-utility-ai` — Behavior-Tree- und Utility-AI-Code
- `game-ui-ux` — HUD- und Menü-Flow, Controller-Navigation
- `game-visuals` — Look-Wünsche in Licht, Material, Partikel übersetzen
- `camera-systems` — Kamera-Rigs (Follow, Orbit, FPS, Split-Screen)
- `input-systems` — Input-Architektur, Rebinding, Deadzones
- `physics-tuning` — Fixed Timestep, Tunneling, Jitter (Jolt-Paket liegt in `npm-Paket jolt-physics`)
- `shader-programming` — Shader-Technik (GLSL): Dissolve, Outline, Fresnel
- `procedural-gen` — Dungeons, WFC, Rauschen-Terrain, Loot
- `level-design`, `save-systems`, `audio-design`, `web-game-playtest`, `router`

## Landschaft & Neuzugänge


### Landschaft, Terrain, Himmel, Atmosphäre (scottstts, linegel)

- `threejs-terrain-and-landscapes` — Build non-orbital Three.js terrain, geological rock and cliffs, dunes, snowfields, built-to-ground foundations, and continuous near-to-horizon world layers.
- `threejs-procedural-planets` — Author procedural planetary bodies in Three.js.
- `threejs-procedural-fields` — Build coherent procedural scalar and vector fields for Three.js materials and geometry.
- `threejs-procedural-vegetation` — Generate authored procedural trees, grass, ivy, flowers, and vegetation in Three.js or raw WebGPU.
- `threejs-atmosphere-aerial-perspective` — Implement physically motivated sky and aerial-perspective systems in Three.js.
- `threejs-sky-atmosphere-and-haze` — Build sky, atmosphere, and haze in Three.js WebGPU/TSL.
- `threejs-volumetric-clouds` — Implement volumetric cloud systems in Three.js.
- `threejs-spectral-ocean` — Build large procedural oceans and coast transitions in Three.js.
- `threejs-water-optics` — Build production analytic and bounded water in Three.js.
- `threejs-precipitation-surfaces` — Build coupled precipitation and affected surfaces in Three.js.
- `threejs-rain-snow-and-wet-surfaces` — Couple Three.js WebGPU/TSL rain, snow, and wet surfaces.
- `threejs-shadow-systems` — Implement stable, scalable directional-shadow systems for Three.js.
- `threejs-scalable-real-time-shadows` — Fit scalable directional cast shadows in Three.js r185 WebGPU/TSL.

### Fortgeschrittene Grafik, Bildpipeline (WebGPU/TSL)

- `scottstts-skill-router` — Route ambitious Three.js graphics work to the smallest expert skill set.
- `threejs-image-pipeline` — Build a deliberate final-image pipeline for advanced Three.js scenes.
- `threejs-lighting-and-gi` — Author physically coherent Three.js lighting, HDRI fill, global illumination, and real-time reflections.
- `threejs-bloom` — Implement production bloom in advanced Three.js scenes.
- `threejs-exposure-color-grading` — Build a measured exposure, tone-mapping, and color-grading path in Three.js.
- `threejs-screen-space-ambient-occlusion` — Implement a production GTAO path in Three.js.
- `threejs-ambient-contact-shading` — Ground indirect lighting with ambient visibility in Three.js r185 WebGPU/TSL.
- `threejs-temporal-stability` — Keep Three.js scenes crisp and artifact-free in motion, not only in converged stills.
- `threejs-temporal-surfaces` — Build view-aligned and screen-space surface effects in Three.js.
- `threejs-dynamic-surface-effects` — State-transition screen-space surface effects for Three.js WebGPU/TSL.
- `threejs-parallax-occlusion-mapping` — Build silhouette-aware parallax occlusion mapping in Three.js WebGPU and TSL.
- `threejs-visual-validation` — Validate advanced Three.js graphics as authored systems rather than subjective screenshots.
- `threejs-reference-reading` — Decode a visual reference into a physically coherent Three.js 3D build plan.
- `threejs-camera-direction` — Direct advanced Three.js camera systems and solve reference-matched lenses.
- `threejs-camera-controls-and-rigs` — One-writer camera rigs for Three.js WebGPU.
- `threejs-debugging` — Diagnose unexpected Three.js WebGPU/TSL runtime, rendering, API, asset, or version behavior.
- `threejs-compatibility-fallbacks` — Fallback unavailable WebGPU features through an isolated compatibility branch.

### Prozedurale Objekte, Gebäude, Kreaturen, Effekte (WebGPU/TSL)

- `threejs-procedural-materials` — Author production procedural materials in Three.js.
- `threejs-procedural-geometry` — Build well-crafted production procedural meshes in Three.js.
- `threejs-procedural-architecture` — Build authored procedural buildings, architectural kits, and composed architectural ornament and relief in Three.js.
- `threejs-procedural-buildings-and-cities` — Compile procedural buildings, cities, and semantic site assemblies in Three.js r185 WebGPU/TSL.
- `threejs-procedural-creatures` — Compile procedural creatures for Three.js WebGPU/TSL.
- `threejs-procedural-animation` — Build advanced procedural animation in Three.js.
- `threejs-procedural-motion-systems` — Animate semantic state with deterministic Three.js WebGPU/TSL motion.
- `threejs-procedural-vfx` — Author production real-time VFX in Three.js.
- `threejs-particles-trails-and-effects` — Representation-first Three.js WebGPU/TSL particles, ribbon or history trails, and effects.
- `threejs-object-sculptor` — Sculpt reference-image objects into procedural Three.js models.
- `threejs-raymarched-space-effects` — Build raymarched space phenomena in Three.js.
- `threejs-black-holes-and-space-effects` — Build curved-ray space effects in Three.js WebGPU/TSL.

### Ghibli-Stil, fertige Welt-Bausteine (nicksonthc)

- `threejs-ghibli-sky-clouds` — Builds a Studio Ghibli–style painterly sky for a three.js scene — an inverted sky-dome ShaderMaterial with a zenith/mid/horizon gradient, a hand-painted horizon haze that
- `threejs-ghibli-toon-shading` — Adds Studio Ghibli–style anime shading to existing three.js MeshStandardMaterial/MeshPhysicalMaterial objects via one onBeforeCompile patch helper — banded toon diffuse t
- `threejs-ghibli-night-mode` — Turns an existing three.js day scene into a Studio Ghibli-style night behind a ☾ toggle — indigo-to-teal painted sky, a storybook moon with maria, halo and rim, twinkling
- `threejs-postprocessing-anime-grade` — Sets up a Ghibli/anime post-processing chain for three.js EffectComposer — RenderPass → half-res GTAO (with additive/transparent objects hidden from it) → UnrealBloom wit
- `threejs-day-cycle-lighting` — Animates the sun in a three.js scene from sunrise to sunset through a single applySun(az, el) writer — azimuth sweep, elevation arc, warm-to-gold light colour, horizon fa
- `threejs-stylized-rock-material` — Creates painterly river-worn Ghibli rocks for three.js — Blender SDF/soft-min faceted stones with colour, crevices, worn edges and moss painted into COLOR_0 (moss in the 
- `threejs-open-world-streaming` — Extends a small three.js scene into a long, streamed world (hundreds of metres along a river, road or valley) — one signed-distance function for water/land, a curvilinear
- `threejs-floating-island-landmark` — Builds a Castle-in-the-Sky style floating island landmark for three.js — a headless-Blender generator for a hanging rock cone (strata steps, crags, stalactites, crystals,
- `threejs-webgl-realistic-water` — Builds physically lit, painterly-realistic river/lake/pond water in three.js WebGL — depth-aware screen-space refraction, Beer–Lambert absorption and in-scatter, planar r
- `threejs-webgl-underwater-effect` — Lets the three.js orbit camera dive below a water surface and renders a convincing underwater view — Snell's window (the world above inside the 48.6° critical cone), tota
- `threejs-webgl-wake-simulation` — Makes a boat split the water with a physically dispersive Kelvin wake in three.js WebGL — a ping-pong half-float GPU height-field simulation using the iWave kernel over a
- `threejs-webgl-waterfall-effect` — Builds a stylised-realistic waterfall in three.js WebGL that pours off a heightfield cliff's true lip into a carved plunge basin — layered parabolic sheets (glassy at the
- `threejs-webgl-rain-effect` — Adds clear / rain / thunderstorm weather to a three.js scene driven by one eased wetness value — GPU rain streaks in a camera-following box slanted by wind, rain rings on
- `threejs-boat-buoyancy-steering` — Floats a boat (or any buoyant prop) on three.js water with Gerstner waves generated from one JS table that feeds both the GLSL vertex shader and a CPU waveHeight(), four-
- `threejs-fish-school-boids` — Builds a school of swimming fish (koi) in three.js — one neutral Blender mesh with animation weights in COLOR_0, per-fish variety patterns (kohaku, sanke, showa, ogon, ta
- `threejs-gpu-butterflies` — Adds butterflies to a three.js meadow as one instanced draw call flown entirely in the vertex shader — each insect keeps a home flower, wanders out on two slow loops with
- `threejs-night-lights-lanterns` — Adds warm night light and life to a three.js scene — floating paper lanterns drawn from one InstancedMesh and a canvas text atlas (aCell), fireflies and moths as single P
- `threejs-shell-fur-rendering` — Grows real-time fur on a character in three.js with shell rendering — one watertight sculpted body mesh whose COLOR_0 RGBA carries painted albedo and per-vertex fur lengt
- `threejs-skeletonless-character-animation` — Makes a three.js character feel alive without a skeleton or rig — a shared vertex-shader pose function (upper-body twist and nod, lidless blinks, pupil swivel, ear flicks

### Ghibli-Welt: Kamera, UI, Audio, Pipeline, Test

- `threejs-camera-guided-tour` — Builds a hands-free guided camera tour for a three.js scene — keyframes as data, a time-parametrised Catmull-Rom (Hermite) path with continuous velocity, one camera-owner
- `threejs-cinematic-loading-screen` — Builds a cinematic loading gate for a three.js scene — a painted CSS dawn (layered gradients, drifting blurred mist bands, optional conic god rays, SVG feTurbulence grain
- `threejs-dreamy-glass-hud` — Turns a three.js scene's DOM overlay into one coherent, dreamlike HUD — a single frosted-glass material shared by every pill, badge and popover whose colours are register
- `threejs-hud-objective-markers` — Adds game-style objective markers and a minimal HUD to a three.js scene — glass badges pinned to the screen edge with a chevron and live distance when a hero is off-scree
- `threejs-first-person-bvh-walk` — Lands a character on a landmark and lets the visitor walk it in first person in three.js — a floating-down arrival, the camera slipping from a three-quarter view into her
- `threejs-object-interaction` — Makes a three.js object hoverable and clickable (canvas-rect raycast, additive pulsing hover ring, click-vs-drag filter) and plays a one-shot cinematic on click — the cam
- `threejs-webaudio-generative-soundtrack` — Composes and synthesises an original soundtrack live with the Web Audio API for a three.js / WebGL scene — a gentle 3/4 waltz from [midi, beats] arrays played by a triang
- `threejs-blender-glb-pipeline` — Builds a reference-image-driven asset pipeline from headless Blender to GLB for a three.js scene — an asset contract (units, axes, grounding, required mesh/material names
- `threejs-glb-realism-pipeline` — Turn an existing Blender scene or GLB (buildings, warehouses, factories, rooms, props) into an ultra-realistic three.js/WebGL scene, then critique and improve it in a scr
- `threejs-webgl-performance-profiling` — Profiles and speeds up a heavy three.js WebGL scene with multi-pass rendering (refraction/reflection pre-passes, GTAO, bloom, shadows, thousands of instances) — honest GP
- `threejs-headless-visual-verification` — Verifies a three.js / WebGL scene visually and numerically without fighting the browser — headless Playwright on real Chrome with GPU flags, stopping the animation loop a

### Fertige npm-Pakete (per npm installieren)
- `roamwright` 0.207 — komplette Landschafts-Engine: Terrain, Flüsse, Wetter, Crowds, Begehen zu Fuß oder im Flug (MIT)
- `@takram/three-atmosphere` 0.19 — physikalischer Himmel mit Atmosphärenstreuung, three + R3F
- `@pmndrs/sky` 0.6 — WebGPU-Himmel, IBL, Aerial Perspective, Nachthimmel (three >=0.186)
- `@adatechnology/game-vegetation` 0.6 — stilisierte Bäume, Palmen, Kakteen, Blumen, Gras (peer three ^0.160, mit `--legacy-peer-deps` installiert; bei Fehlern zuerst prüfen)
- `jolt-physics` 1.1 — Physik-Engine (WASM)
- in `three/examples/jsm/objects/`: `Sky.js`, `SkyMesh.js`, `Water.js`, `Water2.js`, `WaterMesh.js`, `Reflector.js`

## Stadt und Großstadt (neu)
- `megacity` — dichte Großstadt-Architektur: Türme, Sockel, Hochstraßen, Fassaden, Plätze.
- (extern, nicht enthalten: https://github.com/oil-oil/citycraft) `citycraft` — Achtung: Landingpage-Stile, keine 3D-Stadt, nicht für die Stadt nutzen.
- `3dviz-pro-max` — 3D-Visualisierung mit Rezepten und geprüften Bausätzen.
- `threejs-architecture-effects` — Gebäude, die sich Stein für Stein aufbauen.
- `threejs-scene` (open-3d-skills) — Szenen aus reinem Code: Himmel, Schatten, AO, Bloom, Qualitätsstufen.
- `site-check` (open-3d-skills) — prüft 3D-Seiten in Chromium und WebKit: fps, Draw Calls, Fehler.
- Pakete: `citygen` (Straßen, Blöcke, Gebäude), `3d-tiles-renderer` (riesige Szenen streamen), `@takram/three-geospatial-effects`, `@takram/three-clouds`, `n8ao` (AO), `postprocessing`, `@gltf-transform/*` und `meshoptimizer` (Detailstufen), `three-mesh-bvh`, `@drawcall/lod`.
