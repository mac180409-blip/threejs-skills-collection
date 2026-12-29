# Three.js Skills für Claude Code

Eine Sammlung von Skills rund um Three.js, WebGL und 3D-Browserspiele, mit einem Router davor. Der Router (`skills/threejs`) schaut, was du bauen willst, und ruft den passenden Spezial-Skill auf. So muss man nicht 229 Namen im Kopf haben.

Die Spezial-Skills habe ich nicht geschrieben. Sie stammen aus den Repos in der Tabelle unten. Von mir sind der Router, die Ordnung im Katalog und die Zusammenstellung. Die Kurzbeschreibungen im Katalog kommen aus den jeweiligen Skills.

## Installieren

```bash
git clone https://github.com/mac180409-blip/threejs-skills-collection.git
```

```bash
mkdir -p ~/.claude/skills && cp -Rn threejs-skills-collection/skills/* ~/.claude/skills/
```

`-n` überschreibt nichts, was du schon hast. Danach Claude Code neu starten und z. B. nach einer Three.js-Szene fragen oder `/threejs` tippen. Das Repo ist gut 200 MB groß, vor allem wegen der Demos.

## Woher was kommt

Welcher Skill aus welchem Repo, Commit und Ordner stammt, steht in [SOURCES.md](SOURCES.md).

| Quelle | Skills | Lizenz | Stand |
|---|---|---|---|
| [MengTo/Skills](https://github.com/MengTo/Skills) | 113 | MIT | `f83641b8d988` |
| [nicksonthc/ghibli-threejs](https://github.com/nicksonthc/ghibli-threejs) | 30 | MIT | `7bf1a5858914` |
| [scottstts/Threejs-Awesome-Graphics-Agent-Skills](https://github.com/scottstts/Threejs-Awesome-Graphics-Agent-Skills) | 28 | MIT | `9384ecd30737` |
| [gamedev-skills/awesome-gamedev-agent-skills](https://github.com/gamedev-skills/awesome-gamedev-agent-skills) | 15 | Apache-2.0 | `b673603e9cbb` |
| [linegel/threejs-complete-set-of-skill](https://github.com/linegel/threejs-complete-set-of-skill) | 14 | ISC | `e3c9563a070b` |
| [CloudAI-X/threejs-skills](https://github.com/CloudAI-X/threejs-skills) | 13 | MIT | `0e181866f095` |
| [majidmanzarpour/threejs-game-skills](https://github.com/majidmanzarpour/threejs-game-skills) | 10 | MIT | `def2d5b2525b` |
| [Moh4696/open-3d-skills](https://github.com/Moh4696/open-3d-skills) | 2 | MIT | `abb53d2322de` |
| [hoainho/img2threejs](https://github.com/hoainho/img2threejs) | 1 | Apache-2.0 | `6e60b5e22419` |
| [wolffe/three.js-skills](https://github.com/wolffe/three.js-skills) | 1 | MIT | `ce0611bba33c` |
| [viettranx/3dviz-pro-max](https://github.com/viettranx/3dviz-pro-max) | 1 | MIT | `d077e0e68915` |
| [lhlGitHub/threejs-architecture-effects](https://github.com/lhlGitHub/threejs-architecture-effects) | 1 | MIT | `693ca2ec1193` |

Danke an alle, die diese Skills gebaut haben.

## Lizenzen

Jeder Skill behält die Lizenz seiner Quelle. Die Texte liegen in [LICENSES/](LICENSES/), manche Skills bringen zusätzlich eigene Lizenzdateien mit. Die [LICENSE](LICENSE) im Hauptordner gilt nur für meine eigenen Teile.

Ein paar Dateien haben eigene Bedingungen:

- Die Bildausschnitte in `3d-kasumidera-ultra-realism` stehen wegen der verwendeten Disney-Wolkendaten unter CC BY-SA 3.0. Details in `references/frame-credits.md` dort.
- Die Bewegungsdaten in `rig-modular-characters` kommen aus der Carnegie Mellon Motion Capture Database (NSF EIA-0196217), BVH-Umwandlung von Bruce Hahne.
- Die Atmosphären-Shader von Eric Bruneton stehen unter BSD-3-Clause, der Text steht im Dateikopf.
- Die Schrift Lexend steht unter der SIL Open Font License, siehe `LICENSES/Lexend__OFL.txt`.
- Viele Assets haben eine `THIRD_PARTY_LICENSES.md` direkt daneben.

## Geändert gegenüber den Originalen

- `3d-metal-material`, `fire-smoke-skill-vfx`, `ice-frost-skill-vfx`, `lightning-energy-skill-vfx`, `water-crystal-skill-vfx`: Beschreibung im Kopf in Anführungszeichen gesetzt.
- Fünf `SKILL.md` haben oben einen Hinweis auf entfernte Beispiele.
- `scottstts-skill-router`: heißt im Original `threejs-skill-router`.

## Nicht enthalten

- [oil-oil/citycraft](https://github.com/oil-oil/citycraft) hat keine Lizenzdatei, darf also nicht weitergegeben werden. Bitte direkt dort holen.
- Sechs Beispielordner aus den Skills von scottstts, jeweils samt zugehörigen Assets:
  - `refractive-window-rain` (der Shader von rocksdanister/rain steht unter CC BY-NC-SA, nicht unter MIT)
  - `wet-puddle-rain`, `deformable-sand`, `simulated-tearable-denim` (GPL-3.0)
  - `gpu-computed-grass`, `stylized-above-below-ocean` (Teile ohne Lizenzdatei im Ursprungs-Repo)
- npm-Pakete, die der Router erwähnt (`jolt-physics`, `roamwright`, `@takram/three-atmosphere` und andere).

## Gut zu wissen

Einige Skills nutzen kostenpflichtige Dienste (Tripo, Gemini, ElevenLabs) und brauchen dafür einen eigenen API-Key. Schlüssel sind keine im Repo.

Die Skills enthalten Anweisungen und Skripte fremder Autoren. Lies sie, bevor du sie mit vollen Rechten laufen lässt.

Gehört dir etwas davon und du willst es hier nicht haben, mach ein Issue auf, dann nehme ich es raus.
