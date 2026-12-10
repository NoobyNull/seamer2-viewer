# Seamer 2 viewer

Page and data for https://seamer2.myminiapp.dev/. The page reads `model.dat`, `scene.json`, `sheets/` and `kits/` from the newest commit on `main` through jsDelivr, so a merge updates the model and the drawings. Changes to `index.html` also need a publish to My Mini App.

- `model.dat`: gzipped, quantized mesh. `scene.json`: assemblies, placements and part specs.
- `sheets/`: shop book, complete drawing set, and one PDF per made part, named by part number.
- `kits/`: STEP files for the parts that change with the dome size.

Baked from `seamer_bonder_v5c.sc` (4 m anvil kit) with SolidCraft 0.59.0 by `seamer-cad/web/update_v5c.sh` (`--chord 0.1`, then parse / instance / `bake/v5c/pack_v5c.py`). Parts are named by drawing number.

## Scene keys used by the page

- `specs[name]`: `s` size, `m` material, `k` make or bought, `d` drawing PDF.
- `protos[i].t`: clear part (polycarbonate guards), drawn see-through.
- `anim`: `head` lists the bodies that lift. `level` is the full lift in inches: the head rises level, so the page shows one slider. `grid` and `v` give turn (radians), X and Z shift (mm) for each pair of infeed and outfeed lift; `seq` is the Play cycle as [seconds, infeed, outfeed].

Page links can open at a pose: `#lift=1.75,1.75`, `#t=2`, `#view=-1,0,0`. The front (infeed) is -X, the operator side +Y.
