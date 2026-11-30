# TallyO
Prepare. Prevent. Prove. A static, offline-capable PWA: HTML, CSS and vanilla JS only.

## Run
Serve this folder over HTTP (service workers do not work from file://):
`python3 -m http.server 8080`, then open http://localhost:8080/home.html and use "Install" / "Add to Home Screen".

## Deploy
Upload the folder to GitHub Pages, Netlify or Vercel. No build step.

## Architecture
- Six self-contained pages. Each inlines the same shared design system and core (storage repository, domain rules, UI helpers).
- Storage: IndexedDB `tallyo` v2 (meta, products, txns, payments, moves, passports) behind a `Repo` object, so it can later be swapped for an API.
- Data flow: forms call `postTxn`/`addPay`/`voidTxn` -> stores -> `load()` derives paid/due/status -> `M()` metrics and `C()` completeness -> pages render.
- Costing: weighted average; each sale keeps its own unit cost. Overselling is blocked. Corrections are reversals.
- Data is local to this browser. No cloud sync, no passwords, no accounts.

## Known limitations
Amounts are stored as JavaScript numbers, not integer kobo. Transactions are corrected by void-and-re-enter, not in-place edit. Supporting documents are text references, not uploaded files. Store names differ from the spec's schema. No notification or theme preferences. The demo replaces the workspace rather than living beside it. PNG icons are not included.

## Intelligence layer
PREP/INTEL/UPC/stockFlags in the shared core derive every alert (overdue and upcoming bills, cash cover, slow-moving and expiring stock, thin margins, expense pressure, record gaps) from stored records. Each finding is labelled Recorded fact, Calculated metric, Potential risk, Estimated outlook or Missing information, and links to its supporting records. Nothing is forecast; estimates use past averages and say so.
