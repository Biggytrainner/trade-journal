# MIDAS JOURNAL — v0.1 Starter

A responsive, iPhone-friendly trading journal starter for BTC, Gold and Crypto.

## Included in this version
- Dark terminal UI (black / green)
- Manual trade entry for Long/Short, Scalping/Swing
- P&L calculation: price difference × quantity − fees − funding/swap
- Win rate, profit factor, expectancy, average win/loss and equity curve
- Market and setup breakdown
- Psychology / daily review notes
- CSV import (generic header mapping; broker exports may need column mapping)
- JSON backup and CSV export
- Local browser storage

## Important current limitations
This starter is usable for manual journaling and CSV import. It is **not yet connected** to Firebase, Binance API or MT5 live sync. Those integrations require your Firebase project and a secure backend deployment. Do not put exchange API secrets in browser code.

## Run locally
You can open `index.html` in a modern browser. For PWA/service-worker hosting and Firebase, use HTTPS hosting. On iPhone, open the hosted URL in Safari and choose Share → Add to Home Screen.

## Firebase setup (next integration step)
1. Create a Firebase project at https://console.firebase.google.com/.
2. Register a Web App and enable Authentication (Email/Password) and Cloud Firestore.
3. Deploy Firestore rules so each authenticated user can read/write only `users/{uid}/trades` and `users/{uid}/notes`.
4. Add Firebase Web SDK initialization to the frontend (the Web config is public project metadata; secure it with Auth and rules).
5. Replace local repository functions with Firestore reads/writes and add offline persistence.

Suggested Firestore layout:
- `users/{uid}/trades/{tradeId}`
- `users/{uid}/notes/{noteId}`
- `users/{uid}/settings/profile`

## Binance Futures integration architecture
Never call Binance signed endpoints directly from the browser. Deploy a backend (Firebase Cloud Functions 2nd gen or Cloud Run) and store `BINANCE_API_KEY` and `BINANCE_API_SECRET` in Secret Manager. Use read-only API credentials with withdrawals and trading permissions disabled. Backend fetches account trades/income/funding and normalizes fills into journal records. Add idempotency keys based on exchange + symbol + tradeId so sync does not duplicate records.

Suggested collections:
- `users/{uid}/connections/binance` (store status and masked key only; never secret)
- `users/{uid}/syncRuns/{runId}`

## MT5 integration architecture
MT5 has no universal browser API for all brokers. First export Account History as CSV/HTML from MT5 and import it here. For automatic sync later, use a small MT5 Expert Advisor / terminal bridge on a trusted VPS that sends closed deals to an authenticated HTTPS endpoint. Keep broker credentials out of the web app.

## P&L assumptions
- Linear price P&L: `(exit - entry) × quantity` for Long; reversed for Short.
- Fees and funding/swap are entered as USD amounts and subtracted.
- For inverse contracts, contract multipliers, FX conversion, partial closes and multi-fill aggregation need exchange-specific handling before treating the result as authoritative.
- The current CSV importer is generic. Verify imported fields and totals against the exchange/broker statement.

## Next production milestones
1. Firebase Auth + Firestore sync + user-scoped security rules.
2. Binance Futures backend sync with read-only key, pagination, funding/commission reconciliation and duplicate protection.
3. MT5 CSV templates for Exness/XM, then optional MT5 bridge.
4. Advanced analytics: R-multiple, drawdown, session/time-of-day, setup/mistake tags, partial close grouping.
5. PWA service worker, app icons, automated tests and deployment.
