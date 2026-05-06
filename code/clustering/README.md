# Clustering procedures

Three core procedures, plus ablations.

## Core

- `ntc.py` — No-Train Clustering. Sample k uniform points from the dataset, use as centroids, no further updates.
- `flat.py` — Flat k-means via FAISS (`faiss.Kmeans` or `IndexIVFFlat.train`). Lloyd's algorithm. Configurable iteration count.
- `hierarchical.py` — Hierarchical k-means with dynamic K (Algorithm 2 of the thesis). Recursively partition until cluster size drops below threshold `t`. Default: `t=100`, branching `k=32` (k=256 for Sbert10M).

## Ablations (Phase 3)

- `penalties.py` — cluster-size penalty in the FC objective (§4.4).
- `replication.py` — RNG-style replication of border points across multiple posting lists (§4.5).
- `gd_training.py` — gradient descent + Adam alternative to Lloyd's (§4.6).

## To do

- Implement `hierarchical.py` first — it's the only piece without a stock library.
- The flat path is a thin wrapper; `IndexIVFFlat.train()` does Lloyd's internally.
