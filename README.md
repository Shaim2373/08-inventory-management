# Stockroom — Inventory Management

A responsive full-stack inventory management portfolio application.

## Features
- Inventory list with search/filter
- Create, edit and delete inventory records
- SKU, item name and quantity fields
- Backend API persistence using SQLite
- Register/login interface with bearer-token storage
- Optional API authentication enforcement
- Responsive layout and accessible status feedback

The browser UI calls the Node.js API; it does not rely on localStorage for inventory records. The browser stores only the optional session token.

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

## Authentication and storage
Authentication is optional by default. To require a valid bearer token for inventory API routes, set `AUTH_REQUIRED=true` and provide a random `SESSION_SECRET` of at least 32 characters.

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

Inventory records are stored in `data/app.sqlite`; account hashes are stored in `data/users.json`. Keep the data directory private and backed up.

## Scope
Authenticated accounts currently share the same application workspace; per-user tenant/record ownership isolation is not implemented. This is a portfolio MVP, not a production inventory SaaS. Add deployment-specific HTTPS, backups, rate limiting and operational monitoring before public production use.

## Stack
HTML · CSS · Vanilla JavaScript · Node.js · SQLite · Node test runner

## License
MIT
