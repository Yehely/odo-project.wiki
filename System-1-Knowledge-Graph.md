# System 1 — Knowledge Graph

One of [three systems](Home) making up ODO. This one turns the ODO Excel dataset (~37,000 opioid receptor binding-affinity measurements) into a queryable knowledge graph — Compounds, Targets, Assays, Documents, Model Systems, and Signaling Pathways as a connected RDF graph instead of flat spreadsheet rows. It's the substrate the other two systems build on: [GNN models](System-2-GNN-Models) train on the relationships it encodes, and [Smart Retrieval](System-3-Smart-Retrieval) exists to keep growing it.

The project's original architecture sketch described this as a SQL database; the implementation in this repo uses RDF + GraphDB instead, which is what makes federated `owl:sameAs` links to ChEMBL/PubChem/UniProt/etc. and SPARQL pattern-matching queries possible without custom join logic.

Turns the Excel dataset into an RDF graph queryable via SPARQL, in three stages. Full technical detail lives in [`CLAUDE.md`](../blob/main/CLAUDE.md) and the scripts themselves; this page is the narrative walkthrough.

## Stage 1 — `kg/build_kg.py` (ETL: Excel → Turtle)

Reads `Final ODO Dataset_v2026-06-10.xlsx` (sheet `Full Dataset`, ~37k rows) and writes 7 thematic Turtle files to `kg/output/`:

| File | Contents |
|---|---|
| `compounds.ttl` | Chemical compounds + parent compounds |
| `proteins_targets.ttl` | Opioid receptors (Target) and GPCRs (Protein) |
| `model_systems.ttl` | CellLine, Tissue, Organism, ModelSystem |
| `signaling.ttl` | SignalingPathway nodes |
| `documents.ttl` | Publications (PubMed / DOI / ChEMBL) |
| `assays.ttl` | Assay, AssayFormat, BioassayType nodes |
| `activities.ttl` | One Activity node per row — the core measurement |

Two namespaces: `odo:` (`http://odo-project.org/ontology#`) for classes/properties, `odod:` (`http://odo-project.org/data#`) for data instances. Entities are deduplicated via a `seen` dict of sets, and each Activity gets a content-addressed URI (SHA-1 of compound+assay+target+endpoint+value+qualifier+pubmed_id) so URIs stay stable across re-runs of unchanged source data.

External databases (ChEMBL, PubChem, UniProt, InterPro, Cellosaurus, ...) are linked via `owl:sameAs`, validated against a URI regex before being added.

## Stage 2 — `kg/setup_graphdb.py` (repository creation + import)

Creates the `odo-kg` repository via GraphDB's REST API (Turtle config, `rdfsplus-optimized` ruleset), clears any stale data, then imports the 7 files in dependency order: compounds → proteins_targets → model_systems → signaling → documents → assays → activities. Runs 4 summary SPARQL queries after import to sanity-check the load.

## Stage 3 — `kg/validate_kg.py` (16 SPARQL validation checks)

Runs checks including: total triple count, entity counts per class, high-affinity binders (Ki < 1 nM), pharmacological roles per target, cell line coverage, `owl:sameAs` linked-data sampling, and integrity checks (e.g. activities with no compound).

## Ontology (`kg/odo_ontology.ttl`)

```
odo:Compound → odo:ParentCompound (subclass)
odo:Activity  links to Compound, Assay, Target, Document, SignalingPathway
odo:Assay     links to AssayFormat, BioassayType, ModelSystem, Target, Protein
odo:Target    → odo:encodedBy → odo:Protein
odo:ModelSystem links to CellLine, Tissue, Organism
```

Aligned with external ontologies via `owl:sameAs`: BAO, ChEBI, GO, BTO, CLO, NCIT, PRO, UO, UniProt, InterPro, ChEMBL, PubChem, Cellosaurus, DTO.

See [Setup Guide](Setup-Guide) for the full install-and-run walkthrough, including example SPARQL queries and a troubleshooting table.
