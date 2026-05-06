# Evaluation

## Metric

The thesis avoids hardware-dependent latency. Instead it reports **mean number of vectors scanned per query** to reach a target recall@10. Implementation:

1. For each query, sweep `nprobe` (number of posting lists scanned) over a range.
2. At each `nprobe`, record (a) recall@10 against exact-NN ground truth, (b) mean #vectors scanned across the query set.
3. Output a recall-vs-vectors-scanned curve.

## Files (to do)

- `recall_at_k.py` — given an IVF index + query set + ground truth, return the recall/scanned-vectors curve.
- `cluster_size_distribution.py` — sorted-percentile plot of cluster sizes (for Fig 4.2).
- `plotting.py` — matplotlib helpers matching the thesis figures.
