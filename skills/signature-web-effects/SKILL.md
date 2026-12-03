---
name: signature-web-effects
description: The owner's signature landing-page effects - ten originals (glass shatter, silk page, flashlight, pour scroll, pond ripple, photo trail, sunset scroll, follow text, book flip, liquid glass) plus eleven researched ones (grain distortion, pixel bloom, curtain type, magnet pull, pinned panels, chromatic smear, manga tone, cel shade, mono lens, sticker slap, speed lines) - with selection rules, merge recipes, copy-paste prompts and the 60fps / slow-phone rules. Use for every "make me a cool site / landing page" request.
---

# Signature Web Effects

## Standing order from the owner
Whenever the owner asks for a *cool site*, *mast landing page*, *killer site* or anything similar **without naming an effect**, do not invent a random look and do not ask which one. Pick **one** effect from the twenty-one below, or merge **two at most** using the approved recipes, and build the entire page around it.
Layout, copy, colour, type and motion all serve that one effect.

If a better version of the same idea already exists on the internet, borrow its technique. The twenty-one below are the default well, not the ceiling.

Never stack three or more full-screen effects. Correct dose: one hero effect + one small supporting detail (menu, cursor flourish).

## The twenty-one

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
| 11 | Grain distortion | Images bend like wet film and grain while you scroll fast | Scroll-velocity vertex bend `sin(uv.x*PI)` + grain pass | High |
| 12 | Pixel bloom | Image resolves out of chunky pixels | UV flooring + Bayer 4x4 dither, lerped to full res | High |
| 13 | Curtain type | Headline lines lift from behind a mask | Split lines + `overflow: clip` + `yPercent` stagger | Low |
| 14 | Magnet pull | Buttons pull toward the cursor, then spring back | Radius check + spring offset on transform | Very low |
| 15 | Pinned panels | Section sticks while cards slide sideways | `position: sticky` or ScrollTrigger pin + translate | Medium |
| 16 | Chromatic smear | Hover smears the image like wet paint | Previous-frame decay buffer (`prev * 0.94`) + RGB split | Very high |
| 17 | Manga tone | The page is a printed manga panel: ink, paper, screentone dots | Halftone dot layer `background-blend-mode: screen` + `contrast(16)` | Very low |
| 18 | Cel shade | One object drawn like anime: two flat tones, hard ink outline | `floor(NdotL*2.)/2.` two-band light + inverted-hull outline | High |
| 19 | Mono lens | Black-and-white page; a square lens shows colour, bent | Grayscale mask + lens distortion + radial RGB split | High |
| 20 | Sticker slap | Gen Z zine chaos: stickers you can throw, marquee, tape | Pointer-dragged DOM stickers with inertia + CSS marquee | Low |
| 21 | Speed lines | Manga impact burst radiates from the focal point | `repeating-conic-gradient` + radial mask, one shot | Very low |

Per-effect build notes: `references/effects-01-05.md`,
`references/effects-06-10.md`, `references/effects-11-16.md`,
`references/effects-17-19.md` (manga tone, cel shade, mono lens) and
`references/effects-20-21.md` (sticker slap, speed lines).

## Picking one (mood to effect)

- Luxury, editorial, fashion, studio, architecture: 2 Silk page, 10 Liquid glass + 7 Sunset scroll, or 13 Curtain type
- Launch page, product reveal, bold tech: 1 Glass shatter, 11 Grain distortion, or 3 Flashlight
- Playful, portfolio, photography, personal: 6 Photo trail, 8 Follow text, 12 Pixel bloom, or 14 Magnet pull
- Calm, wellness, nature, travel, story: 5 Pond ripple, 4 Pour scroll, or 7 Sunset scroll
- Publication, magazine, report, long read: 9 Book flip, 13 Curtain type, or 15 Pinned panels
- Music, night, event, cinematic teaser: 7 Sunset scroll + 3 Flashlight, or 16 Chromatic smear
- Work / case studies / projects: 15 Pinned panels + 6 Photo trail
- Anime, manga, comic, game, art drop: 18 Cel shade + 21 Speed lines, or 17 Manga tone
- Black and white, gallery, photo essay, brutal type: 19 Mono lens, or 17 Manga tone + 13 Curtain type
- Gen Z, streetwear, zine, single release, club night: 20 Sticker slap + 17 Manga tone

## Approved merges

- 10 + 5: glass menu floating over a pond-ripple hero (the safe default)
- 7 + 4: day turns to night while liquid floods the page
- 2 + 8: silk hero, headline letters trailing the cursor
- 6 + 3: flashlight reveals a photo trail
- 9 + 7: book pages darken as you read into the night
- 13 + 14 + 7: curtain-type headline, magnet buttons, sunset scroll (quiet but premium)
- 6 + 12 + 15: photo trail, pixel-bloom reveals, pinned horizontal strip (portfolio)
- 17 + 20: manga-tone photos with a sticker-slapped zine layout
- 19 + 13 + 14: black-and-white page, mono lens on the hero, curtain type, magnet buttons
- 18 + 21: cel-shaded hero object, speed-line burst when the CTA is hovered
- 17 + 13: manga page whose panels reveal as masked lines

Forbidden: 1 + 9 + 4 together, any two scroll-hijacking effects (4, 9, 15) in one page, any two shader effects (5, 11, 12, 16, 18, 19) - one WebGL canvas per page, maximum - and 17 + 21 + 18 stacked (one anime/print language per page), and 21 over live body text.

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
- print-style effects (17, 21) never sit on top of body copy

## Copy-paste prompts for the researched eleven

**11 Grain distortion** - "Build a landing page whose images bend like wet film while you scroll: each image sits on a WebGL plane, and scroll velocity pushes a `sin(uv.x*PI)` bulge through its vertices that settles back to flat; lay a fine animated grain over everything at 6-10% opacity. Velocity, not position, drives the bend, so it relaxes to stillness when you stop."

**12 Pixel bloom** - "Hero image resolves out of chunky pixels as it enters the viewport: sample the texture on a floored UV grid, lerp grid size from 40x24 to full resolution across scroll progress, and use a Bayer 4x4 threshold so the transition dithers instead of blurring."

**13 Curtain type** - "Headline reveals line by line from behind an invisible mask: split into lines, clip each line, slide it up from `yPercent: 100` with a 0.06-0.08s stagger and `expo.out`, under a second total, and keep the real sentence in the accessibility tree."

**14 Magnet pull** - "Buttons behave like magnets: within a ~120px radius the element offsets toward the cursor through a spring, the inner label offsets slightly less for depth, and on leave it springs back with a small overshoot. Nothing moves on touch devices."

**15 Pinned panels** - "A project section pins to the viewport while a row of cards slides sideways with vertical scroll; each card's image settles as it centres, a progress bar tracks the strip, and on mobile it degrades to a native swipeable row."

**16 Chromatic smear** - "Hovering a project smears its image like wet paint: each frame reads the previous frame, multiplies it down by 0.94, and adds a splat weighted by pointer velocity, then samples with a small RGB split so the trail decays rather than resetting."

**17 Manga tone** - "Render the whole hero like a printed manga panel: no greys, only ink black, paper white and one 45-degree screentone. Take a grayscale, high-contrast copy of the photo, overlay a repeating radial-gradient dot grid, blend it with `screen` and push `contrast(16)` so the dots snap to pure black; on hover the dot cell grows from 6px to 9px like an enlarger pulling back, while the headline sits on a clean ink layer above the screen."

**18 Cel shade** - "One hero object drawn like anime: quantize the lighting into exactly two bands (`floor(NdotL*2.)/2.`), tint the lit and shadow sides separately, and add a little fbm noise to the threshold so the shadow edge looks hand-drawn; outline it with an inverted hull - the same mesh scaled 1.03 along its normals, black, back faces only - and add four-point sparkles plus hard, never-blurred shadows. Keep it to one object; no cel shading on photos."

**19 Mono lens** - "The page is completely black and white, and a square lens follows the cursor showing the colour world inside it: mask with `step(max(abs(uv.x-c.x), abs(uv.y-c.y)), r)` (x divided by aspect so it stays square), bend the colour inside with a lens distortion, and add an RGB split that grows toward the lens edge. CSS-only version: colour photo under, grayscale copy on top cut by a radial-gradient mask with a 6% soft stop."

**20 Sticker slap** - "Gen Z zine landing page: one calm baseline grid for the headline and CTA, everything else loud - mismatched type weights, stickers rotated 4-8 degrees, tape, circles, a marquee strip running behind. Each sticker is a real element you can drag and throw with inertia (`v *= 0.94`, stop under 0.1), nothing may cover the CTA, text rotation stays under 8 degrees, and reduced motion turns the whole collage static."

**21 Speed lines** - "Manga impact frame: a `repeating-conic-gradient` of thin black lines radiates from the focal point, cut by a radial mask so the middle 40% stays clear, then fires once per interaction - scale 0.9 to 1.15, 220ms, gone. Never loop it, never let it sit over body text."

The owner's original ten prompts, verbatim, are in `PROMPT.md`.
