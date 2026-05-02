# AI Disclosure

This project was built with the assistance of **Claude** (developed by Anthropic), an AI assistant. This page documents the nature and scope of that assistance in the interest of transparency.

---

## What Claude Did

### 1. Scraper Development
Claude wrote and debugged the web scrapers for:
- **Brazilian state courts** — handling varied backends (ESAJ POST, Elasticsearch REST, Rails GET, ASP.NET WebForms, PHP+Solr)
- **CanLII (Canada)** — REST API integration including pagination and date filtering fixes
- **Rechtspraak.nl (Netherlands)** — Open Data XML API, including the expanded multi-court crawler

Claude also diagnosed and worked around infrastructure issues including CAPTCHA blocks, TLS errors, rate limiting (HTTP 429), and DNS failures across the 27 Brazilian courts attempted.

### 2. Data Pipeline
Claude developed:
- `merge_all_countries.py` / `merge_national.py` — merging per-court JSON files into unified national and international CSV/XLSX
- Deduplication logic (per-country identifier normalization)
- XLSX formatting with per-country color coding and summary/pivot tables

### 3. Jurimetric Coding Engine
Claude designed and implemented `jurimetric_coding.py`, including:
- All ~120 regex patterns across 7 variables and 4 languages
- The text-scope separation (summary-only for HR/sust to reduce false positives)
- UTF-8 encoding handling for Portuguese (`[aáàâã]gua`)

### 4. Repository and Deposit Automation
Claude wrote deposit scripts and ran API calls for:
- Zenodo (via REST API)
- Harvard Dataverse (via Dataverse API)
- DANS Data Station SSH (via Dataverse API)
- OSF (via WaterButler/OSF API)
- Contributed issues and PRs to [worldwidelaw/legal-sources](https://github.com/worldwidelaw/legal-sources) (#74–77, #78–79)

### 5. Quality Control
Claude identified data quality issues during collection and filed them as upstream contributions to the worldwidelaw/legal-sources community repository.

---

## What Claude Did NOT Do

- **Research design** — the theoretical framework (Legal Last Mile thesis, MDSD design, jurisdictional selection) was developed entirely by the human researcher
- **Variable definitions** — the 7 jurimetric variables and their theoretical grounding are the researcher's own
- **Interpretation** — all findings, arguments, and conclusions are the researcher's
- **Writing** — the dissertation, conference papers, and academic outputs are written by the human researcher

---

## Why This Disclosure Matters

Transparency about AI assistance is increasingly important in academic research. The use of AI as a research infrastructure tool (to build scrapers, write ETL pipelines, and automate deposits) is analogous to using statistical software or database tools — it accelerates the work but does not replace the intellectual contribution of the researcher.

This project's source code is fully open at https://github.com/jrklaus8/water-law-dataset, allowing anyone to inspect what was built and how.

---

*Claude version used: Claude Sonnet 4.6 (Anthropic, 2025–2026)*
