# ABYSS — Public Runtime

Public, deployable build of **ABYSS**, a seamless 2 km × 2 km, 200 m-deep
underwater dive with a GPU school of up to 100,000 fish, hero fish, a
predator/prey ecosystem and a streaming reef world. **Version 1.3.0**:
tropical-reef photorealism and technical-showcase pass on top of 1.2's visible
scuba diver, first/third-person cameras, pilotable mini-submersible and oxygen
loop — now including the **"A living reef at the edge of the deep" quality
overhaul**: a unified spectral lighting/absorption model, muted reef palette,
smaller naturalistic fish with accumulated swim phase, connected Coral
Gardens limestone outcrops, wall strata and gardens, a grounded wreck, softer
light shafts and a compact telemetry HUD. Performance: 120 FPS at 5K–50K and
80 FPS at 100K on WebGPU; 120 FPS at 5K–15K on WebGL 2 (20K cap); 124–126 draw
calls.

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
| `G` | Save a PNG screenshot |
| `H` | Photo mode (`[` `]` lens, `-` `=` exposure, `;` `'` focus, `G` save, `H` exit) |
| `L` | Dive torch: auto → on → off (outside the Wildlife Lab) |
| `Y` / middle mouse | Toggle first-person / third-person diver camera |
| `B` | Drop a bookmark |
| `J` / `T` | Dive journal, bookmarks, fast travel, export |
| `U` | Guided tour |
| `X` | Ghost mode |
| `E` (near sub) | Board / exit the mini-submersible |
| `F` | Open/close the Wildlife Lab |
| `O` | Open/close the ecology observatory |
| `P` | Start/leave the Predator Encounter |
| `R` | Fire a sonar pulse (with visible shockwave) |
| `N` | Toggle the survey chart |
| `C` | Toggle world coordinates |
| `V` | Toggle the ecology debug overlay |
| `K` | Toggle body-collision volumes and predicted paths |
| `Wheel` / `,` `.` | Zoom / manual roll |
| `SYS` (bottom bar) | Dive settings (sensitivity, invert-X/Y, FOV, fog, frame cap, render scale, particle density, time scale, depth alarm, captions/narration, high-contrast HUD, telemetry/compass, breath bubbles, auto-quality, smooth look, mute, camera mode, oxygen supply) |
| `Esc` | Leave the encounter/lab/chart/benchmark, or release the mouse (dive menu) |

## Deployment

GitHub Pages serves this repository from `main` / root. The Vite build uses
relative asset URLs, so the same output works on a project path and offline.
The source and complete Phase 2.8–Phase 5 reports plus the quality-overhaul
evidence ledger (`reports/quality/overhaul-2026-12-28.md`) are maintained in
the main ABYSS project. This export tracks ABYSS 1.3.0 with the quality
overhaul, asset/architecture extraction refactor, first-person camera cleanup
and rebuilt production bundle, validated on WebGPU and WebGL 2 (typecheck,
unit tests, Phase 5 checks, Phase 2.8 93/93, traversal memory, wildlife 9/9,
clearance, expedition, settings, accessibility, 14-scene captures and full
benchmarks).

## Asset credits

- Rock texture: **Rock 06**, Rob Tuytel, CC0 (Poly Haven).
- Staghorn coral: **pixforge.id**, CC-BY (Sketchfab).
- Lobed star coral: **patric_ocean**, CC-BY (Sketchfab).
- Fish geometry and skin maps: original work by the ABYSS tools.
