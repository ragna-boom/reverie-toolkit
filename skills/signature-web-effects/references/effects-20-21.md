# Effects 20-21 - Gen Z and manga-motion build notes

## 20 Sticker slap (Gen Z maximalist)
Anti-design zine: mismatched type, stickers at 4-8deg, tape, circles, a marquee strip, one loud colour.
Every sticker is a positioned `<span>`/`<img>` dragged with pointer events and thrown with inertia: `v *= 0.94` per frame, stop under `|v| < 0.1`, transform only, `pointer-events: none` once it is parked.
A CSS marquee gives constant background motion: duplicate the row once, `translate3d(-50%,0,0)` over 20-40s linear, pause on hover, `prefers-reduced-motion` stops it.
Pitfalls: chaos needs one calm anchor - headline and CTA on a real baseline grid, or the page is unreadable; 8-10 stickers maximum, art lazy-loaded; text rotation under 8deg; nothing may cover the CTA hit area.
Fallback: static collage with a single hover wiggle.

## 21 Speed lines
Manga impact frame. An overlay per section:
`background: repeating-conic-gradient(from 0deg at var(--x) var(--y), #000 0deg 1.2deg, transparent 1.2deg 4deg)`,
cut back by a radial mask so the middle 30-40% stays clear and the lines radiate from the focal point.
Fire once per interaction: scale 0.9 -> 1.15 with opacity, 180-260ms, then remove.
Pitfalls: full-strength lines over text make it unreadable - always mask the centre; conic gradients repaint, so animate the overlay's `transform` and `opacity` only; never loop it (nausea / photosensitivity).
Fallback: a static burst illustration.

## Sources
Distilled from: Codrops 'Efecto: Real-Time ASCII and Dithering' (2026-01), 'Scroll-based SVG Filter Animations on Text' (2024-08), 'Case Study: Ronin161 Portfolio' toon shading (2024-02), 'Still: From Akira to Ink Wash' (2026-09), 'Mouse-Following Square Lens Effect' (2026-08), CSS halftone notes (leanrada, css-irl, Frontend Masters), manga STYLE.md references, Retro Anime design reference, Codrops CSS-only marquee and K72 marquee hover.
