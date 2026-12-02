# Game Search App (Eneba-style)

A game search app styled after the Eneba storefront. A React and TypeScript client searches a small game catalogue served by an Express API with SQLite. This is a practice project and is not affiliated with Eneba.

![Search page with four game cards](docs/screenshot.png)

## Features

- Search games by title or description.
- Game cards with platform, region, price and discount.
- Loading state, result count and a responsive layout.
- The database creates and fills itself with sample games on first start.

## Tech stack

| Part | Tools |
|---|---|
| Client | React 19, TypeScript, Vite, Tailwind CSS 4, TanStack Query |
| Server | Node.js, Express 4, SQLite (better-sqlite3) |

## Running locally

Use Node.js 20 or 22. The pinned `better-sqlite3` version failed to install on Node 24.

**Server:**

```bash
cd server
npm install
npm run dev
```

with a `server/.env` file:

```
PORT=3000
```

**Client:**

```bash
cd client
npm install
npm run dev
```

with a `client/.env` file:

```
VITE_BACKEND_URL=http://localhost:3000
```

Then open http://localhost:5173.

## API

| Method | Endpoint | Description |
|---|---|---|
| GET | `/list` | All games |
| GET | `/list?search=<query>` | Games matching the query |
| GET | `/api/health` | Server status |
