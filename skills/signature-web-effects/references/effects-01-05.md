# Effects 01-05: build notes

## 1. Glass shatter

**Feel:** the page is a pane of glass. One click fractures it; the shards fall away to reveal the next page behind.

**Build:** two layers. Behind: the next section/page, real DOM. Front: the current page frozen into a texture, cut into 20-40 shards.
- Cheap route: duplicate the hero as an absolutely positioned clone, cut with `clip-path: polygon(...)` shards, animate each with translate/rotate/opacity through GSAP. No WebGL. Fine up to ~30 shards.
- Heavy route: Three.js, one instanced plane per shard, `MeshBasicMaterial` with a texture atlas of the same screenshot, per-shard easing + slight blur/scale to fake depth.
- Pre-click: SVG crack lines on `stroke-dasharray` animation, 150ms, so the click feels caused.

**Pitfall:** the front layer is an image, so text is dead until the shards are gone. Swap the layers out of the DOM after the animation, and keep the shatter triggered once. Do not let the front layer swallow scroll or clicks after it plays.

**Mobile:** a single 300ms crossfade from a poster frame to the next section. Never spawn 40 composited layers on a phone.

## 2. Silk page

**Feel:** the hero hangs like cloth; the cursor pulls it and it settles back.

**Build:** cloth simulation on a plane, not physics on the DOM.
- CPU Verlet: `PlaneGeometry(2, 2, 36, 36)`, ~1369 points, constraints solved once per frame, pointer pins nearby points with a spring. Upload positions to a `BufferGeometry` each frame.
- GPU: keep a rest position buffer and displace in the vertex shader from a `uPointer` uniform with a smoothed falloff plus a couple of slow sine waves for ambient drift.
- Text: render the headline into a canvas texture (draw text with the loaded webfont via `document.fonts.ready`), never try to bend DOM text.

**Pitfall:** image-based hero text is unselectable. Keep a visually hidden real `<h1>` for SEO and screen readers.

**Mobile:** static photograph of the fabric, poster of the headline, no simulation, no pointer listener.

## 3. Flashlight

**Feel:** the page is pitch black; the cursor is the only light.

**Build:** a fixed full-screen div, `background: #000`, masked with `radial-gradient(circle at var(--x) var(--y), transparent 0 80px, #000 170px)` via `mask-image`, and CSS custom properties written from a pointermove listener running inside `requestAnimationFrame`. Add 120ms of lerp so the light lags like a hand-held torch. Optional grain overlay at 4-6% opacity.

**Why it wins:** zero canvas, compositor-only, 60 fps everywhere.

**Pitfall:** if the page is unreadable without a mouse, the site is broken. Guarantee: a visible toggle, and full readability on keyboard focus, touch, reduced motion and no-JS.

**Mobile:** the light follows the finger; on idle, fade to a 30% vignette so the page is still readable.

## 4. Pour scroll

**Feel:** scrolling floods the page with liquid; the surface has real waves.

**Build:** scroll progress 0-1 drives the liquid level. Shader route: a full-screen plane, `level = uProgress`, sum three sine waves with different frequencies and speeds for the surface, plus a thin brighter meniscus line and a soft caustic shimmer. If content must show through, sample the page texture and offset it by the wave normal.

**CSS route (often enough):** two or three SVG wave paths fixed at the bottom, `translateY` driven by scroll, and a `clip-path` reveal on the section above. Animate transform only.

**Pitfall:** do not recompute layout on scroll. Read scrollY in a passive listener, write one CSS variable, let the compositor work. Round progress to 3 decimals.

**Mobile:** SVG waves, no shader, no blur.

## 5. Pond ripple

**Feel:** the page is water; the cursor disturbs it.

**Build:** classic heightfield ripple. A 256x256 float ping-pong buffer, wave equation per frame (`new = (sum of 4 neighbours) / 2 - old`, damped), pointer adds an impulse at its UV. Use the height gradient as a normal map to refract a texture of the page.

**Big decision:** ripple the whole page or just the background? Rippling a DOM page means screenshotting it into a texture, which costs you real text, links and scroll. Rippling only the background image layer is 10x simpler, always 60 fps, and reads as the same effect to a visitor. Default to the background layer.

**Pitfall:** unclamped sims explode into noise. Clamp height to a small range and damp by 0.98-0.995.

**Mobile:** one ripple ring on tap, CSS-only, then back to the still image.
