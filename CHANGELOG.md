# Changelog

The library's own version follows the `library.lock` of [3DGeo-Tiles](https://github.com/MatthewDWilson/3DGeo-Tiles). Each model will gain its own version under ADR 0149. The history before 1.38.0 is in 3DGeo-Tiles' `packages/core/src/three_dgeo_tiles/vegetation/library/CHANGELOG.md`.

## [1.38.0] — 2026-12-29

- **First release here: an early release of the library as one zip,** `3dgeo-flora-trees-1.38.0.zip`. It matches 3DGeo-Tiles 0.245.0 (library 1.38.0), and it holds:
  - the 265 exported tree models (`models/`: each model's `.json` and its `.bin` parts, 2,148 parts). 264 are from EZ-Tree, and one, the jacaranda, is simplified from Poly Haven's `jacaranda_tree` (Rico Cilliers, CC0);
  - the 309 leaf, bark and blossom cards with their `textures.json` (`textures/`);
  - `ATTRIBUTION.md`, `attribution.json`, `README.md` and `SHA256SUMS`.
- **Check:** with these two folders, the 3DGeo-Tiles library build on 1.38.0 (commit f4b2b96b) gives 0 errors against its lock.
- **Not in the zip:** the 127 models made in code (palms, grasses, shrubs and others) are built by 3DGeo-Tiles itself.
