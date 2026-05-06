# Reproduction code

Reproduction of the experiments in `manuscript.pdf` ("Recommendations for Building IVF Indexes in Billion-scale ANNS Systems", ETH MSc Thesis #434, April 2023). Original code was lost; this rebuild starts from the manuscript.

## Layout

- `data/` — dataset loaders (Sift1M, Deep1M, GloVe1M, Sbert10M-rebuild) and exact-NN ground-truth helpers
- `clustering/` — No-Train Clustering (NTC), Flat k-means via FAISS, Hierarchical k-means (Algorithm 2 of the thesis), cluster-size penalties, RNG replication
- `eval/` — recall@10 vs mean-vectors-scanned metric and plotting helpers
- `experiments/` — one script per thesis section (4.2, 4.3, 4.4, 4.5, 4.6, 4.7)
- `notebooks/` — figure reproduction (Figs 4.2, 4.3 etc.)

## Setup

```bash
pip install -r requirements.txt
```

## Running

Each script under `experiments/` is self-contained. From `code/`:

```bash
python experiments/4_2_fc_vs_hc_vs_ntc.py --dataset sift1m
```

## Reproduction phases

1. **Phase 0** (scaffolding) — done when this README exists and loaders return tensors of the right shape.
2. **Phase 1** (§4.2): Tables 4.3/4.4 and Fig 4.3 — FC vs HC vs NTC at 1M scale on 4 datasets.
3. **Phase 2** (§4.3): Table 4.5 — HC initialization vs random init for FC at 5/10/50 iterations.
4. **Phase 3** (§4.4–4.7): cluster size penalties, replication, GD training, centroid update frequency.
5. **Phase 4** (optional): scale §4.2 to Deep1B / Sift1B on vast.ai.

## Status

Phase 0 — scaffolding only. No experiments run yet.
