# Greencart (local copy)

This repository contains a simple frontend and a small Express server used for demonstration.

## Structure
- `project/` — frontend files and a small `server/` folder
- `project/server/` — Express server (uses `mysql`, `cors`)

## Quick start (server)
1. Open a terminal and go to the server folder:

```powershell
cd project\server
```

2. Install dependencies:

```powershell
npm install
```

3. Start the server:

```powershell
npm start
```

The server listens on port `5000` (endpoint: `POST /add-user`).

## Quick start (frontend)
The frontend is static HTML/CSS/JS files in the repo root and `project/`. You can open `index.html` (or other `.html` files) directly in your browser for quick testing.

## Notes
- The server expects a MySQL database connection configured in `project/server/db.js`.
- I added a `start` script to `project/server/package.json` so you can run `npm start`.
- If you'd like, I can:
  - Add a basic `README` inside `project/` with more details.
  - Add a `.env` example and instructions for DB credentials.
  - Add a GitHub Action to run a basic test or lint step.

Remote repository: `https://github.com/goodboyayush/Goodboyayush.git`
