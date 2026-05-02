# Dataset Overview

## Scope

The Global Water Law Judicial Decisions Dataset is a comparative jurimetric corpus covering:

- **Time period:** 2016–2026 (primary) + 200 historical TJSP decisions 1997–2015
- **Countries:** Brazil, Canada, Netherlands
- **Total cases:** 33,511+ decisions
- **Variables:** 7 jurimetric variables (see [[Jurimetric Coding]])

## Data Sources

### Brazil

| Court | State | Method | Cases |
|-------|-------|--------|-------|
| TJDFT | Brasília (DF) | Elasticsearch REST API | 8,421 |
| TJSC | Santa Catarina | ESAJ AJAX | 1,224 |
| TJRJ | Rio de Janeiro | ASP.NET WebForms | 1,219 |
| TJSP | São Paulo | ESAJ POST | 574 |
| TJRR | Roraima | ESAJ POST | 21 |
| TJAC | Acre | ESAJ POST | 33 |
| TJPI | Piauí | Rails GET | 15 |
| TJTO | Tocantins | PHP+Solr GET | 17 |
| TJSP (historical) | São Paulo | Hand-coded 1997–2015 | 200 |

**Search queries used:**
- Primary: `água abastecimento fornecimento saneamento`
- Secondary: `corte suspensão fornecimento água`
- Tertiary: `proteção manancial recursos hídricos ambiental`

### Canada

| Source | Method | Cases |
|--------|--------|-------|
| CanLII REST API (main) | Keyword search | 228 |
| CanLII Extra (113 databases) | Extended keyword search | 157 |
| Superior/appellate courts | Expanded keyword run | 2,833 |

Data collected via the [CanLII REST API](https://developer.canlii.org/) (free registration required).

### Netherlands

| Source | Method | Cases |
|--------|--------|-------|
| Rechtspraak base (RvS) | Open Data XML API | 786 |
| District courts (11 Rechtbanken) | Rechtspraak API | 17,783 |
| Expanded (RvS+CBb+GHARL+HR) | Expanded crawler | 50,000+ |

Data collected via the [Rechtspraak Open Data API](https://data.rechtspraak.nl/) — fully open, no authentication required.

## Unified Schema

Every case in the merged CSV/XLSX has these columns:

| Column | Description |
|--------|-------------|
| `country` | Brazil / Canada / Netherlands |
| `tribunal` | Court abbreviation (e.g., TJDFT, CanLII, RvS) |
| `court_name` | Full court name |
| `case_id` | Process number / ECLI / CanLII citation |
| `title` | Case title (Canada/NL) |
| `date` | Decision date (YYYY-MM-DD) |
| `year` | Decision year |
| `case_type` | Procedural class (e.g., Apelação Cível) |
| `chamber` | Chamber/panel name |
| `judge` | Reporting judge (relator) |
| `legal_area` | Legal domain (rechtsgebied) |
| `summary` | Case summary / ementa / inhoudsindicatie |
| `url` | Source URL |

## Deduplication

Cases are deduplicated per country using:
- **Brazil:** `num_processo` (unique process number)
- **Canada:** `citation` (CanLII citation string)
- **Netherlands:** `ecli` (European Case Law Identifier)
