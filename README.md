# Seamer 2 viewer

Data for https://seamer2.myminiapp.dev/, served through jsDelivr. `model.dat` is the gzipped, quantized mesh; `scene.json` holds the assemblies, placements and part specs.

Baked from `seamer_bonder_v5.sc` (saved 2026-11-24) with SolidCraft 0.59.0: `solidcraft-cli run --in in.sc --out model.obj --allow-errors --chord 0.1`, then the same parse / instance / pack steps as the v3 viewer (`bake/v5/pack_v5.py`). Specs come from `v5/ledger.json`; `bake/v5/specmatch.py` matches parts whose model names differ from their ledger line.

## Head lift animation

`scene.json` key `anim` drives the Infeed lift, Outfeed lift and Play controls:

- `head`: the 151 bodies that lift with the head. They turn about Y and move in X and Z as one rigid unit.
- `acts`: the two actuator housings. Each turns about its tower pin (`p`, in mm).
- `grid` and `v`: the head's turn (radians), X and Z shift (mm) and the two actuator angles, at every pair of `head_open` and `head_open_out` on a 0 to 1.6 in grid (5 x 5, infeed-major). The page interpolates between grid points bilinearly.
- `seq`: the lift cycle as [seconds, infeed in, outfeed in] steps. It opens the infeed end, then the outfeed end (each with the controller's small lift of the other end), then lifts level.

The values come from SolidCraft 0.59 evaluated at each grid point. The same values drive the Mitcad model `seamer-cad/mitcad/seamer_v5_mitcad.mitcad`: a planar joint on the head, a revolute joint on each actuator and the motion study "Lift cycle". Its poses match SolidCraft to 0.01 mm. Page links can open at a pose: `#lift=1.6,0.15`, `#t=9.5`, `#view=0,-1,0`.
