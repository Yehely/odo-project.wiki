# ODO Knowledge Graph

A knowledge graph and GNN prediction pipeline built from the ODO 2026 database — **~34,000 biological activity measurements** across **~12,906 chemical compounds** tested against opioid receptors (MOR, DOR, KOR, NOP). Built as a final project for a B.Sc. in Bioinformatics.

This wiki covers background and walkthroughs that complement the versioned technical docs in the repo's [`docs/`](../tree/main/docs) folder and the main [README](../blob/main/README.md).

## Pages

- **[Pipeline Overview](Pipeline-Overview)** — the 3-stage Excel → RDF → GraphDB knowledge-graph pipeline
- **[GNN Models](GNN-Models)** — the two GNN packages (bipartite vs. heterogeneous), how they differ, and results
- **[Literature Extraction](Literature-Extraction)** — the optional `literature/` module for pulling source papers behind the dataset, plus `chembl_extractor/`, a tool that auto-generates new database rows for a ChEMBL compound
- **[Setup Guide](Setup-Guide)** — step-by-step install and troubleshooting (Hebrew, with an English summary)

## Repository layout

```
odo-knowledge-graph/
├── build_kg.py / setup_graphdb.py / validate_kg.py / odo_ontology.ttl   # KG pipeline
├── gnn/                    # bipartite (2-node-type) GraphSAGE model
├── hetero_gnn/              # heterogeneous (5-node-type) model, attention-weighted pooling
├── literature/               # PMC full-text acquisition + cleaning
│   └── chembl_extractor/       # auto-generates ODO-schema rows from a ChEMBL compound ID
└── docs/                     # architecture specs + setup guide
```

## License

For academic use only. Data sourced from the ODO 2026 database.
