# Explainable ML for Risk-Based Software Vulnerability Prioritization

Empirical benchmark comparing **TreeSHAP**, **KernelSHAP**, **LIME**, and **Permutation Feature Importance (PFI)** on risk-based vulnerability prioritization across **109,775 CVEs** (2023–2025).

## Datasets Used
- **NIST NVD JSON 2.0 Feeds (2023–2025):** CVE metadata and CVSS v3.x attributes
- **FIRST EPSS:** Daily 30-day exploitation probability scores
- **CISA KEV Catalog:** Confirmed active-exploitation ground truth

## Key Findings (2025 Temporal Holdout, N = 41,423 CVEs)
- **XGBoost** achieved **0.9476 ROC-AUC** and **0.1806 F1** (vs. **0.8664 ROC-AUC** for Logistic Regression).
- **TreeSHAP** generated 1,000 local explanations in **0.622 s** with deterministic top-5 stability (**1.000 Jaccard**).
- **LIME** required **146.80 s** per 1,000 CVEs and showed substantial seed variance (**0.361 ± 0.169 Jaccard**).

## Quick Start
```bash
pip install -r requirements.txt
python xai_vuln_experiment.py
