# 08-inventory-management

## REST API

Base URL: `http://localhost:3000`

- `GET /api/health` — service health
- `GET /api/items?q=term` — list/search records
- `GET /api/items/:id` — retrieve a record
- `POST /api/items` — create; required fields: `sku`, `name`, `quantity`
- `PATCH /api/items/:id` — partial update
- `DELETE /api/items/:id` — delete

## Run and test

Requires Node.js 20 or newer.

```bash
npm install
npm start
npm test
```

Data is persisted in a local JSON file under `data/` for development. This is not yet a production deployment: authentication, role-based authorization, rate limiting, backups and a production database must be added before exposing it publicly. Use fictional sample data only.
