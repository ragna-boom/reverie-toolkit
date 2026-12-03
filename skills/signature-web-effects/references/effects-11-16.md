# Effects 11-16 — researched additions (Codrops / GSAP gallery patterns)

Six effects found in the wild (Codrops demos, GSAP galleries) that are not in the owner's original ten. Each has a copy-paste prompt in SKILL.md.

## 11 Grain distortion
Images sit on WebGL planes; **scroll velocity** (not position) bends the vertices with `position.y -= sin(uv.x * PI) * velocity * -0.01`, so the image bulges like wet film while you scroll fast and relaxes flat when you stop. A grain pass on top: `fract(sin(dot(uv * seed, vec2(12.9898, 78.233))) * 43758.5453)` at 6-10% opacity.
Pitfalls: clamp velocity to ~0.15 or the bend looks broken; smooth velocity with lerp; one canvas, atlas the images. Fallback: still images plus a CSS grain overlay.

## 12 Pixel bloom
Image resolves out of chunky pixels: `vec2 grid = vec2(20., floor(20. / aspect)); vec2 uvPix = floor(uv * grid) / grid;` then `mix(texture(uvPix), texture(uv), progress)`. Dither variant: 4x4 Bayer matrix threshold on luminance so it dithers instead of cross-fading.
Pitfalls: clamp grid >= 4, guard very wide images, drive `progress` with a uniform (never recompile the shader per frame). Fallback: plain opacity reveal.

## 13 Curtain type
Headline lifts line by line from behind an invisible mask: split into lines (`SplitText { mask: 'lines' }` or manual wrappers), each inside `overflow: clip`, animate `yPercent: 100 -> 0`, stagger 0.06-0.08s, `expo.out`, whole run under a second.
Pitfalls: split on whole words only; revert before re-splitting on resize; keep one accessible copy of the real sentence (visual copy `aria-hidden`). Fallback: fade-in heading.

## 14 Magnet pull
Buttons act like magnets: on `pointermove`, if the distance to the element centre is inside ~120px, offset it toward the pointer by `strength` 0.15-0.3 (lerped each frame); the inner label moves at half strength for depth. On leave, a damped spring returns it with a small overshoot.
Pitfalls: only under `(hover: hover) and (pointer: fine)`; never on elements where the hit area drifts out from under the pointer. Fallback: plain hover colour.

## 15 Pinned panels
A section sticks while a card row slides sideways: `position: sticky` plus a track translated by `translate3d(-x, 0, 0)` mapped from vertical progress, or ScrollTrigger `pin: true` with `end: '+=1000'`. Add a progress bar and let each card's image settle as it reaches centre.
Pitfalls: reserve the pin spacer height or the page jumps; on mobile / reduced motion become a native `overflow-x: auto` row with `scroll-snap`; never pair with 4 or 9. Fallback: vertical card list.

## 16 Chromatic smear
Hovering a project smears it like wet paint: ping-pong two render targets, each frame `prev = texture(uPrev) * 0.94` (the decay is the trail), then `prev += vec3(vel * s, s * length(vel))` splatted at the pointer, then sample the image through that buffer with a 1-2px RGB split.
Pitfalls: highest-cost effect here — half-res buffer, one canvas, hard 8-10ms frame budget, stop when not hovering. Fallback: CSS scale/filter hover.
