# Object Atlas

A standalone reference encyclopedia for real-world products and objects, built around factual entries, source links and verified interactive 3D models.

## Product direction
- Browse and search a structured catalogue of real-world objects.
- Inspect factual specifications, dimensions, manufacturer details and source references.
- Open accurate 3D models when available; rotate and inspect them.
- Clearly distinguish verified 1:1 models from representative geometry.
- No room planner, setup inventory, upgrade planner or product-placement workflow.

## Data
- `data/asset-library.json` contains the searchable metadata index.
- `assets/models/<category>/<id>.glb` stores bundled 3D models.
- `assets/thumbnails/<id>.webp` stores preview images.
- `docs/3d-asset-library.md` defines accuracy, provenance and model licensing rules.

## Accuracy policy
Never call a model 1:1 unless the exact product variant and its dimensions/geometry have been verified. Keep manufacturer facts source-linked. Unknown facts stay unknown. Record the model's licence and attribution before bundling it.

## Deployment
GitHub Pages deploys the static app, data and local asset folders from `main`. The interface includes light/dark/system themes, saved display preferences, category and subcategory navigation, and an interactive glTF viewer with orbit, zoom, reset and fullscreen controls. Three original procedural reference models are bundled for the starter entries. They are explicitly labelled representative, not 1:1 manufacturer geometry. The taxonomy currently spans 12 top-level categories and 111 subcategories; the product catalogue itself is still a small seed and must grow with sourced entries.
