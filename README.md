# SkillSwap

Peer skill exchange with time credits. The app runs entirely in the browser and persists its demo data in `localStorage` under the versioned key `skillswap_data_v1`.

## Run locally

```sh
npm install
npm run dev
```

Open the local URL Vite prints (normally `http://localhost:5173/`).

## Included

- Five fictional member profiles, switchable without authentication.
- Twelve seeded skill offers and upcoming time slots.
- Marketplace search, category/level filters, cost/rating sorting, availability and self-booking restrictions.
- Ledger-derived wallet balances, booking deductions, cancellation refunds, and mentor earnings after valid completion.
- Active-booking limit, overlapping-session checks, slot locking/release, session status filters, ratings, and offer creation validation.
- Wallet history with CSV export, resettable demo data, responsive navigation, and a dashboard roll-number placeholder.

No deployment is configured. Data is browser-local and is cleared if that browser's site storage is cleared.
