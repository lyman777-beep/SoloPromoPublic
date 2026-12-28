# SoloPromoPublic

Public GitHub Pages mirror for the SoloPromo catalog used by SoloLab apps.

- `catalog.json` — remote catalog fetched by SoloLab apps
- `icons/` — app icons referenced by the catalog
- `.nojekyll` — tells GitHub Pages to serve the files as-is

**Generated files — do not edit here.** The single source of truth is
`catalog.json` + `icons/` in the private `lyman777-beep/SoloPromo` repository.
Edit there, run `python3 scripts/sync_catalog.py`, then commit and push both repos.

- Pages URL: https://lyman777-beep.github.io/SoloPromoPublic/
- Catalog URL: https://lyman777-beep.github.io/SoloPromoPublic/catalog.json
