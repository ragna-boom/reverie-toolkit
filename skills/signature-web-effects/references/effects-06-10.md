# Effects 06-10: build notes

## 6. Photo trail

**Feel:** the cursor leaves a trail of photographs that drop in and fade out.

**Build:** a fixed overlay with a pool of 12-16 `<img>` nodes, reused, never created per event.
- Spawn when the pointer has travelled more than a threshold (say 90px) since the last spawn.
- Place with a little random offset and rotation, `scale(0.7)` to `scale(1)` with a soft ease, hold, then fade to 0 over about 1.2s and return to the pool.
- Interpolate spawn position along the path so fast flicks still look like a trail, not a line of dots.
- Preload with `img.decode()` before the first pointer move; serve small webp/avif at 2x the display size.

**Why it wins:** DOM only, GPU-friendly, no canvas, 60 fps by construction.

**Pitfall:** spawn on every pointermove and you will queue hundreds of nodes. Throttle by distance, cap the pool, and recycle.

**Mobile:** fire on drag only, three photos max, or replace with a subtle swipe reveal.

## 7. Sunset scroll

**Feel:** scrolling forwards in the day; by the end the sun has set and the page is night.

**Build:** one scroll-driven timeline (GSAP ScrollTrigger, `scrub: true`) writing a single `--p` value 0-1, and everything else reads it:
- sky: two stacked gradient layers, the night one at `opacity: var(--p)`
- sun: `translateY` from 0 to the horizon, `scale` down, `filter` warmth shifting toward a deep orange
- stars: one pre-rendered transparent PNG or a canvas painted once, fading in after 0.6
- copy: brand colour moving from warm to cool through a registered `@property` colour so it interpolates smoothly

**Perf rule:** only the frame's `--p` write is JS. Everything else is CSS. Do not blur or `backdrop-filter` large areas while scrolling.

**Pitfall:** scrubbing a `filter: blur()` over a fullscreen layer is the usual 20 fps culprit.

**Mobile:** same structure, drop the glow layers, keep gradient plus sun plus stars.

## 8. Follow text

**Feel:** each letter of the headline turns its head to watch the cursor, then falls back in line.

**Build:** split the headline into one `<span>` per letter (wrap words in `white-space: nowrap` spans so wrapping still works). One pointermove listener sets a target; each letter lerps its own translate on rAF, with delay scaled by distance from the cursor so the movement ripples outward. Cap displacement at ~18px, spring back with a slightly underdamped ease.

**Accessibility:** the split version gets `aria-hidden="true"` and the original string is announced once from a visually hidden heading. Letters must not break selection, so keep the effect on a short display line, not on body copy.

**Perf:** transform only, no per-letter layout reads. 60 letters is nothing; 600 is a mistake.

**Mobile:** off, or a single gentle entrance stagger on load.

## 9. Book flip

**Feel:** each scroll gesture turns one page, like reading a book.

**Build:** a stage with `perspective: 2000px`. Each leaf is two faces (`front`, `back`, `backface-visibility: hidden`) hinged on the left with `transform-origin: left center`. Advance with `rotateY(-180deg)` and a 900ms cubic-bezier; add a page-curl via a gradient shadow that sweeps across the turning face, and a dark spine gradient on the gutter.

**Navigation:** do not hijack the scrollbar. Use wheel/swipe/keydown with a threshold and an `isAnimating` lock so one gesture equals one page, then let the page height stay stable.

**Pitfalls:** mirrored back-face text (build the back face as its own correctly-oriented panel), content taller than the leaf, and print. Keep a plain stacked fallback for reduced motion and short screens.

**Mobile:** tap or swipe zones, same 3D transform, one page per gesture.

## 10. Liquid glass

**Feel:** the menu is a slab of frosted glass that bends and thickens whatever scrolls beneath it.

**Build:** `backdrop-filter: blur(18px) saturate(160%)` plus a 1px white-ish inset border, a soft outer shadow, a diagonal specular sheen (a translucent gradient overlay), and 3-4% noise so it reads as material, not as a CSS blur. The bend: an SVG `feDisplacementMap` filter referenced from `backdrop-filter: url(#bend)` as progressive enhancement; where unsupported it degrades to plain frosted glass, which is fine.

**Pitfall:** `backdrop-filter` is the most expensive thing on this list on mobile. Reduce radius on small screens (8-10px), never stack two blurred layers, and never animate the blur value.

**Nice extra:** a 120ms springy scale on menu items, and the glass darkening slightly as you scroll past 60%.

**Mobile:** frozen bottom bar, blur 8px, no displacement.
