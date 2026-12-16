# REST API

Base URL: `http://localhost:3000`

- `GET /api/health` health check
- `GET /api/items?q=term` list/search
- `GET /api/items/:id` retrieve one
- `POST /api/items` create; required fields: `sku`, `name`, `quantity`
- `PATCH /api/items/:id` partial update
- `DELETE /api/items/:id` delete

Run `npm start` and `npm test`. Data persists in a local JSON file under `data/`. This is a development API: authentication, authorization, rate limiting, and production database support are not implemented yet. Do not expose it publicly as-is.
