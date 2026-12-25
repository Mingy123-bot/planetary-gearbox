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
| 3.3 … 4.9 | **carrier bars**: 3 rectangles, one along each triangle edge pad-to-pad | shape below is cut by a 45° cone (r + z = 14.1) |
| 3.3 … 11.5 | carrier centre: 12T **output gear** (same profile as the sun), Ø8.6 bore | cone cut grows the bars inward into it |
| 0 … 7.1 | frame: knurled ring, 48T internal gear, plain bore above the teeth | no lip, no notch |
| → 17.9 | sun shaft Ø8 → Ø12 knob (10 flutes) | **input** knob, pokes out of the carrier bore |

**Nothing needs support.** Every wall is vertical except 45° cones (the sun's knob, the
carrier's underside and the output gear's underside), and every part starts on the bed:

- **Gears on the bed** — sun, planets and ring teeth all start at z 0; no gear has a first
  layer over air.
- **Carrier = skeletal triangular frame + 12T output gear.** The first layer is three
  **bars** (one rectangle per triangle edge, 2.45 mm wide as sliced) running pad-to-pad, i.e. a
  triangular outline bridged between the planets, with **nothing above the sun** — the bars'
  inner edges sit at r 10.8, 0.3 clear of the sun's tooth tips. Below the layer plane everything
  is cut by a **45° cone** `r + z = 14.1`: as it rises, each bar's inner edge tilts inward and
  the three of them close into the centre, which is the **12T gear-shaped output knob**
  (m 1.5, same involute profile as the sun, Ø21 tips, Ø14.25 roots, Ø8.6 bore).
  The 3 pins stand on the bed through the planet bores and into the pads.
- **No overhangs over the sun**: at z 3.3 the nearest carrier material is at r 10.8, and
  everything inward of that is a 45° slope up to the gear's root radius (z ≈ 7).
- **Sun retention**: the Ø8.6 centre bore of the triangle takes the sun's shaft; the sun's Ø12
  knob (cone r 4→6) cannot pass it.
- **Planet retention**: each planet's bore has a 45° bottom shoulder (r 5.0 → 4.0) over the pin's
  Ø9.4 head.
- The carrier is centred by the Ø8.6 bore on the sun's shaft and by the 3 pins in the planet
  bores; planets float 0.3 mm radially on their pins and self-centre. (`g=` in the eval output
  is genus, not shell count: `g=4` = centre bore + the 3 slits between bars and gear.)
- Grip the knurled frame, turn the **Ø12 grey knob** (sun, input) — the **orange 12T gear**
  (carrier, output) turns 5× slower: 5 turns in = 1 turn out.

**Two consequences of cutting the blades back** (they used to reach the frame):

- **No axial capture any more.** The train (carrier + sun + planets) is held together by the
  bore/knob and pin-head shoulders, but nothing holds it *into* the frame — lift the triangle
  and the whole train comes out. The frame's 45° lip was removed with the blades.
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
- exported STL: 18 638 tris, 0 non-manifold edges, min z = 0.00, 17.8 cm³ (Ø88 × 17.9)
- carrier first layer (probed at z 3.3–3.5): 3 bars + pads + pins only, 534 mm², nothing inside r 10.8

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
- The carrier prints 0.8 mm above the gear tops: its first layer is only 3 bars (bridges
  pad-to-pad, 39 mm) plus pads and the 3 bed-standing pins; everything else grows at 45° from
  the cone. After the drop it rests on the gear tops (see the consequences above).
- Knurls are straight vertical flutes cut with cylinder booleans; knobs are single-piece with
  their shafts.
