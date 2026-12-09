# Seamer 2 viewer

Data for https://seamer2.myminiapp.dev/, served through jsDelivr. `model.dat` is the gzipped, quantized mesh; `scene.json` holds the assemblies, placements and part specs.

Baked from `seamer_bonder_v5.sc` (saved 2026-11-24) with SolidCraft 0.59.0: `solidcraft-cli run --in in.sc --out model.obj --allow-errors --chord 0.1`, then the same parse / instance / pack steps as the v3 viewer (`bake/v5/pack_v5.py`). Specs come from `v5/ledger.json`; `bake/v5/specmatch.py` matches parts whose model names differ from their ledger line.
