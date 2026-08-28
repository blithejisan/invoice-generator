# Mitu Furniture — Invoice Generator

**Phase 1 — Architecture & Data Layer.** No UI, no PDF generation yet — see
`/mnt/user-data/outputs` chat history for the full plan and remaining phases.

## What's here

- SQLite schema + migration runner (`server/db/`)
- Decimal-safe calculation engine, single source of truth for all invoice math (`shared/`)
- Invoice service: draft/confirm/cancel lifecycle with the atomic numbering transaction (`server/services/invoiceService.js`)
- 41 unit/integration tests (`tests/`)

## Setup

```bash
npm install
npm run migrate      # creates data/mitu.db and applies the schema
```

## Run the tests

```bash
npm test
```

## Reset the database

```bash
npm run reset-db      # deletes data/mitu.db and re-applies migrations from scratch
```

## Try the lifecycle by hand

```bash
node -e "
const { openDb } = require('./server/db/db');
const svc = require('./server/services/invoiceService');
const db = openDb();

const draft = svc.createDraft(db, {
  customerName: 'Anika Rahman', customerPhone: '01711223344',
  items: [{ itemName: 'Dining Table', quantity: 1, unitPrice: 25000 }],
  discount: { type: 'percentage', value: 10 },
  payment: { method: 'bKash', paidAmount: 20000, reference: 'TXN123ABC' },
});
console.log(draft);

const confirmed = svc.confirmInvoice(db, draft.id);
console.log(confirmed);
db.close();
"
```
