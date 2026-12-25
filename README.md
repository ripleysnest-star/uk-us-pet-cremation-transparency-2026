# 2026 UK & US Pet Cremation Price Transparency Dataset (522 Providers Audited)

**Creator:** White Doe (Lake District, UK)  
**Contact:** hello@whitedoeurns.com  
**Audit Date:** 10 December 2026  
**Version:** 1.0.0  
**License:** [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/)  

## Canonical Publications & Interactive Directories
- **Full Transparency Study & Methodology:** https://whitedoeurns.com/pages/pet-cremation-transparency-report-2026
- **Interactive UK Pet Cremation Directory (146 sites):** https://whitedoeurns.com/en-gb/pages/uk-pet-cremation-directory
- **Interactive US Pet Cremation Directory (376 sites):** https://whitedoeurns.com/pages/us-pet-cremation-directory

---

## Overview

This open-data release accompanies the **White Doe 2026 UK & US Pet Cremation Transparency Study**. On **10 December 2026**, White Doe conducted a live audit of **522 active pet cremation providers** across the United Kingdom (**146 sites** across all 4 nations and 12 regions) and the United States (**376 sites** across all 50 states and Washington, D.C.).

Every provider website in the underlying directory was verified live (`HTTP 200`, `User-Agent: standard automated HTTP audit client) and geocoded (`100%` coverage via `api.postcodes.io` in the UK and `api.zippopotam.us` in the US). Online price publication, corporate versus independent ownership, accreditation status (APPCC in the UK, IAOPCC on-site statements in the US), and water-based Aquamation availability (US) were recorded strictly from public provider web pages with zero estimated or extrapolated prices.

### Key Verified Findings (10 December 2026)

| Market | Audited Sites | Publish Prices Online | Hide Prices Online | Median Published Range |
|---|---:|---:|---:|---|
| **Combined (UK + US)** | 522 | 221 (42.3%) | 301 (57.7%) |, |
| **United Kingdom** | 146 | 85 (58.2%) | 61 (41.8%) | £105 to £324 GBP |
| **United States** | 376 | 136 (36.2%) | 240 (63.8%) | $170 to $349.50 USD |

- **UK ownership contrast:** Confirmed UK independents publish prices on **63.0%** of sites (58/92, median £100 to £320), while UK corporate groups publish on **44.4%** (12/27), split sharply between VetPartners / PCS (**0/15**, 0%) versus Funecap / Anima Care (**7/7**, 100%) and IVC Evidensia / CPC / Petrest (**5/5**, 100%).
- **US ownership contrast:** Non-corporate US local providers publish prices on **43.8%** of sites (117/267, median $169 to $350), while corporate chains publish on **17.4%** (19/109). Four major US corporate chains publish **0 / 90** price lists online (Gateway Services 0/63, Pet Meadow / Anima Care 0/11, Faithful Companion 0/11, Resting Rainbow 0/5), whereas Pet Passages franchises publish **19 / 19** (100%).
- **US Aquamation adoption:** **75 of 376** audited US providers (**19.9%**) publicly offer Aquamation (alkaline hydrolysis), highest in the West & Southwest (**26.6%**, 25/94).

---

## Files Included

| File | Format | Records | Description |
|---|---|---:|---|
| `uk-pet-cremation-prices-2026.csv` | CSV (UTF-8) | 146 | Anonymized provider-level UK dataset (4 nations, 12 regions) |
| `uk-pet-cremation-prices-2026.json` | JSON (UTF-8) | 146 | Structured JSON version of the UK dataset with file metadata |
| `us-pet-cremation-prices-2026.csv` | CSV (UTF-8) | 376 | Anonymized provider-level US dataset (50 states + DC) |
| `us-pet-cremation-prices-2026.json` | JSON (UTF-8) | 376 | Structured JSON version of the US dataset with file metadata |
| `uk-us-cremation-transparency-summary-2026.csv` | CSV (UTF-8) | 34 | Reproducible headline, ownership, corporate-group, and regional summary table |
| `zenodo-metadata.json` | JSON (UTF-8) |, | Ready-to-deposit DataCite / Zenodo metadata record |

---

## Anonymization & Ethics Note

To support neutral academic, journalistic, and consumer-policy analysis without exposing small independent operators to automated scraping:
- Individual business names, website URLs, full street addresses/postcodes/5-digit ZIP codes, and exact latitude/longitude coordinates are omitted from the open-data tables.
- Coarse geographic units (`postcode_outcode` / `county` / `region` in the UK, `zip_prefix_3` / `state` / `us_region` in the US) and macro corporate-group classifications are preserved so researchers can reproduce every regional, ownership, and corporate scorecard statistic in full.
- Publicly browsable individual provider listings remain available to grieving pet owners in the live UK and US directories linked above.

---

## Data Dictionary

### `uk-pet-cremation-prices-2026.csv` / `.json`
| Field | Type | Description |
|---|---|---|
| `provider_id` | string | Deterministic anonymized identifier (`UK-001` to `UK-146`) |
| `nation` | string | England, Scotland, Wales, or Northern Ireland |
| `region` | string | One of 12 UK statistical regions/nations |
| `county` | string | Historic or ceremonial county |
| `postcode_outcode` | string | UK outward postcode district (e.g., `NG20`) |
| `ownership` | string | `independent`, `corporate`, or `unconfirmed` |
| `corporate_group` | string | Corporate group label if `ownership == "corporate"`, else empty |
| `appcc_member` | boolean | Whether Association of Private Pet Cemeteries & Crematoria membership was verified |
| `price_published` | boolean | `true` if public individual cremation prices were visible online on audit date |
| `price_min_gbp` | number / null | Lowest published individual cremation price in GBP (`null` if not published) |
| `price_max_gbp` | number / null | Highest published individual cremation price in GBP (`null` if not published) |
| `individual_cremation` | boolean | Individual cremation publicly offered |
| `home_collection` | boolean | Home collection service publicly offered |
| `farewell_room` | boolean | Dedicated farewell / viewing room publicly offered |
| `services` | string | Semicolon-delimited list of verified service flags |
| `verified_date` | date | ISO date of live verification (`2026-12-10`) |

### `us-pet-cremation-prices-2026.csv` / `.json`
| Field | Type | Description |
|---|---|---|
| `provider_id` | string | Deterministic anonymized identifier (`US-001` to `US-376`) |
| `us_region` | string | `West & Southwest`, `Northeast & Mid-Atlantic`, `Southeast`, or `Midwest` |
| `state` | string | Full US state or District of Columbia name |
| `state_abbr` | string | Two-letter USPS code (50 states + `DC`) |
| `zip_prefix_3` | string | First 3 digits of physical facility ZIP code |
| `ownership` | string | `independent`, `corporate`, or `unconfirmed` |
| `corporate_group` | string | Corporate chain or franchise label if `ownership == "corporate"`, else empty |
| `iaopcc_member` | boolean | Whether IAOPCC membership/accreditation was stated on the provider website |
| `aquamation` | boolean | Whether water-based Aquamation (alkaline hydrolysis) was publicly offered |
| `price_published` | boolean | `true` if public private cremation prices were visible online on audit date |
| `price_min_usd` | number / null | Lowest published private cremation price in USD (`null` if not published) |
| `price_max_usd` | number / null | Highest published private cremation price in USD (`null` if not published) |
| `private_cremation` | boolean | Private cremation publicly offered |
| `home_pickup` | boolean | Home pickup service publicly offered |
| `witnessed_cremation` | boolean | Witnessed cremation publicly offered |
| `pet_cemetery` | boolean | On-site pet cemetery publicly offered |
| `services` | string | Semicolon-delimited list of verified service flags |
| `verified_date` | date | ISO date of live verification (`2026-12-10`) |

### `uk-us-cremation-transparency-summary-2026.csv`
Aggregated summary rows grouped by `section` (`headline`, `ownership_cohort`, `corporate_group`, `uk_region`, `us_region`) reporting `verified_sites`, `price_published_sites`, `price_published_pct`, `price_hidden_sites`, `price_hidden_pct`, `currency`, `median_min_price`, `median_max_price`, and an optional segment metric (`extra_metric_name`, `extra_metric_value`).

---

## Recommended Citation

> White Doe (2026). *2026 UK & US Pet Cremation Price Transparency Dataset (522 Providers Audited)* [Data set]. Lake District, UK: White Doe. Available at: https://whitedoeurns.com/pages/pet-cremation-transparency-report-2026 (Licensed under CC BY 4.0).

## License

This dataset is made available under the **Creative Commons Attribution 4.0 International (CC BY 4.0)** license. You are free to share and adapt the data for any purpose, including journalism, academic research, consumer advocacy, and veterinary market analysis, provided you give appropriate credit to **White Doe** with a link to https://whitedoeurns.com/pages/pet-cremation-transparency-report-2026.


---

## Companion Printable PDFs (`pdfs/`)

- [`pdfs/White-Doe-2026-UK-US-Pet-Cremation-Transparency-Report.pdf`](pdfs/White-Doe-2026-UK-US-Pet-Cremation-Transparency-Report.pdf), Full 2026 UK & US Pet Cremation Transparency Report (CC BY 4.0)
- [`pdfs/White-Doe-2026-Verified-Pet-Loss-Helplines-Card.pdf`](pdfs/White-Doe-2026-Verified-Pet-Loss-Helplines-Card.pdf), Verified UK & US Pet Loss Support Helplines Reference Card (CC BY 4.0)

## Educational Diagrams (`svgs/`)

- [`svgs/pet-weight-vs-cremated-ash-volume-curve.svg`](svgs/pet-weight-vs-cremated-ash-volume-curve.svg), Pet Weight vs Cremated Ash Volume Curve
- [`svgs/domestic-pet-burial-depth-watercourse-setback.svg`](svgs/domestic-pet-burial-depth-watercourse-setback.svg), Domestic Pet Burial Depth & Watercourse Setback Diagram
- [`svgs/wikimedia-upload-metadata.md`](svgs/wikimedia-upload-metadata.md), Open-license captions and source notes

## Open-Data Archive and Citation

- Canonical guide: https://whitedoeurns.com/pages/pet-cremation-transparency-report-2026
- Zenodo archive (DOI `10.5281/zenodo.25166673`): https://zenodo.org/records/25166673
- Licence: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) (last verified 25 December 2026)

```bibtex
@dataset{whitedoe_cremation_transparency_2026,
  author = {{White Doe by Ripleys Nest}},
  title = {2026 UK and US Pet Cremation Price Transparency Dataset (522 Providers)},
  year = {2026},
  publisher = {Zenodo},
  doi = {10.5281/zenodo.25166673},
  url = {https://whitedoeurns.com/pages/pet-cremation-transparency-report-2026}
}
```
