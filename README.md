# Stockroom — Inventory CRUD

A responsive inventory management portfolio MVP with a Node.js API and SQLite persistence.

## Implemented
- Create, edit, delete and search inventory records
- SKU, item name and quantity fields
- Backend API persistence using SQLite
- Register/login interface and bearer-token storage
- Optional API authentication enforcement
- Responsive interface and safe text rendering

## Run locally
Requirements: Node.js 20+ and npm.

```bash
npm install
npm test
npm start
```

Open http://localhost:3000.

## API
- `GET /api/health`
- `GET /api/items?q=SKU`
- `GET /api/items/:id`
- `POST /api/items` — `{"sku":"SKU-2","name":"Keyboard","quantity":10}`
- `PATCH /api/items/:id`
- `DELETE /api/items/:id`
- `POST /api/auth/register`, `POST /api/auth/login`, `GET /api/auth/me`

## Authentication and data
Authentication is optional by default. Set `AUTH_REQUIRED=true` and a random `SESSION_SECRET` of at least 32 characters to protect inventory API routes. Records are stored in `data/app.sqlite`; password hashes are stored in `data/users.json`.

Bash:
```bash
AUTH_REQUIRED=true SESSION_SECRET="replace-with-a-random-secret-at-least-32-chars" npm start
```

PowerShell:
```powershell
$env:AUTH_REQUIRED="true"
$env:SESSION_SECRET="replace-with-a-random-secret-at-least-32-chars"
npm start
```

## Not included yet
All authenticated users currently share the same dataset; per-user record ownership/isolation is not implemented. Stock movement history, supplier/purchase workflows, low-stock notifications, barcode scanning and per-user inventory isolation. This is not a production inventory SaaS.

## Stack
HTML · CSS · Vanilla JavaScript · Node.js · SQLite · Node test runner

## License
MIT
