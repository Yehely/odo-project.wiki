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
