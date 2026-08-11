# ODO: A Platform to Advance Safe Opioid Drug Development

**The problem:** opioid drug development is held back by fragmented, non-integrative data — pharmacological, chemical, and biological information about opioid receptor ligands sits scattered across ChEMBL, PubMed, UniProt, and dozens of individual papers, with no unified way to query across all of it. Safer analgesics (e.g. biased agonists that separate pain relief from the side-effect/addiction pathway) require being able to ask cross-source questions the underlying data was never structured to answer.

**The response — the Opioid Drug Ontology (ODO) — is not one system but three, each addressing a different part of the problem:**

| # | System | What it does | In this repo |
|---|---|---|---|
| 1 | **[Knowledge Graph](System-1-Knowledge-Graph)** | Structures ~37,000 opioid receptor binding-affinity measurements (Compounds, Targets, Assays, Documents, Model Systems, Signaling Pathways) into a queryable RDF graph | `kg/` |
| 2 | **[GNN Models](System-2-GNN-Models)** | Predicts binding affinity via link prediction over the graph — evolved from a 2-node-type bipartite model to a 5-node-type heterogeneous model with learned attention | `gnn/`, `hetero_gnn/` |
| 3 | **[Smart Retrieval](System-3-Smart-Retrieval)** | Expands the ODO dataset itself — pulling structured rows and full-text evidence out of the literature via NLP/LLM extraction, evolved through several extraction strategies | `smart_retrieval/` |

Built as a final project for a B.Sc. in Bioinformatics by Moshe Yehely Israel & Shahar Goldschmidt (supervisor: Dr. Alon Bartal; consultant: Dr. Kathleen Jagodnik). Research framing per the project's presentation deck: *"The Opioid Ontology (ODO): A Platform to Advance Safe Opioid Drug Development."*

## Why three separate systems

They solve different problems and run independently — you don't need GraphDB running to train a GNN, and you don't need either running to pull papers:

1. **Knowledge Graph** is the substrate — everything else either reads from it (GNN) or writes into it (Smart Retrieval).
2. **GNN Models** answer "what would we predict for a compound/target pair we haven't tested?" — link prediction over the graph structure.
3. **Smart Retrieval** answers "how do we grow the dataset itself?" — since the ODO dataset didn't arrive complete; it's built up by mining PubMed/PMC/ChEMBL, and that mining approach itself went through several iterations (see [System 3](System-3-Smart-Retrieval) for why plain NLP wasn't good enough and what replaced it).

## Research objectives

- **Main objective:** expand the ODO dataset via LLM/API-based extraction and build a Knowledge Graph + GNN for link prediction.
- **Hypothesis 1:** a unified KG will outperform single data sources at detecting latent biomedical associations (evaluated via time-split validation).
- **Hypothesis 2:** unsupervised clustering of KG/GNN embeddings will reveal novel opioid sub-classes with shared pharmacological profiles (listed as future work — see [System 2](System-2-GNN-Models)).

## Pages

- **[System 1 — Knowledge Graph](System-1-Knowledge-Graph)** — the Excel → RDF → GraphDB pipeline and ontology
- **[System 2 — GNN Models](System-2-GNN-Models)** — bipartite vs. heterogeneous+attention link-prediction models, with results
- **[System 3 — Smart Retrieval](System-3-Smart-Retrieval)** — literature acquisition and the three extraction strategies (NLP → API → LLM)
- **[Setup Guide](Setup-Guide)** — install and run every part of the project, in English

## Repository layout

```
odo-project/
├── kg/                      # System 1: build_kg.py / setup_graphdb.py / validate_kg.py / odo_ontology.ttl
├── gnn/                     # System 2a: bipartite (2-node-type) GraphSAGE model
├── hetero_gnn/              # System 2b: heterogeneous (5-node-type) model, attention-weighted pooling
├── smart_retrieval/              # System 3: paper acquisition + two extraction tools
│   ├── chembl_extractor/       # API + trained-ML based row generator
│   └── llama_extractor/        # LLM-based experiment extraction directly from paper text
└── docs/                    # Architecture specs + setup guide
```

## License

For academic use only. Data sourced from the ODO 2026 database.
