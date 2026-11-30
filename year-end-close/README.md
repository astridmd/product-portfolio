# Year-End Close Cockpit (prototype)

A single-file prototype of a country-agnostic year-end close engine and a CPA cockpit.
It was built for a product case study. All data is made-up sample data, and nothing connects to a real ledger.

## What it shows
- **Close engine:** reconcile and substantiate (balance tie-out plus item completeness), cut-off checks, adjustments, four-eyes sign-off, versioned close record, roll-forward.
- **Account rule:** an account passes only when its balance ties and no item exception is open.
- **Item statuses:** Unbooked, Amount differs, Wrong period, Duplicate, Unsupported, Matched.
- **Client account mapping:** AI-suggested mapping to canonical account types. Above 90% confidence can be bulk-accepted; the CPA always confirms.
- **Country configuration:** versioned data (charts, tolerances, sign-off rules), separate from the engine logic.
- **Cockpit tabs:** Portfolio, Cockpit, Import, Data Model.

## Run it
Open `index.html` in a browser. No build step. On the portfolio site it is published at `/year-end-close/`.

## Test it
```bash
npm install
npm test
```
`tests/engine-test.js` checks the engine logic. `tests/ui-smoke.js` loads the page in jsdom and clicks through the main flows.

## Notes
- The "AI" suggestions are scripted sample values, not a live model.
- Amounts, clients and account codes are illustrative.
