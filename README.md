<div align="center">
  <img src="docs/logo.svg" alt="Ghost SIM Hunter Logo" width="96" />
  <h1>Ghost SIM Hunter — Zero-Revenue Active SIMs</h1>
  <p>
    <strong>3-Layer OSS/BSS Telecom Revenue Assurance &amp; RAN Spatial Analytics MVP (MTN Hackathon) that reconciles record-level entitlements and surfaces unbilled active SIMs for forensic review.</strong>
  </p>

  <p>
    <img src="https://img.shields.io/badge/Python-3.10%2B-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python 3.10+" />
    <img src="https://img.shields.io/badge/Starlette-Uvicorn%20%2B%20SQLite-121212?style=for-the-badge" alt="Starlette & SQLite" />
    <img src="https://img.shields.io/badge/Guardrail-Recommend--Only%20(Zero%20Customer%20Impact)-10b981?style=for-the-badge" alt="Recommend-Only" />
    <img src="https://img.shields.io/badge/Synthetic%20Precision%40100-100.0%25-ffcc00?style=for-the-badge" alt="Synthetic Precision@100: 100.0%" />
    <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-blue?style=for-the-badge" alt="MIT License" /></a>
  </p>

  <p>
    <a href="#-screenshots">Screenshots</a> •
    <a href="#-three-layer-architecture">Architecture</a> •
    <a href="#-synthetic-benchmark-scorecard">Benchmark</a> •
    <a href="#-getting-started">Getting Started</a> •
    <a href="SPEC_AND_DEMO_GUIDE.md">Demo Guide</a>
  </p>
</div>

---

## What Is Ghost SIM Hunter?

Telecom operators lose **1–5% of annual revenue** to unbilled network usage ("revenue leakage"). However, a naive threshold report looking for `Active Usage > X AND Direct Revenue == R0` produces massive false positives because thousands of legitimate SIMs show `R0.00` direct revenue in a 30-day window due to:
1. **Multi-month / Rollover Prepaid Bundles** bought in an earlier billing period.
2. **Enterprise Pooled / Master Accounts** where child SIM usage bills to `CORP-MASTER-*`.
3. **Whitelisted Zero-Rated Public/Educational APNs** (`mtn.zero.edu`).
4. **Delayed Billing Cycles / Grace Windows** where valid usage has not yet settled on an invoice.

**Ghost SIM Hunter** replaces naive thresholds with a 4-step analyst workbench (**Connect Dataset → Review Data Quality → Run Detection → Investigate Cases**) powered by record-level entitlement reconciliation (`ledger-v2`), peer-relative risk scoring, RAN Cell-ID hotspot clustering, and durable SQLite case management—operating strictly in **recommend-only** mode.

---

## 📱 Screenshots

<table>
  <tr>
    <td align="center" width="50%">
      <img src="docs/screenshots/01-data-quality.png" alt="Step 2 Data Quality and Reconciliation Gate" width="100%" /><br />
      <sub><strong>Data Quality &amp; Reconciliation Gate</strong> — Validates 90,000 daily CDRs, unmatched SIMs &amp; tariff assumptions</sub>
    </td>
    <td align="center" width="50%">
      <img src="docs/screenshots/02-detection-queue.png" alt="Prioritized Investigation Queue and Telemetry KPIs" width="100%" /><br />
      <sub><strong>Investigation Queue</strong> — Separates model Estimated Opportunity from analyst-verified ZAR outcomes</sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <img src="docs/screenshots/03-case-forensics.png" alt="5-Point Forensic Case Inspector Slide-Over" width="100%" /><br />
      <sub><strong>5-Point Forensic Inspector</strong> — Record-level coverage breakdown, deviation indicators &amp; FMS recommendations</sub>
    </td>
    <td align="center" width="50%">
      <img src="docs/screenshots/04-cell-hotspots.png" alt="RAN Cell-ID Spatial Clustering Hotspots" width="100%" /><br />
      <sub><strong>RAN Cell-ID Hotspots</strong> — Clusters unbilled traffic by tower to spot SIM Box bypass &amp; provisioning faults</sub>
    </td>
  </tr>
</table>

---

## 🏗️ Three-Layer Architecture

```mermaid
flowchart LR
  Inputs["Subscriber + Daily Usage + Billing CSV/Parquet"] --> L1["Layer 1: Ingestion Quality Gate & Record-Level Ledger (ledger-v2)"]
  L1 --> L2["Layer 2: Peer-Relative Anomaly Scoring & Deviation Indicators"]
  L2 --> L3["Layer 3: 5-Point Forensic Audit & SQLite Case Store"]
  L3 --> UI["Starlette Web Workbench & RAN Cell Hotspots"]
```

1. **Layer 1 — Record-Level Coverage Ledger (`src/reconciliation.py`, `src/ingestion.py`)**:
   - Validates `subscriber`, `usage`, and `billing` tables for duplicates, invalid `YYYY-MM-DD` dates, usage before activation, unmatched `sim_id`s, and 31-day window limits.
   - Evaluates usage **day-by-day and row-by-row**: splits mixed APN traffic (`mtn.zero.edu` vs paid APNs), consumes rollover bundles strictly inside `[entitlement_valid_from, entitlement_valid_to]`, applies parent enterprise allocations, and separates `pending_billing_zar` (grace window) and `missing_billing_evidence_zar` from mature `estimated_opportunity_zar`.
2. **Layer 2 — Peer-Relative Anomaly Scoring & Deviation Indicators**:
   - Scores behavioral and spatial features (`unbilled_retail_zar`, `total_data_mb`, `total_voice_mins`, `avg_night_ratio`, `max_unique_destinations`, `max_distinct_imeis`, `cell_concentration_index`, `cell_zero_rev_density`).
   - Outputs an uncalibrated **Risk Score (`/ 100`)** and standardized positive **Deviation Indicators** (`deviation_indicator_1..3`), ranking cases by `Priority Score = Estimated Opportunity (ZAR) × (Risk Score / 100)`.
3. **Layer 3 — 5-Point Forensic Audit & SQLite Case Store (`src/case_store.py`)**:
   - Audits **HLR/OCS sync**, **APN/Tariff eligibility**, **Device/IMEI rotation**, **Cell ID / Night usage profile**, and **Entitlement / Billing completeness**.
   - Tracks analyst workflow states (`NEW`, `INVESTIGATING`, `CONFIRMED_LEAKAGE`, `DISMISSED_BENIGN`) in `data/cases.sqlite3` with optimistic version checks.

---

## 📊 Synthetic Benchmark Scorecard

> **Disclaimer:** *Synthetic benchmark results — not validated production accuracy.* Evaluated on a controlled 3,000-SIM × 30-day dataset (`90,000` daily CDRs containing `180` injected leakage SIMs across 5 archetypes and `300` benign `R0 direct revenue` negative controls). Uploaded datasets hide accuracy claims when ground-truth labels are absent.

| Evaluation Metric (Top-100 Daily Queue) | Ghost SIM Hunter (`ledger-v2`) | Naive `R0 Revenue` Baseline | Improvement |
| --- | --- | --- | --- |
| **Precision@100 (Synthetic Benchmark)** | **100.0%** (100 / 100) | **23.0%** (23 / 100) | **+77.0 pts (4.3× higher)** |
| **Benign Look-Alike Share @100** | **0 SIMs (0.0%)** | **77 SIMs (77.0%)** | **100% False-Positive Elimination** |
| **Recall@100** (of 180 Ghost SIMs) | **55.6%** | **12.8%** | **+42.8 pts** |
| **Share of Leakage Value @100** | **68.0%** | **21.1%** | **+46.9 pts value concentration** |
| **Top-100 Mature Estimated Opportunity** | **R 443,005 / 30d** | — | Valued at `R0.29/MB`, `R1.20/min`, `R0.50/SMS` |

---

## 📁 Project Structure

```text
ghost-sim-hunter/
├── server.py                  # Starlette / Uvicorn interactive web workbench (127.0.0.1:8501)
├── app.py                     # Streamlit alternative sharing DatasetStore & CaseStore
├── run_pipeline.py            # CLI synthetic benchmark runner & scorecard generator
├── SPEC_AND_DEMO_GUIDE.md     # Specification & 3-minute hackathon judge walkthrough
├── docs/                      # Roadmap, ADR decision log, changelog & case management guide
├── src/
│   ├── ingestion.py           # CSV/Parquet parser & cross-table quality validator
│   ├── reconciliation.py      # Record-level ledger-v2, risk score & deviation indicators
│   ├── dataset_store.py       # Content-addressed SQLite dataset store
│   ├── case_store.py          # Durable SQLite case workflow & verified outcome store
│   ├── sample_data.py         # 4-SIM edge-case validation fixtures (EXAMPLE-A..D)
│   ├── schema.py              # Tariff constants, leakage archetypes, cell & APN catalogs
│   ├── pure_engine.py         # Synthetic benchmark generator & evaluation wrapper
│   └── dashboard.html         # 4-step analyst workbench & slide-over forensic inspector
└── tests/                     # 26 unit & API integration tests
```

---

## 🚀 Getting Started

### Prerequisites
- **Python 3.10+**

### 1. Clone, Install & Launch Workbench
```bash
git clone https://github.com/KevinAsanda/ghost-sim-hunter.git
cd ghost-sim-hunter
python -m pip install -r requirements.txt
python server.py
```
Open **[http://127.0.0.1:8501](http://127.0.0.1:8501)** and click **Load 3,000-SIM Synthetic Benchmark** or **Load 4-SIM Edge-Case Sample**.

### 2. Run Automated Tests & CLI Benchmark
```bash
python -m unittest discover -s tests -v
python run_pipeline.py
```

> See [`SPEC_AND_DEMO_GUIDE.md`](SPEC_AND_DEMO_GUIDE.md) and [`docs/CASE_MANAGEMENT.md`](docs/CASE_MANAGEMENT.md) for full documentation.

---

## 📄 License

Distributed under the **MIT License**. See [`LICENSE`](LICENSE) for details.
