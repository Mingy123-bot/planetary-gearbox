# planetary-gearbox — 5:1 print-in-place planetary gearbox (single print, no assembly)

One `.sculta` file defines the whole gearbox: fixed ring-gear frame, sun input, 3 planets,
carrier output. It prints as **one piece** in its working position — no supports, no fasteners,
no assembly. Turn the small top knob, the big top knob (carrier) turns 1/5 as fast:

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
| `parts/planetary_pip.stl` | the print — all 6 bodies in place, 88 × 88 × 25.1 mm |
| `planetary.glb` | assembly with materials |
| `preview.png` / `blueprint.svg` | renders |

## Gear data (verified, not eyeballed)

- module `m = 1.5`, pressure angle `20°`, 8.0 mm face width, 3 planets at 120°
- sun **12T**, planet **18T** ×3, internal ring **48T** — `Zr = Zs + 2·Zp → 48 = 12 + 36` ✓
- assembly condition `(Zs+Zp)/N = 30/3 = 10` integer ✓ (120° placement is a whole number of
  pitches on the sun (4), the planet (6) and the ring (16), so all three meshes stay in phase
  in every carrier position)
- tooth thickness at the pitch circle: `p/4 − 0.15` on every gear → **0.30 mm backlash per mesh**
- tip widths: sun 0.58, planet 0.69, ring 1.12 mm; ring root gap 0.99 mm (all ≥ 1.4 × 0.4 nozzle)
- centre distance 22.5 mm; tip-to-root clearances 0.375 / 0.5 mm (no bottoming)
- involute flanks generated from the base circle (not trapezoids), radial shank below the base
  circle on the two external gears (12T and 18T are below 17T, so the root is not involute)

## Z stack (mm) — why it can be printed in place

| band | z | part |
|---|---|---|
| floor | 0 … 2.8 | frame floor with the sun's foot pocket |
| gears | 3.2 … 11.2 | sun, 3 planets, ring teeth (in the frame) |
| carrier | 11.6 … 13.2 | carrier spider + rim ring + 3 planet pins (pins run down to z 3.2) |
| lip | 13.7 … 15.7 | frame's inward 45° lip overhanging the carrier rim |
| knobs | 13.0 … 25.1 | carrier output knob Ø17 × 3.8 mm, sun input knob Ø12 rising through it |

- The **0.4 mm gaps** (2 layers at 0.2 mm) are the clearances: gears float 0.4 above the floor,
  the carrier floats 0.4 above the gear tops. Print at **0.2 mm layers** — that is what the 0.4
  was sized for.
- **Sun capture**: the sun's foot is a 45° dovetail cone (Ø11 at the bed) inside a matching
  coned pocket in the frame floor → the sun cannot lift out (0.30 mm cone gap, 2.3 mm of
  dovetail) and is centred by its Ø8 shaft in the Ø8.6 neck hole. Its gear disc is printed as
  part of the same column, so the sun needs no print-over at all.
- **Carrier capture**: the carrier's Ø75.6 rim ring rides under the frame's 45° lip (1.8 mm
  radial overlap); radial location is the ring-to-bore fit (0.20 mm).
- **Carrier pins** stand in the planet bores (Ø7.4 in Ø8.0, 0.3/side) and join the carrier's
  arms above; the planets self-centre in the mesh (0.3 float).
- The two knobs are the two ends of the train: grip the knurled frame, turn the **Ø12 grey
  knob** (sun, input) — the **Ø17 orange knob** (carrier, output) turns 5× slower. The rib on
  the carrier arm is a pointer; the notch on the frame's top face is the index, so you can
  count: 5 turns in = 1 turn out. The 3 planets orbit and spin at 1.667× per carrier turn.

## Verification (run by ./build.sh, printed by the tool)

- `WT=ok NM=0` on all 6 bodies (watertight, 0 non-manifold)
- static clearances: frame↔carrier **0.200**, frame↔sun **0.215** (the dovetail cone),
  frame↔planets **0.278**, sun↔planets **0.277**, carrier↔sun **0.281**,
  carrier↔planets **0.281**, planet↔planet **8.98** — all `CLEAR`
- **kinematic check** (the real conjugate motion, not just the rest pose): the model builds the
  moving train at 6 carrier angles over one whole ring-tooth pitch (0.625 … 7.5°, i.e. the sun
  sweeps 37.5° > one full sun pitch) with `sun = 5ψ`, `carrier = ψ`, planet spin
  `−(Zs/Zp)·4ψ` relative + ψ, and queries 9 clearances at each pose: **54/54 CLEAR**, min
  0.19 mm (carrier rim ↔ frame bore). No tooth collision anywhere in the cycle.
- exported STL: 18 672 tris, 0 non-manifold edges, min z = 0.00, volume 55.6 cm³

## How to print

- **0.4 mm nozzle, 0.2 mm layers** (mandatory — the 0.4 gaps are 2 layers), 3–4 walls,
  20–30 % infill, **no supports**, no brim needed. PLA or PETG.
- Print in the exported orientation (frame knurl on the bed, knobs up). Do not rotate.
- Let it cool fully before freeing: flex the frame and turn the small knob once to break the
  gaps. If it feels fused, the first layer is squashed too much or the layer height is not 0.2
  — re-slice at 0.2 with 95 % flow; the gaps are all 0.4 mm by design.

## Deliberate approximations

- Hand-turned demo gearbox, not a torque transmission: no bearings, no thrust washers, 0.3 mm
  printed-polymer backlash, planets float 0.3 mm radially on their pins (they self-centre in
  the mesh), axial play ≈ 0.8 mm on the planets and 0.3 mm on the sun.
- Teeth are involute flanks truncated to a flat tip (no tip rounding), no root fillet, no
  profile shift. Contact ratio ≈ 1.6, fine for a hand-driven demo.
- Knurls are straight vertical flutes cut with cylinder booleans; knobs are single-piece with
  their shafts.
- Zero-modification reuse: the ring gear's teeth occupy the frame's inner wall from z 3.2 to
  11.2 only, so the same frame bore is the carrier's bearing above and the sun's pocket below.
