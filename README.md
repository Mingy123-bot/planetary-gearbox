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
| `parts/planetary_pip.stl` | the print — all 6 bodies in place, **Ø66 × 13.4 mm** |
| `planetary.glb` | assembly with materials |
| `preview.png` / `blueprint.svg` | renders |

## Gear data (verified, not eyeballed)

- **whole model scaled to 75 %** (`S = 0.75` in the source): every size *and* clearance is
  0.75 × the original Ø88 × 17.9 build, so the mesh clearance is now ~0.21 mm — see *How to
  print*.
- module **`m = 1.125`**, pressure angle `20°`, **1.875 mm face width**, 3 planets at 120°
- sun **12T**, planet **18T** ×3, internal ring **48T** — `Zr = Zs + 2·Zp → 48 = 12 + 36` ✓
- assembly condition `(Zs+Zp)/N = 30/3 = 10` integer ✓ (120° placement is a whole number of
  pitches on the sun (4), the planet (6) and the ring (16), so all three meshes stay in phase
  in every carrier position)
- tooth thickness at the pitch circle: `p/4 − 0.15` on every gear → **0.225 mm backlash per mesh**
- tip widths: sun 0.435, planet 0.52, ring 0.84 mm
- centre distance 16.875 mm; tip-to-root clearances 0.28 / 0.375 mm (no bottoming)
- involute flanks generated from the base circle (not trapezoids), radial shank below the base
  circle on the two external gears (12T and 18T are below 17T, so the root is not involute)

## Z stack (mm) — no floor, no supports

| z | part | note |
|---|---|---|
| 0 … 1.875 | sun, 3 planets | **on the bed**: bed footprint = the full gear disc |
| 0 … 2.175 | ring (48T internal), part of the frame | ring teeth printed from z 0 too |
| 0 … 3.675 | 3 pins, part of the carrier | stand on the bed inside the planet bores |
| 2.475 … 4.125 | **carrier bars**: 3 straight rectangles (3.75 wide), pad-to-pad | inner edge r 6.56, 1.3 over the sun's tips |
| 2.925 … 4.125 | carrier **web plate**: the triangle fills in, hole = the cone void | 0.75 below the pads' top |
| 2.925 … 8.625 | **output knob**: Ø14.25, 12 grooves, on the same 45° cone | cone `r + z = 10.05`, starts at the knob's own r |
| 0 … 5.325 | frame: knurled ring, 48T internal gear, plain bore above the teeth | no lip, no notch |
| → 13.425 | sun shaft Ø6 → Ø9 knob (10 flutes) | **input** knob, pokes out of the carrier bore |

**Nothing needs support.** Every wall is vertical except 45° cones (the sun's knob and the
cone under the output knob), and every part starts on the bed:

- **Gears on the bed** — sun, planets and ring teeth all start at z 0; no gear has a first
  layer over air.
- **Carrier = 3 straight bars + web plate + grooved knob, all on one 45° cone.** First layer
  = three 3.75 mm-wide rectangles, one per triangle edge, pad-to-pad: a triangular outline
  bridged between the planets, **straight** (no cut-out around the sun). At z 2.925 (1 mm
  under the pads' top in unscaled units) the triangle **fills in as a web plate** and the
  output knob's ring starts at the same height — so the wide part is a hole inside the
  triangle, not a thin ring, and the knob is plugged into the whole triangle. Plate and knob
  are cut by the 45° cone `r + z = 10.05` whose radius at z 2.925 is the knob's own radius
  (7.125), so the underside is one conical hollow from the plate's rim down to the bore at
  z 6.825. Knob: Ø14.25, 12 semicircular grooves like the input knob, top 8.625, Ø6.45 bore.
- **Knob support**: wall starts at 2.925 inside the plate (0.75 mm overlap into the triangle
  on all three edges), 1.2 mm of plate under the knob, cone closes at the bore — nothing
  floats.
- **Sun retention**: the Ø6.45 centre bore takes the sun's Ø6 shaft; the sun's Ø9 knob
  (cone r 3→4.5) cannot pass it.
- **Planet retention**: each planet's bore has a 45° bottom shoulder (r 3.75 → 3.0) over the
  pin's Ø7.05 head.
- The carrier is centred by the Ø6.45 bore on the sun's shaft and by the 3 pins in the planet
  bores; planets float 0.22 mm radially on their pins and self-centre.
- Grip the knurled frame, turn the **Ø9 grey knob** (sun, input) — the **orange Ø14.25 grooved
  knob** (carrier, output) turns 5× slower: 5 turns in = 1 turn out.

**Two consequences of cutting the blades back** (an earlier version reached the frame):

- **No axial capture.** The train (carrier + sun + planets) is held together by the bore/knob
  and pin-head shoulders, but nothing holds it *into* the frame — lift the knob and the whole
  train comes out. The frame's 45° lip was removed with the blades.
- **The carrier rests on the gears.** With no blade ends to land on the ring-gear tooth tops,
  the plate drops 0.6 onto the sun and planet tooth tops, so the output drags slightly on the
  sun. If that bothers you, say so — a small fixed-frame seat has to be added back.

## Verification (run by ./build.sh, printed by the tool)

- `WT=ok NM=0` on all 6 bodies (watertight, 0 non-manifold)
- static clearances (69 queries, all `CLEAR`): carrier↔frame **5.47** (no longer touches the
  frame), frame↔planets **0.209**, sun↔planets **0.208**, carrier↔sun **0.222** (shaft in the
  centre bore), carrier↔planets **0.209** (pin head in the planet's bore shoulder),
  planet↔planet **6.73**
- **kinematic check** (real conjugate motion, not just the rest pose): 6 carrier angles over one
  whole ring-tooth pitch (0.625 … 7.5°, so the sun sweeps 37.5° > one sun pitch) with
  `sun = 5ψ`, `carrier = ψ`, planet spin `−(Zs/Zp)·4ψ` relative + ψ; 9 clearances per pose:
  **54/54 CLEAR**, min **0.206** mm. No tooth collision anywhere in the cycle.
- **retention probes** (in-source; an empty intersection aborts the build): sun pushed down
  3 mm → caught by its knob cone in the centre bore; sun lifted 2 mm → caught by the carrier
  underside; planet pushed down 3 mm → caught by the pin head. All three intersect as required.
- exported STL: 18 738 tris, 0 non-manifold edges, min z = 0.00, 8.0 cm³ (Ø66 × 13.4)
- carrier layer probes: z 2.6 → 3 straight bars + pads + pins, 370 mm²; z 3.05 → web plate with
  the cone's hole (444 mm²); z 5.6 → knob wall only (92 mm²); z 8.5 → top face, Ø14.2, 122 mm²

## How to print

- **0.4 mm nozzle, 0.2 mm layers**, 3–4 walls, 20–30 % infill, **supports OFF** (nothing needs
  them — see the Z stack), no brim. PLA or PETG.
- Print in the exported orientation (frame knurl + gear faces on the bed, knobs up). Do not
  rotate.
- Clearances are now 0.21 mm (0.75 × 0.28): at 0.4 mm / 0.2 mm that is half a line — if
  anything welds, use a 0.3 mm nozzle or 0.16 mm layers (or print at 100 % instead of 75 %).
- Let it cool, then turn the input knob. The carrier's first layer sits 0.6 mm above the gear
  tops; if it welded there, 0.16 mm layers or 95 % flow.

## Deliberate approximations

- Hand-turned demo gearbox, not a torque transmission: no bearings, no thrust washers, 0.225 mm
  printed-polymer backlash, planets float 0.22 mm radially on their pins.
- Teeth are involute flanks truncated to a flat tip (no tip rounding), no root fillet, no
  profile shift. Contact ratio ≈ 1.6, fine for a hand-driven demo.
- The carrier prints 0.6 mm above the gear tops: its first layer is only 3 straight bars
  (bridges pad-to-pad, 29 mm) plus pads and the 3 bed-standing pins; at 2.925 the triangle web
  fills in and the knob grows inward from it at 45°. After the drop it rests on the gear tops
  (see the consequences above).
- Knurls are straight vertical flutes cut with cylinder booleans; knobs are single-piece with
  their shafts.
