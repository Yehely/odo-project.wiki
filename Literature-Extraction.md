# Literature Extraction

`literature/` fetches and cleans the full-text source papers behind the ODO dataset's `pubmed_id` column — raw material for LLM-assisted extraction or validation of assay data against the papers that originally reported it. It's a standalone preprocessing utility, not part of the KG or GNN pipelines.

Full usage: [`literature/README.md`](../blob/main/literature/README.md).

## Why

The ODO dataset records binding-affinity measurements (Ki, IC50, EC50, ...) extracted from published papers, keyed by `pubmed_id`. Having the actual source text on hand — not just the extracted numeric fields — makes it possible to spot-check or LLM-assist extraction quality, catch transcription errors, or pull additional context (e.g. assay conditions) that didn't make it into the structured columns.

## How it works

1. **`GetFiles.py`** — reads every unique `pubmed_id` from the dataset, looks up each one's linked PMC full-text record via `Bio.Entrez` (NCBI's E-utilities), and downloads the full-text XML to `literature/Full_Text_Articles/{pmid}.xml`. Rate-limited to NCBI's ~3 requests/second policy. Not every PubMed ID has a linked PMC full-text record — those are skipped with a `"No PMC link"` message.
2. **`CleanFiles.py`** — parses each downloaded XML with BeautifulSoup, strips reference lists/tables/figures (noise), extracts the abstract and body paragraph text, and writes plain text to `literature/Cleaned_Text_Articles/{pmid}.txt`.

```bash
export ENTREZ_EMAIL="you@example.com"   # required by NCBI's usage policy
conda run -n odo python3 literature/GetFiles.py
conda run -n odo python3 literature/CleanFiles.py
```

## Output isn't checked in

At the time this module was ported in, the corpus was 930+ papers (~127MB of XML + cleaned text combined) — far too large and too easily regenerated to belong in git history. Both output directories are gitignored; re-running the two scripts against the current dataset reproduces them from scratch.

## `chembl_extractor/` — automatic ChEMBL row generation

A second, separate tool lives at `literature/chembl_extractor/`: given a ChEMBL compound ID or SMILES, it combines **6 external sources** (ChEMBL, PubChem, UniProt, InterPro, OLS4/BTO, PubMed) with two trained ML models (an NLP assay-format classifier, QikProp-style property predictors) to auto-generate a fully-populated 131-column row matching the ODO schema — i.e. it *creates* new candidate database rows for a compound, rather than working from existing ones the way `GetFiles.py`/`CleanFiles.py` do.

It reached ~81% field-level accuracy against the real database after several rounds of NLP-assisted refinement (full write-up, Hebrew: [`chembl_extractor/EXPLANATION_HE.md`](../blob/main/literature/chembl_extractor/EXPLANATION_HE.md)). Ships with both a CLI (`chembl_fetcher.py`) and a local Flask web UI (`app.py`, `http://localhost:5050`), plus scripts to score its accuracy against the real DB (`compare_accuracy.py`, `evaluate_accuracy.py`).

```bash
cd literature/chembl_extractor
pip install -r requirements.txt
python3 train_qikprop_models.py       # train supporting models (once)
python3 train_nlp_models.py
python3 chembl_fetcher.py --ids CHEMBL101454 --output outputs/result.xlsx
# or: python3 app.py   →  http://localhost:5050
```

Ported from the `Calude` branch of `Yehely/LLM-data` — 14 manually-downloaded copyrighted journal PDFs and their dependent comparison scripts were left out, along with regenerable run output (trained models, fetch/evaluation results), all gitignored.
