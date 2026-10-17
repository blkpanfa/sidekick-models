# sidekick-models

Converted machine-learning models that **Sidekick** (the Premiere Pro panel) downloads on first use. Each model here is an
export (CoreML for the Mac, ONNX for Windows) of a model its authors published under an open licence; the weights are theirs,
the conversion is ours. Nothing is downloaded silently: Sidekick shows a card first (what it is, its size, its source, its
licence) and installs only when you press Install. Every file is pinned by size and SHA-256 in the panel's catalogue
(`helper/download_pins.json`), and a file that does not match is deleted.

| Release | Model | For | Source | Licence |
|---|---|---|---|---|
| `gma-sintel-coreml-v1` | GMA (gma-sintel, 960×544, 12 iterations) as a CoreML ML program | Mesh Warp's tracker, Tracking size › Best (the DIS + GMA hybrid), macOS | https://github.com/zacjiang/GMA | WTFPL |

`models.json` lists the same with sizes and checksums, for the catalogue.

Credits: GMA — Shihao Jiang, Dylan Campbell, Yao Lu, Hongdong Li, Richard Hartley, *Learning to Estimate Hidden Motions with
Global Motion Aggregation* (ICCV 2021). Sidekick's own code is not in this repository.
