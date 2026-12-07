---
title: Digbijoy Systems Lab
emoji: 🔬
colorFrom: gray
colorTo: slate
sdk: gradio
sdk_version: "5.25.0"
app_file: app.py
pinned: false
license: mit
short_description: Double-Charge Bench, AI Chokepoints HHI, ISO 8583 & COMP-3 Lab
---

# Digbijoy Systems Lab (Interactive Workbench)

**Authors:** Jay Thorne & Victor Brooks — Digbijoy Labs (`contact@digbijoylabs.com`)  
**Reference Hub:** https://digbijoylabs.com/

This interactive Gradio Space bundles three live engineering workbenches from Digbijoy Labs:

1. **Double-Charge Bench v1.1 Explorer (Jay Thorne)** — Filter verified model results across 23 payment/wire/refund/shipment retry traps and inspect the `12/12 -> 0/12` tool-error contract experiment (`H01`/`H02` vs `H09`/`H10`).
2. **AI Supply-Chain Chokepoints HHI & Disruption Simulator (Victor Brooks)** — Inspect all 16 physical AI supply-chain layers (`L01`–`L16`), Herfindahl–Hirschman Index (HHI) concentration scores, single-region disruption impact, and autarky tests.
3. **ISO 8583 Bitmap / DE 39 & COBOL `COMP-3` Live Decoder (Jay Thorne)** — Parse 16- or 32-char ISO 8583 hex bitmaps, look up DE 39 retry-safety postures, and encode/decode exact COBOL `COMP-3` packed decimals via Python `decimal.Decimal` (for IBM Z 4HRA MSU estimation, see the CLI/Python package in `iso8583-comp3-inspector`).
