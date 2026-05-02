# Scrapers

All scrapers are in the `scrapers/` directory. They use Python 3.8+ with no external dependencies.

---

## Running a Scraper

```bash
# Set output directory
export OUTPUT_DIR=./data        # Linux/Mac
set OUTPUT_DIR=.\data           # Windows

# Run any scraper
python scrapers/brazil/tjdft_scraper.py
python scrapers/netherlands/rechtspraak_scraper.py
python scrapers/canada/canlii_scraper.py
```

Output: `$OUTPUT_DIR/{court_code}_cases_2016_2026.json`

---

## Brazil

### TJDFT (Brasília)
- **Method:** Elasticsearch REST API
- **Endpoint:** `https://pesquisajurisprudencial.tjdft.jus.br/`
- **Cases:** 8,421
- **Notes:** Supports date range filtering; uses `match_phrase` queries

### TJSC (Santa Catarina)
- **Method:** ESAJ AJAX
- **Endpoint:** `https://busca.tjsc.jus.br/jurisprudencia/`
- **Cases:** 1,224
- **Notes:** Returns paginated JSON; 50 results per page

### TJRJ (Rio de Janeiro)
- **Method:** ASP.NET WebForms
- **Endpoint:** `http://www1.tjrj.jus.br/gedcacheweb/`
- **Cases:** 1,219
- **Notes:** Requires `__VIEWSTATE` token parsing; fragile

### TJSP (São Paulo)
- **Method:** ESAJ POST
- **Endpoint:** `https://esaj.tjsp.jus.br/cjsg/`
- **Cases:** 574
- **Notes:** ESAJ limits to 250 results per query; multiple keyword variations needed

### Smaller courts (TJRR, TJAC, TJPI, TJTO)
- **Methods vary:** ESAJ POST, Rails GET, PHP+Solr
- **Combined cases:** 86
- **Notes:** Low case counts reflect small court sizes and narrow water law dockets

---

## Netherlands

### rechtspraak_scraper.py — Base RvS Scraper
- **Source:** Rechtspraak Open Data API (`https://data.rechtspraak.nl/`)
- **Target:** Raad van State (RvS) administrative law decisions
- **Auth:** None required — fully open
- **Format:** Structured XML
- **Cases:** 786 (base)

### rechtspraak_expanded.py — Expanded Multi-Court Scraper
- **Targets:** RvS + CBb (College van Beroep voor het bedrijfsleven) + GHARL (Gerechtshof Arnhem-Leeuwarden) + HR (Hoge Raad)
- **Method:** Keyword search via Rechtspraak Open Data API with pagination
- **Output:** `netherlands_water_law_2016_2026.json`
- **Cases:** 50,000+ (from checkpoint at 86% completion)

---

## Canada

### canlii_scraper.py
- **Source:** [CanLII REST API](https://developer.canlii.org/) (free API key required)
- **Method:** Keyword search across all available databases
- **Cases:** 228

### canada_canlii_extra.py
- **Source:** 113 additional CanLII databases not covered in main scraper
- **Cases:** 157
- **Note:** Year extraction from citation string (CanLII's `caseBrowse` endpoint lacks `decisionDate`)

### canada_superior_expanded.py
- **Target:** 13 superior/appellate courts
- **Method:** Expanded keyword run
- **Cases:** 2,833

---

## Merge and Coding

After scraping, run:

```bash
pip install pandas openpyxl          # only needed for merge + charts
python utils/merge_national.py       # merge all JSON → CSV + XLSX
python utils/jurimetric_coding.py    # apply 7 jurimetric variables
```

See [[Jurimetric Coding]] for variable definitions.
