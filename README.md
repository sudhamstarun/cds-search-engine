<div align="center">

# CDS Search Engine

**RESTful search engine for navigating historical Credit Default Swap (CDS) mentions from 2004–2017.**

[![Stars](https://img.shields.io/github/stars/sudhamstarun/cds-search-engine?style=flat-square&color=f9e2af)](https://github.com/sudhamstarun/cds-search-engine/stargazers)
[![License: MIT](https://img.shields.io/badge/license-MIT-a6e3a1?style=flat-square)](LICENSE)
[![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)](https://www.python.org/)
[![Flask](https://img.shields.io/badge/Flask-000000?style=flat-square&logo=flask&logoColor=white)](https://flask.palletsprojects.com/)

> **Status: Archived** — Companion to an HKU undergraduate thesis (2019), preserved as a historical reference with no active maintenance.

</div>

---

## Overview

Built as a companion web app to [`sec-credit-derivatives-nlp`](https://github.com/sudhamstarun/sec-credit-derivatives-nlp), this Flask-based RESTful search engine indexes **16,813** extracted CDS mentions from U.S. SEC filings (2004–2017) as JSON objects for fast querying by **counterparty** or **reference entity**.

## Key Features

- **RESTful Search Engine** — Query historical CDS mentions across 2004–2017 filings by counterparty or reference entity.
- **Named Entity Recognition** — Integrates with the finance-domain sequence labeling models in [`awesome-ner`](https://github.com/sudhamstarun/awesome-ner).
- **Report Processing** — Supports uploading and extracting CDS information from additional filings.
- **Probability of Default** — Companion analysis workflow over aggregated CDS records.

## Repository Structure

```text
cds-search-engine/
├── data/                   # Extracted SEC filing tables organized by CIK / form / accession number
├── dataset/                # Processed datasets
├── images/                 # App screenshots and figures
├── notebooks/              # Exploration and preprocessing notebooks
├── search-app/             # Flask RESTful search web application
├── unified-csv-test-data/  # Unified test CSVs
├── uploads/                # Uploaded report staging directory
├── requirements.txt
└── LICENSE
```

## Quick Start

```bash
git clone https://github.com/sudhamstarun/cds-search-engine.git
cd cds-search-engine

python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

## Related Repositories

- [`sec-credit-derivatives-nlp`](https://github.com/sudhamstarun/sec-credit-derivatives-nlp) — Data crawling, preprocessing, and rule-based table extraction pipeline
- [`awesome-ner`](https://github.com/sudhamstarun/awesome-ner) — BiLSTM-CRF / BiLSTM-CNN-CRF NER models for financial text

## Author

- [Tarun Sudhams](https://github.com/sudhamstarun)

## License

Licensed under the [MIT License](LICENSE).
