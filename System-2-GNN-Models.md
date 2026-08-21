# System 2 — GNN Models

One of [three systems](Home) making up ODO. This one answers the link-prediction question: given the graph [System 1](System-1-Knowledge-Graph) builds, what binding affinity would we predict for a compound/target pair? Two independent GNN packages exist here, representing successive stages of the project rather than interchangeable options — they use different graphs, different models, and different training loops.

**The arc:** start simple (bipartite Compound↔Target, GraphSAGE, mean-aggregated neighbors) to establish that the graph carries real predictive signal at all → scale up to the full 5-node-type graph shape to capture experimental context (which assay, which model system, which paper) that the bipartite flattening throws away → replace static mean-aggregation with learned attention, so the model weighs a high-confidence assay's contribution differently from a noisy one instead of averaging them equally.

## `gnn/` — Bipartite GraphSAGE (stage 1: does the graph carry signal?)

Full spec: [`docs/ARCHITECTURE_SKILLS.md`](../blob/main/docs/ARCHITECTURE_SKILLS.md).

The knowledge graph is flattened into a **2-node-type bipartite graph**: `Compound` ↔ `Target`, connected by an edge per bioassay experiment.

- **Compound node** (2,060-dim): 2,048-bit Morgan ECFP4 fingerprint + 10 ADMET properties (Z-score scaled) + 2 clinical/labeling dims.
- **Target node** (45-dim): 13 one-hot static dims (type, species) + 32-dim learned embedding, updated during training.
- **Edge features** (16-dim): measurement type, comparison operator, experimental setting — all one-hot.
- Encoders: `Linear → BatchNorm → ReLU → Dropout(0.4)` into a shared 256-dim space.
- 2-hop bipartite message passing (`HeteroConv` + `SAGEConv`).
- Edge MLP head: 528 → 256 → 128 → 1 (pChEMBL regression).
- **Asymmetric MSE loss** (α=3 penalty for under-predicting high-affinity binders, pChEMBL ≥ 7) — the model is deliberately biased against missing potent compounds.

### Results

| Model | Split | FP bits | RMSE | R² | Notes |
|---|---|---|---|---|---|
| Paper model | temporal | 2048 | 1.26 | 0.19 | As per report |
| Compound-random | compound_random | 2048 | 0.93 | **0.55** | Most honest — no compound leaks between train/test |
| Fine-tuned | temporal | 512 | 1.26 | 0.19 | No improvement over paper model |
| Ensemble (5×) | temporal | 2048 | 1.23 | **0.22** | Best temporal-split result |
| Edge-random | random | 2048 | 0.83 | 0.65 | ⚠️ inflated — same compound can appear in both train and test |

The **compound-random split** is the model's most honest read on generalization to genuinely novel chemistry, since it guarantees no test compound was seen during training. The temporal split (train on pre-2015 data, test on 2016+) is closer to a real prospective-screening scenario, but scores lower — a signal that the model leans partly on compound-level pattern memorization rather than pure structure-activity generalization.

## `hetero_gnn/` — Heterogeneous GNN (stages 2 & 3: full graph shape, then attention)

Full spec: [`docs/HETEROGENEOUS_GNN_ARCHITECTURE.md`](../blob/main/docs/HETEROGENEOUS_GNN_ARCHITECTURE.md). Implementation rationale: [`hetero_gnn/README.md`](../blob/main/hetero_gnn/README.md).

Keeps the graph closer to the actual knowledge-graph shape instead of flattening to bipartite — **5 node types**: Compound, Target, Assay, Model System, Document. Assay is the hub: it connects to Document/ModelSystem/Target on one side, and both Compound and Target read enriched Assay context on the other.

- Per-node-type encoders into a shared 256-dim latent space (`Linear → BatchNorm → ReLU → Dropout(0.4)`).
- **2-hop hub-and-spoke message passing**, capped to avoid oversmoothing across 5 node types:
  - Hop 1: Document/ModelSystem/Target → Assay
  - Hop 2: Assay → Compound, Assay → Target (symmetric, separate weight matrices)
- **Attention-weighted pooling** at both hops (not a plain mean) — a small `Linear → Tanh → Linear` scoring head per hop, softmax-normalized per destination node, so the model learns to weight some neighbors (e.g. a high-quality assay) more than others rather than treating every neighbor equally.
- Edge MLP head: ~530 → 256 → 128 → 1 (pKi regression, no final activation).
- **Combined loss**: exact-MSE + censored-hinge, so `<`/`>`-qualified measurements (censored data) contribute a directional penalty instead of being dropped or treated as exact.
- Hyperparameter search via Optuna (TPE sampler + median pruner) over Assay/ModelSystem/Document embedding dimensions.

The attention-pooling mechanism was added after the model's initial version, which used plain mean-aggregation at both hops — replaced because a straight average treats a neighbor with one noisy low-quality assay the same as one with many high-confidence measurements. Dropout was tuned empirically from an initial 0.3 to 0.4.

**Both variants stay reproducible.** Rather than the mean-pooling version being lost when attention replaced it, `hetero_gnn/model.py` implements both behind a `pooling_mode` switch (`config.POOLING_MODE`, or `--pooling-mode {attention,mean}` on `run_train.py`/`search_hparams.py`) — `attention` is the current default, `mean` reproduces the earlier reported baseline. This matters because the project's presentation deck reports two separate result sets for the heterogeneous model (baseline, then post-attention); with the switch, both are still runnable from this one codebase instead of needing two duplicated implementations.

## Reading the results: baseline reality

None of these models are near production-ready accuracy, and that's an expected, informative result at this stage rather than a failure: on a complex, noisy biological dataset, the encouraging signal is that both models clearly outperform random guessing and the compound-random split's R² (0.55) shows the graph structure carries real, learnable structure-activity signal — not that the numbers are publication-ready for a screening tool yet.

## Future directions

- **Scaffold split** — partition compounds by chemical scaffold instead of by time or at random, for a stricter test of generalization to genuinely novel chemotypes (harder than compound-random, which can still share scaffolds between train/test).
- **Embedding clustering** — extract the GNN's 256-dim latent compound embeddings and apply unsupervised clustering (UMAP, DBSCAN) to look for novel opioid sub-classes with shared pharmacological profiles — this is Hypothesis 2 from [the project's research objectives](Home#research-objectives), not yet implemented in this repo.
