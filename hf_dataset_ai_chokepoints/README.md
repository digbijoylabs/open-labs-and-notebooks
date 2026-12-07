---
license: mit
language:
  - en
pretty_name: Global AI Infrastructure Chokepoints Dataset (2026)
size_categories:
  - n<1K
tags:
  - geopolitics
  - semiconductors
  - supply-chain
  - economics
  - hhi
  - energy
  - critical-minerals
---

# Global AI Infrastructure Chokepoints Dataset (2026)

**Author:** Victor Brooks — Digbijoy Labs (`contact@digbijoylabs.com`)  
**Companion Monograph:** [*The Sovereign Illusion: AI, Geopolitics, and Power in an Interdependent World*](https://digbijoylabs.com/books/the-sovereign-illusion/) · [Zenodo DOI `10.5281/zenodo.24100427`](https://doi.org/10.5281/zenodo.24100427)  
**Source Repository:** https://github.com/digbijoylabs/ai-chokepoints-dataset  
**Reference Hub:** https://digbijoylabs.com/

## Dataset Summary

This dataset models geographic concentration and physical interdependence across **16 foundational industrial layers** of modern AI compute infrastructure—from EUV lithography scanners (`L01`) and multilayer Bragg optics (`L02`) to photoresists (`L03`), 300mm prime silicon wafers (`L04`), leading-edge EDA (`L05`), sub-5nm logic fabrication (`L06`), 2.5D CoWoS packaging (`L07`), High-Bandwidth Memory (`L08`), ABF substrates (`L09`), gallium/germanium and rare-earth refining (`L10`–`L11`), high-purity quartz (`L12`), large power transformers (`L13`), subsea optical fiber cables (`L14`), accelerator compiler ecosystems (`L15`), and grid-ready hyperscale power (`L16`).

### Headline Structural Finding

Across all 16 physical layers, **no single country or regional bloc holds ≥10% domestic capacity in every layer**. Using the Herfindahl–Hirschman Index ($\text{HHI} = \sum s_i^2$), 11 of 16 layers register single-region shares $\ge 65\%$, with multi-year greenfield lead times (`12`–`60` months) and `$2.5B`–`$120.0B` indicative replication capex per layer.

## Files Included

- `chokepoints_2026.csv` — Canonical 16-row tabular dataset with `shares_json`, lead times, capex estimates, suppliers, and public source citations.
- `chokepoints_2026.jsonl` — Line-delimited JSON enrichment including parsed `shares` maps, computed `hhi`, `concentration_band` (`EXTREME_CHOKEPOINT`, `HIGHLY_CONCENTRATED`, `MODERATELY_CONCENTRATED`, `DISTRIBUTED`), `top_region`, `top_share_pct`, and `single_point_of_failure` boolean.

## Methodology & Honest Estimate Disclosure

- **Indicative 2025–2026 Structural Estimates:** Regional share figures are rounded, order-of-magnitude structural estimates synthesized from public 2025–2026 corporate filings and institutional surveys (ASML Form 20-F, Carl Zeiss AG, TSMC, SK Hynix, Micron, Synopsys, Cadence, SEMI, METI Japan, USGS Mineral Commodity Summaries, IEA, Ember, Yole Group, TrendForce, Prismark, and TeleGeography).
- **Intended Use:** Structural supply-chain stress-testing, HHI concentration modeling, engineering risk analysis, and economics education. Not intended for securities valuation, trade forecasting, or real-time procurement pricing.
- **Neutral Framing:** All figures are presented descriptively to measure physical interdependence across global regions without partisan or national advocacy.
- **Corrections:** Submit sourced primary-filing corrections via GitHub issues or `contact@digbijoylabs.com`.

## Citation

```bibtex
@dataset{brooks_2026_ai_chokepoints,
  author       = {Brooks, Victor},
  title        = {Global AI Infrastructure Chokepoints Dataset (v1.0)},
  year         = {2026},
  publisher    = {Digbijoy Labs},
  url          = {https://github.com/digbijoylabs/ai-chokepoints-dataset}
}
```
