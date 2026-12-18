# China SME Atlas and analysis

Data and code behind the Institute for AI Policy and Strategy (IAPS) report *From Wafer to Stack: Assessing China’s High-Bandwidth Memory Equipment* (Hamish Low, forthcoming January 2027): how far China is from making high-bandwidth memory (HBM) with only domestic semiconductor manufacturing equipment (SME).

The repository has two layers:

| Layer | Path | What it holds |
|---|---|---|
| **Equipment Atlas** | [`sme-equipment-atlas/`](sme-equipment-atlas/README.md) | As-reported evidence from equipment makers' filings: 16,052 observations and 632 product records from 388 source documents, each traced to a page and a verbatim excerpt. Also public trade and industry statistics (China Customs, UN Comtrade, Eurostat, CEPEA). No judgement. |
| **Analysis** | repository root | Judgement tables in [`reference/`](reference/README.md), estimation rules in [`docs/estimation_standards.md`](docs/estimation_standards.md), and reproducible projects in `projects/` that turn the Atlas into the report's figures |

**Status.** A snapshot taken on 18 December 2026 from the authors' working repositories, with no earlier history. It replaces a 16 November 2026 snapshot shared with reviewers. Figures match the report as of its final review; see [Reproducing the report's figures](#reproducing-the-reports-figures).

## Projects

| Project | Question |
|---|---|
| [`china_imports`](projects/china_imports/README.md) | How much semiconductor equipment does China import, by equipment group, origin and importer province? |
| [`china_share_by_segment`](projects/china_share_by_segment/README.md) | What share of China's wafer-fab equipment market do domestic vendors supply, by equipment group? |
| [`unlisted_vendors`](projects/unlisted_vendors/README.md) | Bottom-up revenue ranges for significant vendors without regular filings: SMEE, SiCarrier, CETC's equipment units and a long tail of smaller firms |
| [`hbm_step_market`](projects/hbm_step_market/README.md) | For each step in the HBM tool stack, what are China's imports, domestic vendors' revenue and the domestic share? |
| [`hbm_process_flow`](projects/hbm_process_flow/README.md) | How the report's tools fit together, from DRAM wafer to HBM stack (ungraded diagram) |

Each project has a `README.md` (question, method, caveats), a `run.py` and committed `results/`, including a `manifest.json` that records the inputs, reference tables and assumptions used.

## Principles

- **The Atlas is as reported.** Company statements stay company claims; analyst figures are labelled estimates; qualifiers such as "over" and "approximately" carry through as bounds.
- **Every judgement lives in `reference/`**, with a basis, a source and a status (`proposed` or `reviewed`). Projects cite assumption IDs rather than hard-coding them.
- **Ranges over false precision.** Splits, geography adjustments and unlisted-vendor estimates follow method tiers with default low/base/high ranges ([estimation standards](docs/estimation_standards.md)).
- **No paid or subscription data.** Paid analyst and broker data are not stored or used. Published third-party data are credited under [License and sources](#license-and-sources).
- **AI-assisted, source-checked.** Much of the extraction and estimation was done with AI agents. Atlas rows record who verified them against the original page, and estimate rows record their author and review status.

## Reproducing the report's figures

- **Domestic share of China's market (the report's headline 14.2% in 2023, 16.5% in 2024 and 20.3% in 2025)** and the by-segment shares: `projects/china_share_by_segment/results/segment_table_report_basis.csv` and `market_totals.csv`. These include IAPS's estimate of foreign e-beam and X-ray process control tools, which customs data cannot separate (`reference/process_control_best_estimate.csv`). The customs-only table, `segment_table.csv`, leaves that estimate out and so reads slightly higher (20.6% in 2025).
- **Imports by equipment group, origin and province:** `projects/china_imports/`.
- **Unlisted vendors' revenue ranges** (SMEE, SiCarrier, CETC's equipment units, the long tail): `projects/unlisted_vendors/`.
- **Imports, domestic revenue and domestic share for each HBM step:** `projects/hbm_step_market/`. Its process control row is on the customs-only basis.
- **Company revenue, R&D, headcount and shipment figures** quoted in the report: the Atlas ledger, by company and source page.

**Not reproducible here:**
- the report's yield-penalty grades, heat map and control recommendations (judgements, set out in the report itself);
- the HBM yield and output calculations, which use inputs from CTS, Epoch AI and SemiAnalysis;
- the redraw of CTS's DUV immersion scenarios;
- figures taken directly from other publishers.

The report's chart notes give the method and sources for each of these.

## Not included

- Original filings and other source documents. Each Atlas source gives its URL, SHA-256 and page count.
- Internal working notes, agent briefs, review logs, and the draft ratings and control tables behind the report's judgements.
- Third-party material whose publisher restricts redistribution: industry-association rankings, paid research figures and verbatim trade-press passages.

## Quick start

```sh
uv sync                                             # Python >= 3.12; pandas, matplotlib, markdown
uv run sme-analysis check                           # validate reference tables against the Atlas
uv run sme-analysis list
uv run sme-analysis run china_share_by_segment      # regenerate a project's results/
uv run python -m unittest discover -s tests

cd sme-equipment-atlas
python3 -m unittest discover -s tests               # standard library only
python3 -m atlas validate
python3 -m atlas build                              # build/all_observations.csv: every ledger row as one CSV
```

The committed `results/` were regenerated in this repository, and every CSV matched the authors' working copy exactly. Each `manifest.json` records the commit it was run against and the hashes of the inputs used.

## License and sources

**In short:** you can reuse IAPS's own work in this repository freely, as long as you credit it. Figures and quotations that come from other publishers stay under those publishers' terms.

| What | Where | License |
|---|---|---|
| Code | `sme_analysis/`, `sme-equipment-atlas/atlas/`, `tests/`, `sme-equipment-atlas/tests/`, `projects/*/run.py` | [MIT](LICENSE) |
| IAPS data, estimates, judgements and text | `reference/`, `projects/*/estimates/`, `projects/*/results/`, `projects/unlisted_vendors/sources/long_tail_census_2026-10.csv`, `docs/`, the READMEs, and the Atlas's structure, classifications, notes and coverage records | [CC BY 4.0](LICENSE-DATA) |
| Third-party data and quotations | `sme-equipment-atlas/statistics/`, `sme_analysis/fx_per_eur.csv`, the reported figures and short excerpts in `sme-equipment-atlas/data/`, and any row whose source is another publisher | The publisher's own terms (below). Not covered by CC BY 4.0 |

The full CC BY 4.0 legal code is in [`LICENSES/CC-BY-4.0.txt`](LICENSES/CC-BY-4.0.txt).

**How to credit this work:** Institute for AI Policy and Strategy (IAPS), *China SME Atlas and analysis*, https://github.com/HamishLow55/china-sme-atlas, and the report, Hamish Low, *From Wafer to Stack: Assessing China’s High-Bandwidth Memory Equipment* (IAPS, 2027). [`CITATION.cff`](CITATION.cff) has the details. Please also credit the original source of any third-party figure you use.

### Third-party sources

- **China Customs.** Source: General Administration of Customs of the PRC, online statistics query platform (http://stats.customs.gov.cn/). Official statistics as published, including the platform's own CSV exports in `sme-equipment-atlas/statistics/china_customs/raw/`. We found no published reuse terms.
- **UN Comtrade.** Source: UN Comtrade. `sme-equipment-atlas/statistics/comtrade/china_hs6_annual.csv` holds 8,085 original records, within the free limit of UN Comtrade's [re-dissemination policy](https://uncomtrade.org/docs/re-dissemination-of-data/).
- **Eurostat.** Source: Eurostat, datasets DS-045409 (Comext) and `ert_bil_eur_a`, reformatted to CSV with values unchanged, in `sme-equipment-atlas/statistics/eurostat/` and `sme_analysis/fx_per_eur.csv`. Reused under the [Eurostat copyright notice](https://ec.europa.eu/eurostat/help/copyright-notice) (CC BY 4.0). Eurostat is not responsible for this repository or for any use of these data.
- **CEPEA.** Source: China Electronics Production Equipment Industry Association (中国电子专用设备工业协会), 行业简讯, issue as named in each row. Industry totals transcribed by hand. The bulletins circulate to the association's members; their firm-level rankings and figures are not included.
- **Company filings and announcements.** Reported figures, with short excerpts so each number can be checked, from issuers' public filings (Chinese exchange disclosures, SEC EDGAR, EDINET, DART and company websites). The documents remain their issuers' works and are not redistributed. Each source record gives the original URL and SHA-256 hash.
- **Center for Technology & Statecraft (CTS).** The 12 per-system price ranges in `sme-equipment-atlas/data/observations/market_reference_asp.json` reproduce Figure 6 of Nicholas Brown and Saif M. Khan, "DUV Immersion Lithography: The Foundation of the US AI Advantage" (CTS, September 2026), https://techstatecraft.org/duv/. They are reproduced with credit.
- **News and trade press.** Cited by title, publisher, date and URL. Facts are restated in our own words, without reproduced passages or relayed research figures. The articles are their publishers' copyright.
- **US government material.** US CBP classification rulings and Federal Register text are works of the US government.

No paid or subscription research data are included.

## Contact

Questions and corrections: Hamish Low, IAPS.
