# Datasets

| Dataset | Dim | Train pts | Source | Notes |
|---|---|---|---|---|
| Sift1M | 128 | 1M | http://corpus-texmex.irisa.fr/ | Standard ANN benchmark |
| Deep1M | 96 | 1M | https://big-ann-benchmarks.com/ | Subset of Deep1B |
| GloVe1M | 100 | 1.18M | https://nlp.stanford.edu/projects/glove/ | 100-d, angular distance |
| Sbert10M | 384 | 10M | rebuild from C4 + all-MiniLM-L6-v2 | Original lost; rebuild approximates |
| Sift1B | 128 | 1B | http://corpus-texmex.irisa.fr/ | Phase 4 only |
| Deep1B | 96 | 1B | https://big-ann-benchmarks.com/ | Phase 4 only |

## To do

- `loaders.py` — `load_sift1m()`, `load_deep1m()`, `load_glove1m()`, `load_sbert10m()`
- `ground_truth.py` — exact NN via `faiss.IndexFlatL2`, cache to disk
