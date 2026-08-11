# Literature Extraction

`literature/` fetches and cleans the full-text source papers behind the ODO dataset's `pubmed_id` column — raw material for LLM-assisted extraction or validation of assay data against the papers that originally reported it. It's a standalone preprocessing utility, not part of the KG or GNN pipelines.

Full usage: [`literature/README.md`](../blob/main/literature/README.md).

## Why

The ODO dataset records binding-affinity measurements (Ki, IC50, EC50, ...) extracted from published papers, keyed by `pubmed_id`. Having the actual source text on hand — not just the extracted numeric fields — makes it possible to spot-check or LLM-assist extraction quality, catch transcription errors, or pull additional context (e.g. assay conditions) that didn't make it into the structured columns.

## How it works

```
GetFiles.py / Fix_GetFiles.py  →  CleanFiles.py  →  sortFullText.py (optional)
                                        │
                                        ├──→ chembl_extractor/  (API + ML based)
                                        └──→ llama_extractor/   (LLM based)
```

1. **`GetFiles.py`** — reads every unique `pubmed_id` from the dataset, looks up each one's linked PMC full-text record via `Bio.Entrez` (NCBI's E-utilities), and downloads the full-text XML to `literature/Full_Text_Articles/{pmid}.xml`. Rate-limited to NCBI's ~3 requests/second policy. Not every PubMed ID has a linked PMC full-text record — those are skipped with a `"No PMC link"` message.
2. **`Fix_GetFiles.py`** *(optional)* — a slower, verified variant: fetches the real title from PubMed and confirms it actually appears in the downloaded PMC XML before saving (to `Verified_Full_Text/`), catching PMC linking to the wrong article.
3. **`CleanFiles.py`** — parses each downloaded XML with BeautifulSoup, strips reference lists/figures (noise), converts tables to marked-up plain text (`--- TABLE START/END ---` — binding-affinity values usually live in tables, so they're preserved rather than dropped), and writes the result to `literature/Cleaned_Text_Articles/{pmid}.txt`.
4. **`sortFullText.py`** *(optional)* — splits `Cleaned_Text_Articles/` into likely full-text vs. likely abstract-only files, using a keyword+length heuristic, so extractors can skip the stubs.

```bash
export ENTREZ_EMAIL="you@example.com"   # required by NCBI's usage policy
conda run -n odo python3 literature/GetFiles.py
conda run -n odo python3 literature/CleanFiles.py
```

## Output isn't checked in

At the time this module was ported in, the corpus was 930+ papers (~127MB of XML + cleaned text combined) — far too large and too easily regenerated to belong in git history. All intermediate output directories (`Full_Text_Articles/`, `Verified_Full_Text/`, `Cleaned_Text_Articles/`, `Sort_Full_Text_And_Not/`) are gitignored; re-running the scripts against the current dataset reproduces them from scratch.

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

## `llama_extractor/` — LLM-based experiment extraction

A third tool at `literature/llama_extractor/`: runs Llama 3.3 (via the Groq API) directly over paper text to extract drug-target binding experiments — a different approach from `chembl_extractor/` (structured databases + trained ML models), since this one reads the actual paper text and can pull out compounds that never made it into any database at all.

Two entry points:
- **`LlamaExtractor.py`** — reads `literature/Cleaned_Text_Articles/*.txt`, looks for the `--- TABLE START/END ---` markers `CleanFiles.py` inserts, and extracts from the tables (or the paper's tail end if no tables are found). Saves `labeled_data_from_llama.json`.
- **`LlamaExtractorDownloaded.py`** — for papers with no PMC full text available. Reads PDFs placed by hand in `llama_extractor/manual_pdfs/` (**not shipped** — journal copyright; see `manual_pdfs/README.md`). Saves `labeled_data_from_manual_pdfs.json`.

Both outputs can be validated against the real dataset with `Comparison.py` (aggregate Verified/New Info/Mismatch stats) or `compare_all_rows.py` (per-article side-by-side dump).

```bash
cd literature/llama_extractor
pip install -r requirements.txt
export GROQ_API_KEY="your-groq-key"   # https://console.groq.com

python3 LlamaExtractor.py
python3 Comparison.py --input labeled_data_from_llama.json
```

**Security note:** the source repo had a real Groq API key hardcoded in `LlamaExtractorDownloaded.py`. It was **not** carried over — both scripts read `GROQ_API_KEY` from the environment instead. That original key should be treated as compromised and rotated.
