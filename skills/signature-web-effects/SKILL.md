---
name: signature-web-effects
description: The owner's ten signature landing-page effects (glass shatter, silk page, flashlight, pour scroll, pond ripple, photo trail, sunset scroll, follow text, book flip, liquid glass) with selection rules, merge recipes and the 60fps / slow-phone rules. Use for every "make me a cool site / landing page" request.
---

# Signature Web Effects

## Standing order from the owner

Whenever the owner asks for a *cool site*, *mast landing page*, *killer site* or anything similar **without naming an effect**, do not invent a random look and do not ask which one. Pick **one** effect from the ten below, or merge **two at most** using the approved recipes, and build the entire page around it. Layout, copy, colour, type and motion all serve that one effect.

If a better version of the same idea already exists on the internet, borrow its technique. The ten below are the default well, not the ceiling.

Never stack three or more full-screen effects. Correct dose: one hero effect + one small supporting detail (menu, cursor flourish).

## The ten

| # | Effect | One line | Core technique | Cost |
|---|--------|----------|----------------|------|
| 1 | Glass shatter | A click shatters the page; the next page is behind it | WebGL shards or CSS clip-path shards | High, one-shot |
| 2 | Silk page | The hero hangs like cloth and the cursor pulls it | Verlet cloth on a plane, text as texture | High |
| 3 | Flashlight | Page is pitch black, cursor is the lamp | CSS radial-gradient mask | Very low |
| 4 | Pour scroll | Scrolling fills the page with liquid, waves included | Shader liquid level + sine waves | Medium |
| 5 | Pond ripple | The page ripples like water under the cursor | Wave-equation heightfield post-process | High |
| 6 | Photo trail | Photos drop along the cursor path, then fade | Pooled DOM images + GSAP | Very low |
| 7 | Sunset scroll | Scrolling sets the sun and turns the page to night | ScrollTrigger scrub on CSS custom props | Low |
| 8 | Follow text | Each headline letter follows the cursor | Split letters + spring lerp, transform only | Low |
| 9 | Book flip | Each scroll turns the page like a book | CSS 3D rotateY pages + snap | Medium |
| 10 | Liquid glass | The menu is glass that bends what scrolls under it | backdrop-filter + SVG displacement | Low-Medium |

Per-effect build notes: `references/effects-01-10.md`.

## Picking one (mood to effect)

- Luxury, editorial, fashion, studio, architecture: 2 Silk page, or 10 Liquid glass + 7 Sunset scroll
- Launch page, product reveal, bold tech: 1 Glass shatter, or 3 Flashlight
- Playful, portfolio, photography, personal: 6 Photo trail, or 8 Follow text
- Calm, wellness, nature, travel, story: 5 Pond ripple, or 4 Pour scroll
- Publication, magazine, report, long read: 9 Book flip
- Music, night, event, cinematic teaser: 7 Sunset scroll + 3 Flashlight

## Approved merges

- 10 + 5: glass menu floating over a pond-ripple hero (the safe default)
- 7 + 4: day turns to night while liquid floods the page
- 2 + 8: silk hero, headline letters trailing the cursor
- 6 + 3: flashlight reveals a photo trail
- 9 + 7: book pages darken as you read into the night

Forbidden: 1 + 9 + 4 together, or any two scroll-hijacking effects (4 and 9) in one page.

## Non-negotiables

1. 60 fps on a mid laptop, and a **still image** instead of the live effect on slow phones and `prefers-reduced-motion`.
2. One full-screen shader maximum. DPR capped at 1.5 to 2.
3. Animate `transform` and `opacity` only. No animating layout properties.
4. Pause every rAF loop when the tab is hidden or the element is off-screen.
5. Effects are garnish: headline, offer and CTA must be readable, selectable and keyboard reachable with the effect switched off.
6. Cursor effects never block touch scrolling and never appear on touch devices unless they work by touch.
7. Feature-detect WebGL; if missing, ship the static poster frame.

## Build order

1. Pick effect, write the one-sentence concept, then the copy. The copy is written for the effect, not pasted after.
2. Build the page with the effect off and make it look good. Then add the effect.
3. Add mobile: static poster plus a single short CSS transition.
4. Measure: DevTools Performance, 4x CPU throttle, check no frame over 16.6ms during the effect.

## QA before showing it

- 390px width: nothing overflows, the poster frame looks intentional
- reduced motion on: page fully readable and static
- tab hidden for 10s then back: no jump, no doubled speed
- keyboard Tab reaches every link and the effect never eats focus
- text is real text, not baked into a canvas, unless the effect requires it
