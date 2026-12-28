# 3DGeo-Flora

The tree and plant model library of [3DGeo-Tiles](https://github.com/MatthewDWilson/3DGeo-Tiles), which builds 3D Tiles city and landscape models from open data.

The library holds:
- **Detailed tree models** for about 300 genera and species, most exported from [EZ-Tree](https://github.com/dgreenheck/ez-tree) with settings sourced from floras and street-tree guides.
- **Leaf, bark and blossom cards** cut out from herbarium sheets and photographs, each with its source credited.
- **Small plants** (grasses, shrubs and ground cover), made in code in 3DGeo-Tiles.

## Where the files are

- **Git holds text only.** That means the licences, the credits, the changelog and, as the work below lands, the catalogue and each model's settings.
- **Model files are release assets,** never committed.
  - **Now:** each release has one zip of the exported models and textures, with its sha256.
  - **Planned:** one archive per model and model version, and one per texture, named by its hash ([3DGeo-Tiles ADR 0149](https://github.com/MatthewDWilson/3DGeo-Tiles/blob/main/docs/decisions/0149-flora-library-and-model-provenance.md)).
- **Version 1.0** will also be archived on Zenodo.

## How 3DGeo-Tiles uses it

**Today, with the early release:**
1. Download the zip and check it against its `.sha256`.
2. Unzip it.
3. Point the build's instancing options at the two folders it holds: `models_dir` at `models/` and `textures_dir` at `textures/`.

The library version in the zip must match the `library.lock` of the 3DGeo-Tiles version you build with.

**Planned (ADR 0149):**
- 3DGeo-Tiles pins a library release in a lock file, and `acquire` fetches only the models a build needs, checking each file's sha256.
- Every tree in a product records its model's version and digest, and the product's credits list every model and texture used.

## Licences

| What | Licence |
|---|---|
| Code and scripts | [AGPL-3.0-or-later](LICENSES/AGPL-3.0-or-later.txt) |
| Models, adapted textures and the catalogue | [CC BY 4.0](LICENSES/CC-BY-4.0.txt): credit "3DGeo-Flora contributors" and link this repository |
| EZ-Tree, which generated 264 of the 265 exported models | [MIT](LICENSES/MIT.txt). Its notice must be kept with the models. |
| The jacaranda, simplified from Poly Haven's `jacaranda_tree` by Rico Cilliers | CC0 |

Every texture is adapted from a source under CC0, CC BY or public domain, and each keeps its own credit and licence ([ATTRIBUTION.md](ATTRIBUTION.md), also inside each release). Nothing in the library is share-alike or non-commercial. [REUSE.toml](REUSE.toml) maps the files to their licences.

## Contributing

New trees and plants are made in 3DGeo-Tiles first. See [docs/EXTENDING.md](https://github.com/MatthewDWilson/3DGeo-Tiles/blob/main/docs/EXTENDING.md) there.
