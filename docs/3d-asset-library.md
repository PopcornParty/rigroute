# RigRoute 3D Asset Library

## Purpose

A bundled, browsable reference database for real products and generic room objects. It is designed to power product research, 3D inspection, setup inventory and room placement.

## Accuracy rules

- A product entry and its 3D model are separate records. A factual product page does not imply a model exists.
- Only label geometry `1:1 verified` after checking the exact manufacturer model/part number, all published dimensions, orientation and visible geometry.
- A generic or approximate model must be labelled `representative`, never passed off as the exact product.
- Unknown facts remain null/unknown. Do not infer dimensions from photographs.
- Keep a source URL and access date for each manufacturer fact.
- Record the model's source, licence and required attribution before bundling it.
- Partner variants (for example, different graphics-card coolers) need separate entries and separate models.

## Repository layout

- `data/asset-library.json` — searchable metadata and product facts.
- `assets/models/<category>/<id>.glb` — locally bundled 3D models.
- `assets/thumbnails/<id>.webp` — local preview images.
- `assets/licenses/<id>.txt` — licence and attribution record where required.

The metadata index should load first. GLB files and thumbnails should load only when an entry is opened, so the library remains responsive on phones. The service worker can cache models after they are viewed.

## Entry contract

Each entry has a stable ID, type, name, manufacturer/model identity, categories, factual fields, source references, tags and a model record.

The model record tracks:
- format and repository path
- thumbnail path
- geometry status
- accuracy level
- whether dimensions have been independently checked
- licence and attribution

Supported future formats should prioritise GLB/glTF. Do not embed binary model data as base64 in the main HTML or JSON.

## Current seed

The first entries are real products with manufacturer-linked facts. Their model status is deliberately `not-yet-added`; they are not represented as having 3D models until an exact, legally reusable model is obtained and verified.
