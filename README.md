# BioIntelOS — Multi-omics Data Portal UI

BioIntelOS is a collection of interface prototypes for exploring and presenting biomedical and multi-omics dataset resources. This repository contains static web pages, Python scripts that generate selected dashboards from a spreadsheet, and a React-based preview implementation.

> **Project status:** portfolio/demo repository. The pages demonstrate interface concepts and selected data-presentation workflows. They should not be interpreted as a production data platform, live database, or fully operational AI service.

## Demo Pages

The following pages and public URLs are listed in [DEPLOY.md](DEPLOY.md):

| Demo | Description | Link |
|---|---|---|
| Dashboard v1 | Multi-omics resource overview | [Open](https://wuxin1203.github.io/biointel-ui/dashboard.html) |
| Dashboard v2 | Updated multi-omics dashboard | [Open](https://wuxin1203.github.io/biointel-ui/dashboard_v2.html) |
| SaaS Dashboard v1 | SaaS-style data portal interface | [Open](https://wuxin1203.github.io/biointel-ui/biointel-saas-dashboard.html) |
| SaaS Dashboard v2 | Revised SaaS-style interface | [Open](https://wuxin1203.github.io/biointel-ui/biointel-saas-dashboard-v2.html) |
| Dataset Workspace | Dataset workspace interface | [Open](https://wuxin1203.github.io/biointel-ui/dataset-workspace.html) |
| Dataset AI | AI-oriented dataset interaction interface | [Open](https://wuxin1203.github.io/biointel-ui/dataset-ai.html) |
| Dataset Dashboard 3 | Expanded dataset dashboard prototype | [Open](https://wuxin1203.github.io/biointel-ui/dataset-dashboard-3.html) |

## Repository Contents

- `dashboard.html`, `dashboard_v2.html`: static dashboard pages.
- `biointel-saas-dashboard*.html`: SaaS-style dashboard pages.
- `dataset-workspace.html`, `dataset-ai.html`, `dataset-dashboard-3.html`: dataset-oriented interfaces.
- `generate_dashboard.py`, `generate_dashboard_v2.py`: dashboard generation scripts.
- `generate_saas_dashboard.py`, `generate_saas_dashboard_v2.py`: SaaS dashboard generation scripts.
- `preview.jsx`: React preview implementation.
- `datset_demo100.xlsx`: spreadsheet currently included in the repository. Its provenance and public redistribution permission should be verified before further redistribution.

## Local Preview

Run a local HTTP server from the repository root:

```bash
python3 -m http.server 8000
```

Open `http://localhost:8000/dashboard_v2.html` or another HTML page in the repository.

### Generate the basic dashboard

The current `generate_dashboard.py` reads `datset_demo100.xlsx` from the same directory and writes `dashboard.html`.

```bash
python3 -m pip install openpyxl
python3 generate_dashboard.py
```

Review the other generator scripts for their own inputs and dependencies before running them.

## Technical Notes

- The basic Python generator uses `openpyxl` to read the workbook and embeds summarized data into an HTML page.
- The generated dashboard loads ECharts and D3 from public CDNs.
- `preview.jsx` imports React, `xlsx`, D3, and ECharts. Its current data path references `/mnt/data/datset_demo100.xlsx`, an environment-specific absolute path. Replace it with a portable relative path, user-upload flow, or configurable data source before treating the preview as reproducible.
- The public repository documents front-end prototypes and generation scripts; it does not currently establish a production backend, authentication layer, live database, or deployed model-inference service.

## Portfolio Case Study

See [docs/portfolio-case-study.md](docs/portfolio-case-study.md). Complete the personal-contribution and evaluation sections with verified facts before using them in a resume or interview.

## Data, Privacy, and Licensing

Verify the provenance, de-identification, and redistribution permission of `datset_demo100.xlsx`. Do not commit clinical records, identifiable health information, internal company data, credentials, API keys, `.env` files, or unlicensed third-party code.

## Roadmap

1. Select the best version of each page and label older prototypes.
2. Add consistent navigation and a page-level feature inventory.
3. Make data paths portable and document dependencies for each generator.
4. Add screenshots, a demo GIF, and reproducible synthetic sample data.
5. Add interaction tests and a concise evaluation report.

See [DEPLOY.md](DEPLOY.md) for the existing GitHub Pages deployment notes.
