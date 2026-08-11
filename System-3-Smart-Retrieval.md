# System 3 — Smart Retrieval

One of [three systems](Home) making up ODO. This one answers a different question from [System 1](System-1-Knowledge-Graph) and [System 2](System-2-GNN-Models): the ODO dataset doesn't arrive complete — it has to be *grown*, by mining structured facts and full-text evidence out of the primary literature. [`smart_retrieval/`](../blob/main/smart_retrieval/README.md) is where that mining happens, independent of the KG/GraphDB and GNN pipelines — you don't need either running to use it.

## Why plain NLP wasn't enough — the extraction arc

The project went through several extraction strategies before landing on the tools in this repo, each one addressing a failure mode of the last:

1. **PubMedBERT on abstracts only** — recovered ~60% of protein names, but essentially 0% of compound identities and numerical values. Abstracts summarize findings; they don't contain the actual data tables.
2. **PubMedBERT on full text** — more raw material to work with, but introduced significant noise and inconsistency for pharmacological data (a general-purpose biomedical NLP model isn't tuned for the specific structure of a binding-affinity table).
3. **ChEMBL API Tool** (→ `chembl_extractor/` in this repo) — successfully extracts bibliographic data, chemical IDs, and biological targets by querying structured databases directly instead of parsing prose, but struggles with BAO/QikProp-style properties that aren't cleanly exposed via API.
4. **LLM-based extraction** (→ `llama_extractor/` in this repo) — reads paper text directly (particularly tables) with a modern instruction-following LLM (Llama 3.3) rather than a fine-tuned extraction model, to recover compounds and values that never made it into ChEMBL at all.

The full-text acquisition tools (`GetFiles.py`/`CleanFiles.py` below) are the common substrate stage 1–2 and stage 4 both depend on — you need the paper text before an NLP or LLM approach can run over it. Stage 3 (`chembl_extractor/`) doesn't need paper text at all, since it queries structured APIs directly.

```
GetFiles.py / Fix_GetFiles.py  →  CleanFiles.py  →  sortFullText.py (optional)
                                        │
                                        ├──→ chembl_extractor/  (stage 3: API + ML based)
                                        └──→ llama_extractor/   (stage 4: LLM based)
```

## Paper acquisition — `GetFiles.py` / `CleanFiles.py`

1. **`GetFiles.py`** — reads every unique `pubmed_id` from the dataset, looks up each one's linked PMC full-text record via `Bio.Entrez` (NCBI's E-utilities), and downloads the full-text XML to `smart_retrieval/Full_Text_Articles/{pmid}.xml`. Rate-limited to NCBI's ~3 requests/second policy. Not every PubMed ID has a linked PMC full-text record — those are skipped with a `"No PMC link"` message.
2. **`Fix_GetFiles.py`** *(optional)* — a slower, verified variant: fetches the real title from PubMed and confirms it actually appears in the downloaded PMC XML before saving (to `Verified_Full_Text/`), catching PMC linking to the wrong article.
3. **`CleanFiles.py`** — parses each downloaded XML with BeautifulSoup, strips reference lists/figures (noise), converts tables to marked-up plain text (`--- TABLE START/END ---` — binding-affinity values usually live in tables, so they're preserved rather than dropped), and writes the result to `smart_retrieval/Cleaned_Text_Articles/{pmid}.txt`.
4. **`sortFullText.py`** *(optional)* — splits `Cleaned_Text_Articles/` into likely full-text vs. likely abstract-only files, using a keyword+length heuristic, so extractors can skip the stubs.

```bash
export ENTREZ_EMAIL="you@example.com"   # required by NCBI's usage policy
conda run -n odo python3 smart_retrieval/GetFiles.py
conda run -n odo python3 smart_retrieval/CleanFiles.py
```

## Output isn't checked in

At the time this module was ported in, the corpus was 930+ papers (~127MB of XML + cleaned text combined) — far too large and too easily regenerated to belong in git history. All intermediate output directories (`Full_Text_Articles/`, `Verified_Full_Text/`, `Cleaned_Text_Articles/`, `Sort_Full_Text_And_Not/`) are gitignored; re-running the scripts against the current dataset reproduces them from scratch.

## Stage 3 — `chembl_extractor/`: automatic ChEMBL row generation

A second, separate tool lives at `smart_retrieval/chembl_extractor/`: given a ChEMBL compound ID or SMILES, it combines **6 external sources** (ChEMBL, PubChem, UniProt, InterPro, OLS4/BTO, PubMed) with two trained ML models (an NLP assay-format classifier, QikProp-style property predictors) to auto-generate a fully-populated 131-column row matching the ODO schema — i.e. it *creates* new candidate database rows for a compound, rather than working from existing ones the way `GetFiles.py`/`CleanFiles.py` do.

It reached ~81% field-level accuracy against the real database after several rounds of NLP-assisted refinement (full write-up, Hebrew: [`chembl_extractor/EXPLANATION_HE.md`](../blob/main/smart_retrieval/chembl_extractor/EXPLANATION_HE.md)). Ships with both a CLI (`chembl_fetcher.py`) and a local Flask web UI (`app.py`, `http://localhost:5050`), plus scripts to score its accuracy against the real DB (`compare_accuracy.py`, `evaluate_accuracy.py`).

```bash
cd smart_retrieval/chembl_extractor
pip install -r requirements.txt
python3 train_qikprop_models.py       # train supporting models (once)
python3 train_nlp_models.py
python3 chembl_fetcher.py --ids CHEMBL101454 --output outputs/result.xlsx
# or: python3 app.py   →  http://localhost:5050
```

Ported from the `Calude` branch of `Yehely/LLM-data` — 14 manually-downloaded copyrighted journal PDFs and their dependent comparison scripts were left out, along with regenerable run output (trained models, fetch/evaluation results), all gitignored.

## Stage 4 — `llama_extractor/`: LLM-based experiment extraction

A third tool at `smart_retrieval/llama_extractor/`: runs Llama 3.3 (via the Groq API) directly over paper text to extract drug-target binding experiments — a different approach from `chembl_extractor/` (structured databases + trained ML models), since this one reads the actual paper text and can pull out compounds that never made it into any database at all.

Two entry points:
- **`LlamaExtractor.py`** — reads `smart_retrieval/Cleaned_Text_Articles/*.txt`, looks for the `--- TABLE START/END ---` markers `CleanFiles.py` inserts, and extracts from the tables (or the paper's tail end if no tables are found). Saves `labeled_data_from_llama.json`.
- **`LlamaExtractorDownloaded.py`** — for papers with no PMC full text available. Reads PDFs placed by hand in `llama_extractor/manual_pdfs/` (**not shipped** — journal copyright; see `manual_pdfs/README.md`). Saves `labeled_data_from_manual_pdfs.json`.

Both outputs can be validated against the real dataset with `Comparison.py` (aggregate Verified/New Info/Mismatch stats) or `compare_all_rows.py` (per-article side-by-side dump).

```bash
cd smart_retrieval/llama_extractor
pip install -r requirements.txt
export GROQ_API_KEY="your-groq-key"   # https://console.groq.com

python3 LlamaExtractor.py
python3 Comparison.py --input labeled_data_from_llama.json
```

**Security note:** the source repo had a real Groq API key hardcoded in `LlamaExtractorDownloaded.py`. It was **not** carried over — both scripts read `GROQ_API_KEY` from the environment instead. That original key should be treated as compromised and rotated.
