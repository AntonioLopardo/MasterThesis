# Experiments

One script per thesis section. Each script writes results to `results/<section>/<dataset>.json` and figures to `results/<section>/figs/`.

| Script | Thesis section | Reproduces |
|---|---|---|
| `4_2_fc_vs_hc_vs_ntc.py` | §4.2 | Tables 4.3, 4.4; Figs 4.2, 4.3 |
| `4_3_hc_init.py` | §4.3 | Table 4.5 |
| `4_4_penalties.py` | §4.4 | cluster-size penalty results |
| `4_5_replication.py` | §4.5 | RNG replication results |
| `4_6_gd_training.py` | §4.6 | gradient descent + Adam comparison |
| `4_7_update_freq.py` | §4.7 | centroid update frequency sweep |

Run order: 4.2 → 4.3 → 4.4 → 4.5 → 4.6 → 4.7. Phase 1 of the rebuild needs only 4.2.
