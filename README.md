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
| 3.3 … 4.9 | carrier underside: 45° chamfer, three vertex pads, centre bore | chamfered from an inset triangle to the full one |
| 4.9 … 11.5 | carrier knob: plain **Ø19 cylinder** on the plate | **output**: the triangle stops at the plate |
| 0 … 7.1 | frame: knurled ring, 48T internal gear, plain bore above the teeth | no lip, no notch |
| → 17.9 | sun shaft Ø8 → Ø12 knob (10 flutes) | **input** knob, pokes out of the carrier bore |

**Nothing needs support.** Every wall is vertical except two 45° cones (the sun's knob and the
carrier's underside chamfer), and every part starts on the bed:

- **Gears on the bed** — sun, planets and ring teeth all start at z 0; no gear has a first
  layer over air.
- **Carrier = a 1.6 mm triangular plate + a plain Ø19 cylinder on top**, no blades, no ring.
  The triangle's vertices sit on the three planet centres (r 22.5) and each vertex has a Ø9.4
  pad covering that planet's bore; the 3 pins stand on the bed through the bores up into the
  pads. Plate underside chamfered 45° from an inset triangle (r 19.3) so the first layer over
  air is a small triangle. Above the pads / plate top (z 4.9) there is **no triangle** — just
  the cylinder, which is what you turn. `g=1` in the eval output — one shell.
- **Sun retention**: the Ø8.6 centre bore of the triangle takes the sun's shaft; the sun's Ø12
  knob (cone r 4→6) cannot pass it.
- **Planet retention**: each planet's bore has a 45° bottom shoulder (r 5.0 → 4.0) over the pin's
  Ø9.4 head.
- The carrier is centred by the Ø8.6 bore on the sun's shaft and by the 3 pins in the planet
  bores; planets float 0.3 mm radially on their pins and self-centre.
- Grip the knurled frame, turn the **Ø12 grey knob** (sun, input) — the **orange Ø19 cylinder**
  (carrier, output) turns 5× slower: 5 turns in = 1 turn out.

**Two consequences of cutting the blades back** (they used to reach the frame):

- **No axial capture any more.** The train (carrier + sun + planets) is held together by the
  bore/knob and pin-head shoulders, but nothing holds it *into* the frame — lift the triangle
  and the whole train comes out. The frame's 45° lip was removed with them.
- **The carrier rests on the gears.** With no blade ends to land on the ring-gear tooth tops,
  the plate drops 0.8 onto the sun and planet tooth tops, so the output drags slightly on the
  sun. If that bothers you, say so — a small fixed-frame seat has to be added back.

## Verification (run by ./build.sh, printed by the tool)

- `WT=ok NM=0` on all 6 bodies (watertight, 0 non-manifold)
- static clearances (69 queries, all `CLEAR`): carrier↔frame **7.30** (no longer touches the
  frame), frame↔planets **0.278**, sun↔planets **0.277**, carrier↔sun **0.295** (shaft in the
  centre bore), carrier↔planets **0.279** (pin head in the planet's bore shoulder),
  planet↔planet **8.98**
- **kinematic check** (real conjugate motion, not just the rest pose): 6 carrier angles over one
  whole ring-tooth pitch (0.625 … 7.5°, so the sun sweeps 37.5° > one sun pitch) with
  `sun = 5ψ`, `carrier = ψ`, planet spin `−(Zs/Zp)·4ψ` relative + ψ; 9 clearances per pose:
  **54/54 CLEAR**, min 0.19 mm. No tooth collision anywhere in the cycle.
- **retention probes** (in-source; an empty intersection aborts the build): sun pushed down
  3 mm → caught by its knob cone in the centre bore; sun lifted 2 mm → caught by the carrier
  underside; planet pushed down 3 mm → caught by the pin head. All three intersect as required.
- exported STL: 17 178 tris, 0 non-manifold edges, min z = 0.00, 18.8 cm³ (Ø88 × 17.9); carrier is 1 shell

## How to print

- **0.4 mm nozzle, 0.2 mm layers**, 3–4 walls, 20–30 % infill, **supports OFF** (nothing needs
  them — see the Z stack), no brim. PLA or PETG.
- Print in the exported orientation (frame knurl + gear faces on the bed, knobs up). Do not
  rotate.
- Let it cool, then turn the input knob. The carrier's first layer sits 0.8 mm above the gear
  tops; if it welded there, slice at 0.16 mm layers or 95 % flow.

## Deliberate approximations

- Hand-turned demo gearbox, not a torque transmission: no bearings, no thrust washers, 0.3 mm
  printed-polymer backlash, planets float 0.3 mm radially on their pins.
- Teeth are involute flanks truncated to a flat tip (no tip rounding), no root fillet, no
  profile shift. Contact ratio ≈ 1.6, fine for a hand-driven demo.
- The carrier prints 0.8 mm above the gear tops on its 3 bed-standing pins and a small 45°
  chamfered triangle; after the drop it rests on the gear tops (see the consequences above).
- Knurls are straight vertical flutes cut with cylinder booleans; knobs are single-piece with
  their shafts.
