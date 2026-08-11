# GNN Models — Bipartite vs. Heterogeneous

Two independent GNN packages predict binding affinity (pChEMBL / pKi) from the ODO dataset. They use different graphs, different models, and different training loops — not interchangeable, and not meant to be compared apples-to-apples, but complementary approaches built at different stages of the project.

## `gnn/` — Bipartite GraphSAGE (the earlier model)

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

## `hetero_gnn/` — Heterogeneous GNN (the newer model)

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
