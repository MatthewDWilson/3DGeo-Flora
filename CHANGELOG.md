# Changelog

The library's own version follows the `library.lock` of [3DGeo-Tiles](https://github.com/MatthewDWilson/3DGeo-Tiles). Each model will gain its own version under ADR 0149. The history before 1.38.0 is in 3DGeo-Tiles' `packages/core/src/three_dgeo_tiles/vegetation/library/CHANGELOG.md`.

## [1.49.0] — 2026-12-31

- **New: ten plants of gardens and streets** (flora): agapanthus, azalea, bird of paradise, camellia, croton, ixora, lantana, rosemary, sago cycad and snake plant, most with a low version, each with its names.
- **Release:** matches 3DGeo-Tiles 0.291.0 (library 1.49.0, commit 0c874580). 469 models and 517 textures. Only the 43 new files are uploaded here; the rest keep their addresses in v1.48.0 (489) and v1.45.0 (457).
- **Check:** downloaded back, every file's sha256 matches the lock, and `library_release.py --check` gives 0 errors. Lock sha256 `3943f8ac1eb1ad56bbc3ccfc605b7e672cd68bf3203c401aa945d1d6a2e6038a`.

## [1.48.0] — 2026-12-31

- **Plant names in every model** (owner, 31 December): the scientific name, common names by language (English for all; te reo Māori for New Zealand plants; Hawaiian for ʻōhiʻa) and a Wikipedia link where one exists, in each zip's `LICENCE.txt` and in `library-lock.json`. The catalogue records the source of each name: GBIF Backbone (CC BY 4.0), Wikidata (CC0), Flora of New Zealand (CC BY 3.0 NZ) and Cheeseman 1906 (public domain). Tree names: m12; plant names and te reo Māori: flora.
- **New since 1.45.0:** 13 desert plants, nine forest-floor plants and the bracken stalk fix. The organ pipe cactus, yucca and cholla keep their shape at mid range. Desert plants are corrected against open sources.
- **Release:** matches 3DGeo-Tiles 0.290.1 (library 1.48.0, commit 063a435d). 453 models and 493 textures. Only the 492 new or changed files are uploaded here; the other 457 keep their addresses in v1.45.0.
- **Check:** downloaded back, every file's sha256 matches the lock, and `library_release.py --check` gives 0 errors. Lock sha256 `18dcf79ff3bbcfd65cdae3c9583b50532402fe97b19a3c332f178c729eac299e`.

## [1.45.0] — 2026-12-30

- **First per-model release** (ADR 0149): 880 files, 252.8 MB. It matches 3DGeo-Tiles 0.269.0 (library 1.45.0, commit 35b6d028), and it holds:
  - 425 models, one zip each (`<model>-<version>.zip`, with a `LICENCE.txt`), all at version 1.0.0. The models made in code are packed too, so the release holds the whole library;
  - 450 textures, each named by its sha256;
  - `library-lock.json` (every file's address and sha256, and each model's version, digest, licence and credit), the catalogue files and `ATTRIBUTION.md`.
- **New since 1.42.0:**
  - each model's own version and credit;
  - each texture's source title, and its credit as the source words it;
  - kānuka, young kānuka and mānuka;
  - the wetland plants raupō, kuawa, pūrei, wīwī and oioi.
- **Check:** downloaded back, every file's sha256 matches the lock, and `library_release.py --check` gives 0 errors. Lock sha256 `11070ad6bc74c1798de070c098c2a10aa714c6a85c59cdb6606b78cb6391885c`.
- **Builds still use the 1.42.0 zip** until 3DGeo-Tiles fetches from the lock.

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
