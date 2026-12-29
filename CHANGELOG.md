# Changelog

The library's own version follows the `library.lock` of [3DGeo-Tiles](https://github.com/MatthewDWilson/3DGeo-Tiles). Each model will gain its own version under ADR 0149. The history before 1.38.0 is in 3DGeo-Tiles' `packages/core/src/three_dgeo_tiles/vegetation/library/CHANGELOG.md`.

## [1.42.0] — 2026-12-30

- **Early release refreshed to library 1.42.0,** `3dgeo-flora-trees-1.42.0.zip` (241.0 MB). It matches 3DGeo-Tiles 0.260.0 (library 1.42.0, commit b817bba2), and it holds:
  - 289 exported tree models (2,344 `.bin` parts): 288 from EZ-Tree and the jacaranda from Poly Haven (CC0). Since 1.38.0 it adds batch D (persimmon, Norfolk Island hibiscus, ipê, paper mulberry, *Angophora*, Chinese toon), batch E (oriental arborvitae, incense cedar, katsura, Kentucky coffeetree, Russian olive, Japanese cedar) and fuller crowns for batch A;
  - 335 leaf, bark, blossom and fruit cards, every one credited.
- **Fixed:** `ATTRIBUTION.md` inside the zip now credits the jacaranda to Poly Haven.
- **Check:** every file passes `SHA256SUMS`, and the 3DGeo-Tiles library build on the zip's two folders gives "trees 1.42.0: 853 files, 0 errors". Packing again gives the same zip hash.
- **Not in the zip:** the 127 models made in code, as before.

## [1.38.0] — 2026-12-29

- **First release here: an early release of the library as one zip,** `3dgeo-flora-trees-1.38.0.zip`. It matches 3DGeo-Tiles 0.245.0 (library 1.38.0), and it holds:
  - the 265 exported tree models (`models/`: each model's `.json` and its `.bin` parts, 2,148 parts). 264 are from EZ-Tree, and one, the jacaranda, is simplified from Poly Haven's `jacaranda_tree` (Rico Cilliers, CC0);
  - the 309 leaf, bark and blossom cards with their `textures.json` (`textures/`);
  - `ATTRIBUTION.md`, `attribution.json`, `README.md` and `SHA256SUMS`.
- **Check:** with these two folders, the 3DGeo-Tiles library build on 1.38.0 (commit f4b2b96b) gives 0 errors against its lock.
- **Not in the zip:** the 127 models made in code (palms, grasses, shrubs and others) are built by 3DGeo-Tiles itself.
