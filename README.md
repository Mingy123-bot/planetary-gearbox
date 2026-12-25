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
| `parts/planetary_pip.stl` | the print — all 6 bodies in place, Ø88 × 23.0 mm |
| `planetary.glb` | assembly with materials |
| `preview.png` / `blueprint.svg` | renders |

## Gear data (verified, not eyeballed)

- module `m = 1.5`, pressure angle `20°`, 7.6 mm face width, 3 planets at 120°
- sun **12T**, planet **18T** ×3, internal ring **48T** — `Zr = Zs + 2·Zp → 48 = 12 + 36` ✓
- assembly condition `(Zs+Zp)/N = 30/3 = 10` integer ✓ (120° placement is a whole number of
  pitches on the sun (4), the planet (6) and the ring (16), so all three meshes stay in phase
  in every carrier position)
- tooth thickness at the pitch circle: `p/4 − 0.15` on every gear → **0.30 mm backlash per mesh**
- tip widths: sun 0.58, planet 0.69, ring 1.12 mm; ring root gap 0.99 mm (all ≥ 1.4 × 0.4 nozzle)
- centre distance 22.5 mm; tip-to-root clearances 0.375 / 0.5 mm (no bottoming)
- involute flanks generated from the base circle (not trapezoids), radial shank below the base
  circle on the two external gears (12T and 18T are below 17T, so the root is not involute)

## Z stack (mm) — no floor, nothing floats over air

| z | part | note |
|---|---|---|
| 0 … 7.6 | sun, 3 planets | **on the bed**: bed footprint = the full gear disc |
| 0 … 8.0 | ring (48T internal), part of the frame | ring teeth printed from z 0 too |
| 8.4 … 10.0 | carrier = hub + 3 blades + 3 pins, as printed | 0.8 above the gears |
| → rests | carrier drops 0.4 onto the ring-gear tooth tops | final gap over the gears **0.4** |
| 10.2 … 12.2 | frame top lip, 45° cone to r 36.0 | overhangs the blade ends (0.4 print gap) |
| → 16.6 | carrier hub Ø19 (output knob, 12 flutes) | |
| → 23.0 | sun shaft Ø8 → knob Ø12 (input knob, 10 flutes) | |

**Nothing needs support.** Every wall is vertical except two 45° cones (the frame lip and the
sun's knob), and every part starts on the bed:

- **Gears on the bed** — the sun, the planets and the ring teeth all start at z 0, so no gear
  has a first layer over air.
- **Carrier = hub + 3 blades only** (no separate ring). The blades now run out to the frame
  bore (r 37.8, corners clipped to that circle) and their outer ends sit **under the frame's
  45° lip**, which is what captures the carrier axially. (Fixed: the previous version had a
  separate r 35.4–37.8 rim ring that the blades never reached — it printed as a loose, floating
  ring and did nothing. `g=1` in the eval output confirms the carrier is one shell now.)
- **Carrier thrust**: the blade ends land on the ring-gear tooth tops (0.4 print gap, then a
  0.4 drop) — a flat sliding thrust face on the fixed frame, never on a rotating gear.
- **6 breakaway tabs**, 2 per blade at its **outer corners** (r 34.3, y ±4.2), Ø0.9 × 1.0 mm,
  standing on the planet tops: they hold the blade's first layer up so the printer can bridge
  the 0.8 mm gap. Twist the input knob: the sun turns 5× and the planets 1.67× relative to the
  carrier, so all six snap (~1–2 kgf·cm at the Ø12 knob by bending estimate). No tabs in the
  middle of the blades any more.
- **Sun retention**: the sun's gear top is 0.4 below the carrier after the drop, and its Ø12
  knob (cone r 4→6) cannot pass the carrier's Ø8.6 hub bore — the sun hangs on its own knob
  cone and cannot be pushed up through the carrier.
- **Planet retention**: each planet's bore has a 45° bottom shoulder (r 5.0 → 4.0) over the pin's
  Ø9.4 head, so a planet can ride up 0.3 mm but cannot slide off the pin.
- The sun is centred by the carrier's Ø8.6 hub bore and self-centres in the 3-planet mesh; the
  planets float 0.3 mm radially on their pins and self-centre too. The carrier is centred by
  the frame bore (0.20 mm).
- Grip the knurled frame, turn the **Ø12 grey knob** (sun, input) — the **Ø19 orange knob**
  (carrier, output) turns 5× slower. The rib on a blade is the pointer, the notch on the
  frame's top face is the index: 5 turns in = 1 turn out.

## Verification (run by ./build.sh, printed by the tool)

- `WT=ok NM=0` on all 6 bodies (watertight, 0 non-manifold)
- static clearances (69 queries, all `CLEAR`): frame↔carrier **0.200** (blade ends in the frame
  bore), frame↔planets **0.278**, sun↔planets **0.277**, carrier↔sun **0.295** (shaft in the
  hub bore), carrier↔planets **0.279** (pin head in the planet's bore shoulder), planet↔planet
  **8.98**
- **kinematic check** (real conjugate motion, not just the rest pose): 6 carrier angles over one
  whole ring-tooth pitch (0.625 … 7.5°, so the sun sweeps 37.5° > one sun pitch) with
  `sun = 5ψ`, `carrier = ψ`, planet spin `−(Zs/Zp)·4ψ` relative + ψ; 9 clearances per pose:
  **54/54 CLEAR**, min 0.19 mm. No tooth collision anywhere in the cycle.
- **retention probes** (in-source; an empty intersection aborts the build): sun pushed down
  3 mm → caught by its knob cone in the hub bore; sun lifted 2 mm → caught by the carrier
  underside; planet pushed down 3 mm → caught by the pin head. All three intersect as required.
- exported STL: 17 712 tris, 0 non-manifold edges, min z = 0.00, 37.4 cm³; carrier is 1 shell

## How to print

- **0.4 mm nozzle, 0.2 mm layers**, 3–4 walls, 20–30 % infill, **supports OFF** (nothing needs
  them — see the Z stack), no brim. PLA or PETG.
- Print in the exported orientation (frame knurl + gear faces on the bed, knobs up). Do not
  rotate.
- Let it cool, then **twist the input knob** to shear the 6 breakaway tabs. The first movement
  is stiff; after the snap everything turns freely. If the blade ends have fused to the ring
  gear's tooth tops (the only 0.4 mm print gap left over solid), slice at 0.16 mm layers or
  95 % flow — that gap is the one place where over-extrusion can weld two parts.

## Deliberate approximations

- Hand-turned demo gearbox, not a torque transmission: no bearings, no thrust washers, 0.3 mm
  printed-polymer backlash, planets float 0.3 mm radially on their pins. Axial play: 0.8 mm
  sun/planets, 1.2 mm carrier (it rests on the ledge, so play is upward only).
- Teeth are involute flanks truncated to a flat tip (no tip rounding), no root fillet, no
  profile shift. Contact ratio ≈ 1.6, fine for a hand-driven demo.
- Breakaway tabs are sized by geometry, not by a measured break force; they are Ø0.9 × 1.0 mm
  columns at the blade corners so a fingertip twist snaps them in bending.
- Knurls are straight vertical flutes cut with cylinder booleans; knobs are single-piece with
  their shafts.
