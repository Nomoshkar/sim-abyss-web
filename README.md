# ABYSS — Public Runtime

Public, deployable build of **ABYSS**, a seamless 2 km × 2 km, 200 m-deep
underwater dive with a GPU school of up to 100,000 fish, hero fish, a
predator/prey ecosystem and a streaming reef world. **Version 1.1.0**:
guided **First Expedition** dive, reef detail pass, player settings
(keyboard look, reduced motion, gamepad + touch controls), audio event
cues, and the Phase 4 hardening sweep (154 audit findings).

**Play:** <https://nomoshkar.github.io/sim-abyss-web/>

This repository contains only the deployable web runtime. Source, development
tools, reports and validation captures stay in the private project repository.

## Controls

| Input | Action |
|---|---|
| Click the scene | Capture the mouse and dive |
| `W` `A` `S` `D` / arrows | Swim |
| `E` / `Space` | Ascend |
| `Q` / `Ctrl` | Descend |
| `Shift` | Sprint |
| Mouse | Look |
| `M` | Toggle procedural underwater audio |
| `F` | Open/close the Wildlife Lab |
| `O` | Open/close the ecology observatory |
| `P` | Start/leave the Predator Encounter |
| `R` | Fire a sonar pulse |
| `N` | Toggle the survey chart |
| `C` | Toggle world coordinates |
| `V` | Toggle the ecology debug overlay |
| `K` | Toggle body-collision volumes and predicted paths |
| `SYS` (bottom bar) | Dive settings (sensitivity, keyboard look, reduced motion, volume, gamepad/touch) |
| `Esc` | Leave the encounter/lab/chart, or release the mouse (dive menu) |

## Deployment

GitHub Pages serves this repository from `main` / root. The Vite build uses
relative asset URLs, so the same output works on a project path and offline.
The source and complete Phase 2.8 audit, implementation, performance and
verification reports are maintained in the main ABYSS project. This export
tracks ABYSS 1.1.0 (Phases 3.0–3.4 + Phase 4 hardening sweep).

## Asset credits

- Rock texture: **Rock 06**, Rob Tuytel, CC0 (Poly Haven).
- Staghorn coral: **pixforge.id**, CC-BY (Sketchfab).
- Lobed star coral: **patric_ocean**, CC-BY (Sketchfab).
- Fish geometry and skin maps: original work by the ABYSS tools.
