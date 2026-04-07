# NeuroPuzzle MySQL Setup

This project now supports a MySQL-backed leaderboard.

## 1) Create database and table

Run the SQL script:

```sql
SOURCE server/schema.sql;
```

Or paste `server/schema.sql` into MySQL Workbench and execute.

## 2) Configure backend env

Create `server/.env` by copying `server/.env.example`.

Then update values in `server/.env`:

- `DB_HOST`
- `DB_PORT`
- `DB_USER`
- `DB_PASSWORD`
- `DB_NAME`

## 3) Install and run API server

```bash
cd server
npm install
npm start
```

Server runs at `http://localhost:4000`.

Health check:

`GET http://localhost:4000/api/health`

## 4) Frontend integration

Frontend uses:

- `POST /api/leaderboard/submit` after each completed game
- `GET /api/leaderboard` for leaderboard page
- `GET /api/leaderboard/rank/:username` for user rank

Default API base is:

`http://localhost:4000/api`

To override, set before loading `analytics.js`:

```html
<script>
  window.NP_API_BASE = 'https://your-domain.com/api';
</script>
```
