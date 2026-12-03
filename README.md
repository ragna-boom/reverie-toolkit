# RÊVERIE Toolkit

One repo holding **every skill, agent, tool and source repo** used to build *RÊVERIE* - a five-chapter, scroll-driven dreamcore 3D experience (Three.js r170 + GSAP 3.12.5 + Lenis 1.1.0).
> A working library, not a gallery. Read the file you need before a build, not the whole thing.

## Contents

```
skills/
  awwwards-3d/SKILL.md                     the cinematic 3D playbook
  3d-web-build-playbook/SKILL.md           8-phase build
  3d-web-build-playbook/repos.md           full skill + agent index
performance/SKILL.md                     evidence-led web performance
  performance/references/                  measurement (2 parts), RUM
  systematic-debugging/SKILL.md            root cause before fixes
  systematic-debugging/references/         tracing, defence in depth, waiting, script, example
signature-web-effects/SKILL.md           the 21 signature landing-page effects + standing order
  signature-web-effects/PROMPT.md          the owner's effect prompts, verbatim
  signature-web-effects/references/        build notes, effects 01-05, 06-10, 11-16, 17-19 and 20-21
agents/3d-web-pack.md                      6 layer agents + 4 workflow skills
tools/STACK.md                             libraries, CLIs, asset and AI tools
repos/SOURCES.md                           the external repos this is distilled from
```

## Skills

| Skill | Use it when | What it gives you |
|---|---|---|
| [awwwards-3d](skills/awwwards-3d/SKILL.md) | a premium scroll-driven 3D site | locked stack, import map, archetypes, polish order, 11 hard rules |
| [3d-web-build-playbook](skills/3d-web-build-playbook/SKILL.md) | any 3D/WebGL build or redesign | architect, scaffold, scene, look, motion, assets, perf, quality gate |
| [repos.md](skills/3d-web-build-playbook/repos.md) | you know the problem, not the file | 24 Three.js skills + 6 agents + 4 workflows, each with its job |
| [performance](skills/performance/SKILL.md) | "it is slow", audits, before/after numbers | budgets, critical path, images/fonts/caching, runtime jank |
| [systematic-debugging](skills/systematic-debugging/SKILL.md) | any bug, test failure, odd behaviour | the Iron Law, 4 phases, 3-fix architecture stop |
| [signature-web-effects](skills/signature-web-effects/SKILL.md) | "make me a cool site / landing page" | 21 signature effects (10 originals + 11 researched: anime, manga, mono, Gen Z), mood picker, merge recipes, copy-paste prompts, 60 fps + mobile rules |

## Deep-dive references

- Landing-page effects: [01-05](skills/signature-web-effects/references/effects-01-05.md) shatter, silk, flashlight, pour scroll, pond ripple; [06-10](skills/signature-web-effects/references/effects-06-10.md) photo trail, sunset scroll, follow text, book flip, liquid glass; [11-16](skills/signature-web-effects/references/effects-11-16.md) grain distortion, pixel bloom, curtain type, magnet pull, pinned panels, chromatic smear; [17-19](skills/signature-web-effects/references/effects-17-19.md) manga tone, cel shade, mono lens; [20-21](skills/signature-web-effects/references/effects-20-21.md) sticker slap, speed lines; original words in [PROMPT.md](skills/signature-web-effects/PROMPT.md).
- Performance: [measurement 1](skills/performance/references/measurement-01-evidence.md) (evidence types, DevTools MCP route), [measurement 2](skills/performance/references/measurement-02-fallbacks-and-crux.md) (fallbacks, CrUX, reporting), [RUM](skills/performance/references/rum.md).
- Debugging: [root cause tracing](skills/systematic-debugging/references/root-cause-tracing.md), [defense in depth](skills/systematic-debugging/references/defense-in-depth.md), [condition-based waiting](skills/systematic-debugging/references/condition-based-waiting.md) with its [example](skills/systematic-debugging/references/condition-based-waiting-example.ts), and the [find-polluter.sh](skills/systematic-debugging/references/find-polluter.sh) bisection script.

## Agents

[agents/3d-web-pack.md](agents/3d-web-pack.md) - the six layer agents (architect, R3F engineer, shader artist, motion choreographer, perf auditor, asset pipeline engineer) and the four guided workflow skills.

## Tools

[tools/STACK.md](tools/STACK.md) - three, gsap, lenis, EffectComposer and UnrealBloomPass, gltf-transform, gltfpack, gltfjsx, Draco/KTX2/meshopt, Poly Haven, Meshy/Tripo/Rodin/Spline, Lighthouse/CrUX/Spector/stats-gl.

## Source repos

[repos/SOURCES.md](repos/SOURCES.md) - `cesartevisual/threejs-skills`, `skinnye/3d-web-pack`, `tsogjavklann/awwwards-3d`, plus the Freebuff account skills these files came from. Effects 11-21 are distilled from Codrops demos, CSS halftone write-ups, toon-shading case studies, manga style references and GSAP gallery patterns (2024-2026).

## How to use

1. Before any 3D request, read `skills/3d-web-build-playbook/SKILL.md` for the phase order.
2. If the look must be premium, read `skills/awwwards-3d/SKILL.md`: aesthetics over geometry, lerp everything, layer the polish in order.
3. Before any "cool site / landing page" request, read `skills/signature-web-effects/SKILL.md` and commit to one effect (or one approved merge) before writing markup.
4. To reuse one as an Agent Skill, add frontmatter (`name`, `description`) above the first heading and drop the folder into a `skills/` directory. The same skill is also saved as the account skill `signature-web-effects`, so every chat has it.
5. When something breaks, open `systematic-debugging` before touching code.
6. When someone says "slow", open `performance` and get a number first.

## RÊVERIE itself

Built with this toolkit: single-file `reverie.html`, one CatmullRom camera path through five stations (Dream Entrance, Floating Garden, Cloud Kingdom, Celestial Room, The Final Dream), lerped palettes, fog and bloom per chapter, `svh`-locked scroll length for mobile Chrome, budget-aware quality tiers, tap-only raycasting and a reduced-motion path. The HTML file itself is not in this repo yet - add it at `examples/reverie.html`.

## Licence

`skills/performance` is by web-quality-skills (MIT, v2.0) and `skills/systematic-debugging` comes from the superpowers family; keep their attribution if you redistribute. `awwwards-3d` and `3d-web-build-playbook` are personal working notes distilled from the public repos in `repos/SOURCES.md` - credit those repos.
