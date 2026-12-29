# Object Atlas — 3D reference library

## Purpose

A browsable encyclopedia of real-world products and objects. Each entry combines source-linked facts with an independently tracked 3D model record. This is a reference and inspection product, not a room planner, inventory manager or setup builder.

## Accuracy rules

- A product entry and its 3D model are separate records. A factual product page does not imply a model exists.
- Only label geometry `1:1 verified` after checking the exact manufacturer model/part number, all published dimensions, orientation and visible geometry.
- A generic or approximate model must be labelled `representative`, never passed off as the exact product.
- Unknown facts remain null/unknown. Do not infer dimensions from photographs.
- Keep a source URL and access date for each manufacturer fact.
- Record the model's source, licence and required attribution before bundling it.
- Product variants need separate entries and separate models when their geometry differs.

## Repository layout

- `data/asset-library.json` — searchable metadata and product facts.
- `assets/models/<category>/<id>.glb` — locally bundled 3D models.
- `assets/thumbnails/<id>.webp` — local preview images.
- `assets/licenses/<id>.txt` — licence and attribution record where required.

The metadata index should load first. GLB files and thumbnails should load only when an entry is opened, so the library remains responsive on phones. The service worker can cache models after they are viewed.

## Entry contract

Each entry has a stable ID, type, name, manufacturer/model identity, categories, factual fields, source references, tags and a model record.

The model record tracks format, repository path, thumbnail path, geometry status, accuracy level, whether dimensions have been independently checked, licence and attribution.

Supported model formats should prioritise GLB/glTF. Do not embed binary model data as base64 in the main HTML or JSON.

## Current seed

The starter entries are real products with manufacturer-linked facts. Three original procedural glTF reference models are bundled. They are labelled `representative`, not `1:1`, because they are simplified reference geometry rather than manufacturer CAD. Exact geometry remains a separate future verification task.


## Current catalogue taxonomy

The starter taxonomy contains 12 top-level categories and 111 subcategories spanning technology, transport, home, tools, science, architecture, sport, fashion, arts, food, infrastructure and materials. This is a navigation framework, not a claim that every subcategory already has populated product entries. Grow the entry database only with source-linked, identifiable objects.
