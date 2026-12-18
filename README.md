# Data-Driven Supplier Risk Classification & ERP Routing

Leakage-free purchase-order (PO) risk classification and cost-sensitive ERP routing across **777 purchase orders (2022–2024)**, built as Team Vector5's Industry 4.0 course project.

## Problem & Motivation
Static quarterly vendor scorecards miss order-level disruptions. Because unflagged PO stoppages carry asymmetric downside compared with targeted pre-shipment audits, this project models pre-shipment failure risk chronologically and maps probabilities to three ERP routing tiers.

## Leakage-Safe Methodology
- **Chronological split:** 70/15/15 time-ordered train, validation, and test partitions
- **Trailing lags:** Strict `shift(1)` vendor defect, lead-time, and risk features
- **Fold-isolated imputation:** Training-fold-only imputation to prevent leakage
- **Model selection:** 5-fold `TimeSeriesSplit` optimizing F2 (recall weighted 2x over precision)

## Held-Out Test Results (`n = 117`)
| Model | F2-Score | ROC-AUC | PR-AUC |
| :--- | :---: | :---: | :---: |
| Logistic Regression | 0.9243 | 0.8029 | 0.8855 |

- **Statistical findings:** Trailing vendor failure history predicts PO risk, whereas negotiated discounts show no statistically significant shift (`p = 0.2571`).
- **ERP routing policy:**
  - **Tier 1 (`p < 0.35`):** Auto-approve dock-to-stock release
  - **Tier 2 (`0.35–0.65`):** Mandatory pre-shipment audit
  - **Tier 3 (`p >= 0.65`):** Dual-source reallocation (lowering validation expected cost from `$79,500` at `p = 0.50` under calibrated cutoff logic)

## Repository Structure
- `notebooks/Industry_4.0_Supplier_Risk_v2.ipynb` — EDA, statistical tests, leakage-safe modeling, and evaluation
- `data/Procurement KPI Analysis Dataset.csv` — Purchase-order telemetry dataset
- `docs/Vector5_ppt.pptx` — Viva presentation deck
- `reports/figures/` — Exported figures for quick review

## Team & Attribution
Team Vector5: Harsh Kumar, Prajakta Chinavalkar, Tanmay Malhotra, Jatin Chakrabarty, and Niraj Kumar.  
My contributions: *[Add your specific ownership—e.g., leakage-safe feature/split engineering, statistical testing, threshold calibration, and repository packaging.]*

## Quickstart
```bash
git clone [https://github.com/22f3001316/industry4-supplier-risk-routing.git](https://github.com/22f3001316/industry4-supplier-risk-routing.git)
cd industry4-supplier-risk-routing
pip install -r requirements.txt
jupyter notebook notebooks/Industry_4.0_Supplier_Risk_v2.ipynb
