# Effects 17-19 - anime / manga / mono build notes

## 17 Manga tone
A photo reads as a printed manga panel: paper white, ink black, one 45deg screentone, no grey.
Cheap build, CSS only. Stack the same image twice: bottom copy in colour-turned-mono (`filter: grayscale(1) contrast(1.5)`), top copy carved into dots with a repeating halftone layer:
`background-image: radial-gradient(closest-side, #000, #888) 0/6px 6px space; background-blend-mode: screen; filter: contrast(16)`.
The giant contrast is what snaps the soft dots into pure black, exactly like a print screen.
Canvas version, one cell at a time: `lum = (r*.299+g*.587+b*.114)/255; radius = lum*spacing*0.46`.
Pitfalls: dots under 5px turn to grey mush at 390px, so raise the cell size on small screens; `contrast(16)` is a repaint, animate a wrapper's `transform` instead; never screen body text - put it on an ink layer above.
Fallback: grayscale photo plus a paper-grain overlay.

## 18 Cel shade
One hero object drawn like anime: two bands of light and a hard black outline.
`float ndl = max(dot(N,L),0.); float band = floor(ndl*2.)/2.;` then tint LIT and SHADOW, nothing between. Add `fbm(worldPos)*0.08` to the threshold so the shadow edge is hand-drawn instead of mechanical.
Outline: inverted hull - the same mesh scaled ~1.03 along normals, black, rendered back-face only, so the line thickness stays constant.
Anime garnish: four-point sparkles, hard-edged shadows (never blurred), one speed-line burst on hover (effect 21).
Pitfalls: three or more bands stops reading as print; scale the hull by distance or far objects lose their line; cel shading on a photo looks cheap - use it on one 3D object or an SVG illustration.
Fallback: flat two-tone illustration.

## 19 Mono lens
Page is completely black and white. A square lens follows the cursor and shows the colour world inside it, bent.
Mask: `mask = step(max(abs(uv.x-c.x), abs(uv.y-c.y)), r)` with x divided by the aspect ratio, so the lens stays square at any viewport.
Inside: lens distortion `uv += normalize(uv-c) * pow(len, 3.) * strength` plus a radial RGB shift that grows with distance from the centre.
CSS-only version: colour image under, mono copy on top cut by `mask-image: radial-gradient(circle 220px at var(--x) var(--y), transparent 58%, #000 66%)` - that soft stop is the lens edge.
Pitfalls: no lens on touch (park it over the hero centre, or drop it); RGB split must scale with radius or the square border fringes; keep the mono layer below text.
Fallback: mono page, colour on hover only.
