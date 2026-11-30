# TallyO — Financial Evidence Wallet (Finance Track)

**TallyO** is a mobile-first **Financial Evidence Wallet** built to help micro, small, and medium enterprises (MSMEs) turn everyday cash, mobile transfer, POS, and customer credit activity into structured, verifiable financial records—supporting cash-flow visibility, evidence reconciliation, and pre-underwriting readiness before formal lending or credit underwriting begins.

- **Live App:** `https://tally-o-lake.vercel.app`
- **Google Colab Analysis:** `https://colab.research.google.com/drive/1INptu1qgav7xjTqesNDOMtg2KQEtKu4N?usp=sharing`

---

## 1. Core Financial Problem & Context

Small and micro merchants routinely process real daily sales and outflows across cash, transfers, POS, and informal credit, yet face four practical bottlenecks when managing cash flow or preparing for financing:

1. **Fragmented & Unverified Records:** Daily sales, stock purchases, fuel/operating expenses, and stock losses are often recorded inconsistently without attached receipts or payment references.
2. **Untracked Credit & Receivables:** Credit sales to repeat customers frequently lack structured open-balance tracking and settlement follow-up.
3. **Unclear Near-Term Cash Direction:** Mixing or omitting inflows, outflows, receivables, and stock losses obscures liquidity and cash-flow run rates.
4. **Pre-Underwriting Documentation Gap:** Incomplete or unverified records create friction when merchants engage institutional finance channels.

To ground macro-level financial access context alongside MSME record gaps, our analysis incorporates **IMF Financial Access Survey (FAS)** institutional sector series (**32,482 total series**):

| Institutional Sector / Category | IMF FAS Series Count | Role in Financial Access Context |
| :--- | ---: | :--- |
| Commercial Banks | 10,342 | Core formal banking sector; typically requires verifiable records for accounts & credit |
| Credit Unions & Co-ops | 5,200 | Member-driven savings and credit institutions serving local communities & small enterprises |
| Deposit-Taking MFIs | 4,778 | Regulated microfinance institutions providing deposit and small-business credit services |
| Unclassified / Aggregate | 4,611 | Broad or multi-sector financial access series across reporting jurisdictions |
| Insurance & Other | 3,894 | Risk-protection and adjacent financial access series supporting resilience |
| Non-Deposit MFIs | 2,580 | Non-deposit credit and lending institutions supporting MSME working capital |
| **Total Coverage** | **32,482** | **Total series across tracked financial access sectors** |

---

## 2. How TallyO Works (Approach & Solution)

TallyO organizes daily financial activity around an evidence-first loop:

1. **Daily Activity Capture:** Log paid sales, credit sales, stock purchases, operating expenses, and stock losses/damages, with quiet cost-basis tracking behind items.
2. **Proof Compression & 1-Tap Verification:** Compress receipt and transfer screenshots client-side as JPEG, surface missing receipts, missing payment references, and open customer receivables, and verify records cleanly.
3. **30-Day Cash Projection & Readiness:** Compute conservative, expected net, and upside 30-day cash-flow views alongside an explainable documentation completeness and readiness indicator.
4. **Shareable Evidence Outputs:** Generate downloadable **PNG Visual Evidence Cards** and printable/HTML operational statements across **Demo Mode** and user-created **Business** workspaces.

---

## 3. Data & Analytical Workflow (Google Colab)

In **Google Colab** (`1INptu1qgav7xjTqesNDOMtg2KQEtKu4N`), we:
- Pulled and loaded the IMF Financial Access Survey (FAS) dataset and related ledger/analytical inputs.
- Inspected schema, columns, data types, missing/unclassified categories, and value distributions.
- Cleaned and aggregated institutional sector counts (**32,482 total series**) and validated cash-flow projection and completeness calculations used to inform the Finance Track presentation, impact assessment, and analytics views.

---

## 4. Project Structure & Key Files

A typical repository layout for TallyO looks like this:

```text
tallyo/
├── index.html          # Main application entry point
├── manifest.json       # Web App Manifest for installability & PWA metadata
├── sw.js               # Service Worker for offline/cache support & asset updates
├── src/                # Application UI, state, ledger/credit logic, exports & charts
├── notebooks/          # Google Colab / Python scripts for data inspection & analysis
└── docs/               # Project proposal, impact assessment & presentation materials
```

---

## 5. Honest Guardrails & Prototype Scope

- **Not a Credit Bureau Score:** Completeness and readiness indicators reflect documentation quality, reconciliation discipline, and cash-flow visibility—they are illustrative readiness indicators, **not** an official bank credit score or guaranteed loan approval.
- **Current Prototype Architecture:** The prototype uses browser storage (**IndexedDB** with fallback) and client-side JPEG compression. Production scale would add multi-device cloud sync, direct bank/payment-reference matching, and stronger tamper-evident audit trails.

---

## 6. Hackathon Submission Deliverables Mapping

This project aligns with the 10 Finance Track deliverables:

1. **Project Proposal:** Problem statement, objectives, and TallyO's capture-verify-export solution.
2. **Dataset:** IMF FAS institutional series data (32,482 total series across 6 sectors) and structured ledger/credit/proof records.
3. **Jupyter Notebook / Python Scripts:** Data pulling, inspection, cleaning, EDA, and cash-flow/completeness checks run in Google Colab.
4. **Machine Learning Model:** Tabular scoring exploration in Colab/Python where applicable, paired with transparent, explainable readiness and 30-day cash projection rules in the prototype.
5. **Interactive Dashboard:** Interactive charts and analytics views covering revenue vs. expenses, completeness, 30-day cash outlook, and IMF FAS sector counts.
6. **Working Prototype / Application:** Live mobile-first TallyO web app (`tally-o-lake.vercel.app`) with Demo & Business modes, proof compression, 1-tap verification, receivables tracking, and PNG/statement exports.
7. **GitHub Repository:** Source code, `README.md`, `manifest.json`, `sw.js`, proposal/impact docs, and clear prototype boundaries.
8. **Impact Assessment:** Evaluation of merchant cash/proof benefits, lender pre-underwriting context, IMF FAS figures, and limitations.
9. **Final Presentation:** Slide deck covering problem, approach, solution, impact, and deliverables mapping.
10. **Demo Video:** Concise walkthrough video (exported in MP4, MOV, or MKV and strictly under **10 MB**) demonstrating logging, verification, 30-day cash projection, and proof export.
