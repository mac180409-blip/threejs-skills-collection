---
name: threejs
description: Router für alle Three.js-, WebGL- und 3D-Browsergame-Skills. Use whenever the task involves Three.js, WebGL, GLSL/TSL-Shader, glTF/GLB, R3F, 3D-Szenen, 3D-Spiele, Jolt-Physik, 3D-Heldenbereiche oder Scroll-Welten, auch wenn "Three.js" nicht genannt wird. Findet den passenden Spezial-Skill aus rund 200 installierten und ruft ihn auf.
---

# Three.js-Router

Ziel: den richtigen Spezial-Skill finden und aufrufen. Nicht selbst alles neu erfinden.

## Ablauf
1. Aufgabe in einem Satz fassen: Was wird gebaut, was ist kaputt, welche Ebene (Setup, Material, Effekt, Gameplay, Release)?
2. Zuerst die Schnellwahl unten. Passt nichts eindeutig, `references/catalog.md` lesen (eine Zeile pro Skill, nach Kategorie) und per Suchbegriff den besten Treffer wählen.
3. Den gewählten Skill mit dem `Skill`-Tool aufrufen. Bei Mehrteilern 1 Basis-Skill plus höchstens 2 Spezial-Skills laden, nicht mehr.
4. Kein Treffer: `references/general-mengto.md` (allgemeines Three.js-Wissen) oder `threejs-fundamentals`.
5. Dem Nutzer in einer Zeile sagen, welche Skills gewählt wurden.

## Schnellwahl
| Aufgabe | Skill |
|---|---|
| Ganzes Three.js-Spiel bauen oder polieren | `threejs-game-director` (verteilt weiter) |
| Neue Szene, Kamera, Renderer, Resize, schwarzer Canvas | `threejs-scene-setup`, `threejs-fundamentals` |
| Modell laden, GLB unsichtbar, Draco/KTX2 | `threejs-gltf-loading`, `threejs-loaders`; Komprimieren: `threejs-asset-pipeline` |
| Material zu dunkel, Schatten, HDR | `threejs-materials-lighting`, `threejs-lighting`, `threejs-materials` |
| Eigene Shader, GLSL, TSL | `threejs-shaders` |
| Bloom, DOF, Post-Processing | `threejs-postprocessing` |
| Animation, Mixer, Skelett | `threejs-animation` |
| Klick, Raycast, Controls | `threejs-interaction` |
| Langsam, Draw Calls, Speicher | `optimize-threejs-games`, `threejs-performance`, `threejs-debug-profiler` |
| React / R3F | `threejs-react-three-fiber` |
| Spielmechanik, Level, Gegner-KI, Kampf | `threejs-gameplay-systems`, `author-game-levels`, `tune-enemy-ai`, `design-action-combat` |
| Spezialeffekte (Feuer, Eis, Blitz, Wasser) | `fire-smoke-skill-vfx`, `ice-frost-skill-vfx`, `lightning-energy-skill-vfx`, `water-crystal-skill-vfx`, `threejs-aaa-vfx-builder` |
| Schöneres Aussehen, Realismus | `threejs-aaa-graphics-builder`, `3d-realism-with-dream-loop` |
| Wetter, Ozean, Himmel, Gelände | `threejs-weather`, `3d-ultra-realistic-water`, `3d-sky-background`, `threejs-landscape` |
| 3D-Assets erzeugen (Tripo), Charakter-Pipeline | `threejs-3d-generator`, `image-to-rigged-character`, `build-rigged-game-assets` |
| HUD, Menüs | `threejs-game-ui-designer`, `design-glass-game-hud` |
| Scroll-3D-Website, Hero-Hintergrund | `build-threejs-scroll-worlds`, `scroll-3d-scene-tour`, `light-threejs-backgrounds` |
| Mobile, Touch | `build-mobile-threejs-games` |
| Testen, Release | `threejs-qa-release`, `test-playable-web-games`, `ship-web-games` |
| Bild/Referenz in Three.js nachbauen | `img2threejs` |
| Landschaft, Terrain, Berge, Gelände | `threejs-terrain-and-landscapes`, `threejs-landscape`, `texture-3d-game-landscapes`, `threejs-open-world-streaming`; fertig: Paket `roamwright` |
| Himmel, Atmosphäre, Wolken | `threejs-sky-atmosphere-and-haze`, `threejs-atmosphere-aerial-perspective`, `threejs-volumetric-clouds`, `3d-sky-background`; Pakete `@takram/three-atmosphere`, `@pmndrs/sky` |
| Ozean, Fluss, Wasserfall, Unterwasser | `threejs-spectral-ocean`, `threejs-water-optics`, `3d-ultra-realistic-water`, `threejs-webgl-realistic-water`, `threejs-webgl-waterfall-effect`, `threejs-webgl-underwater-effect` |
| Bäume, Gras, Vegetation | `threejs-procedural-vegetation`, `threejs-landscape`; Paket `@adatechnology/game-vegetation` |
| Ghibli-/Anime-Look | `threejs-ghibli-sky-clouds`, `threejs-ghibli-toon-shading`, `threejs-ghibli-night-mode`, `threejs-postprocessing-anime-grade` |
| Tag-Nacht, Sonne, Regen, Schnee | `threejs-day-cycle-lighting`, `threejs-webgl-rain-effect`, `threejs-rain-snow-and-wet-surfaces`, `threejs-weather` |
| Fortgeschrittene Grafik (WebGPU/TSL), Bildpipeline | `scottstts-skill-router` (wählt aus ~25 Experten-Skills) |
| Physik | Jolt: Paket `jolt-physics` (`npm i jolt-physics`); Tuning: `physics-tuning` |

## Regeln
- Skill-Namen exakt aus dem Katalog nehmen, keine erfinden.
- three.js-Version im Projekt prüfen (Skills zielen auf r187, WebGPU/TSL teils anders als WebGL).
- Skills, die externe APIs nutzen (`threejs-3d-generator` Tripo, `threejs-image-generator` Gemini, `threejs-audio-generator` ElevenLabs), brauchen API-Keys und kosten Geld: vor Aufruf nachfragen.
