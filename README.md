# planetary-gearbox — 5:1 print-in-place planetary gearbox (single print, no assembly)

One `.sculta` file defines the whole gearbox: fixed ring-gear frame, sun input, 3 planets,
carrier output. It prints as **one piece** in its working position — no supports (slicer
support off), no fasteners, no assembly. Turn the small top knob, the big top knob (carrier)
turns 1/5 as fast:

```
ratio = 1 + Zr/Zs = 1 + 48/12 = 5.000 : 1     (ring fixed, sun in, carrier out)
```

```
./build.sh
```

Requires only `npx -y sculta-3d`. Outputs:

| file | what |
|---|---|
| `planetary.sculta` | parametric source (mm, Z-up, bed = z 0) |
| `parts/planetary_pip.stl` | the print — all 6 bodies in place, Ø88 × 17.9 mm |
| `planetary.glb` | assembly with materials |
| `preview.png` / `blueprint.svg` | renders |

## Gear data (verified, not eyeballed)

- module `m = 1.5`, pressure angle `20°`, **2.5 mm face width** (1/3 of the first design's 7.6), 3 planets at 120°
- sun **12T**, planet **18T** ×3, internal ring **48T** — `Zr = Zs + 2·Zp → 48 = 12 + 36` ✓
- assembly condition `(Zs+Zp)/N = 30/3 = 10` integer ✓ (120° placement is a whole number of
  pitches on the sun (4), the planet (6) and the ring (16), so all three meshes stay in phase
  in every carrier position)
- tooth thickness at the pitch circle: `p/4 − 0.15` on every gear → **0.30 mm backlash per mesh**
- tip widths: sun 0.58, planet 0.69, ring 1.12 mm; ring root gap 0.99 mm (all ≥ 1.4 × 0.4 nozzle)
- centre distance 22.5 mm; tip-to-root clearances 0.375 / 0.5 mm (no bottoming)
- involute flanks generated from the base circle (not trapezoids), radial shank below the base
  circle on the two external gears (12T and 18T are below 17T, so the root is not involute)

## Z stack (mm) — no floor, no supports

| z | part | note |
|---|---|---|
| 0 … 2.5 | sun, 3 planets | **on the bed**: bed footprint = the full gear disc |
| 0 … 2.9 | ring (48T internal), part of the frame | ring teeth printed from z 0 too |
| 0 … 5.5 | 3 pins, part of the carrier | stand on the bed inside the planet bores |
| 3.3 … 5.5 | **carrier bars**: 3 straight rectangles (5 mm wide), pad-to-pad along the triangle edges | inner edge r 8.75, 1.75 mm over the sun's tips, 0.8 above them |
| 4.75 … 11.5 | carrier knob: Ø19, 12 grooves (like the input knob), on a 45° cone | cone r + z = 14.25 grows in from the bars |
| 0 … 7.1 | frame: knurled ring, 48T internal gear, plain bore above the teeth | no lip, no notch |
| → 17.9 | sun shaft Ø8 → Ø12 knob (10 flutes) | **input** knob, pokes out of the carrier bore |

**Nothing needs support.** Every wall is vertical except 45° cones (the sun's knob and the
cone under the output knob), and every part starts on the bed:

- **Gears on the bed** — sun, planets and ring teeth all start at z 0; no gear has a first
  layer over air.
- **Carrier = 3 straight bars + a grooved knob on a 45° cone.** First layer = three 5 mm-wide
  rectangles, one per triangle edge, pad-to-pad: a triangular outline bridged between the
  planets, **straight** (no cut-out around the sun). The bars' inner edge is at r 8.75, so they
  overlap the sun's teeth by 1.75 mm in plan — harmless, they are 0.8 mm above the sun's top.
  Above the bars a **45° cone** (`r + z = 14.25`) grows inward from their inner edges, and the
  cone carries the **output knob**: Ø19, 12 semicircular grooves (same style as the input knob),
  top 11.5, Ø8.6 bore.
- **Knob support**: the knob's wall starts at z 4.75 inside the bars (0.75 mm overlap all round
  the triangle's inner edges) and its underside is the 45° cone down to the bore at z 9.95 —
  nothing floats.
