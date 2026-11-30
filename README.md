# AlgoVisualizer

Interactive algorithm visualizer built with a **React (Vite)** client and a **Node/Express** API.

**Live App:** https://algo-visualizer-gules-sigma.vercel.app

## Tech Stack
- **Frontend (`client/`)**: React 19, Vite, React Router
- **Backend (`server/`)**: Node.js, Express 5, CORS

## Project Structure
```text
├── client/          # React + Vite frontend
│   ├── src/
│   ├── vercel.json  # SPA routing rewrite for Vercel
│   └── .env.example
├── server/          # Express API
│   ├── data/
│   ├── routes/
│   └── index.js
└── render.yaml      # Render service blueprint for server/
```

## Run Locally

Start the backend API (`http://localhost:5001`):
```bash
cd server
npm install
npm run dev
```

Start the frontend (`http://localhost:5173`):
```bash
cd client
npm install
npm run dev
```

By default, the client connects to `http://localhost:5001`. To override it locally, copy `client/.env.example` to `client/.env` and set `VITE_API_URL`.

## API Endpoints
- `GET /api/health` — Health check (`{ "ok": true }`)
- `GET /api/algorithms` — List of algorithms with summary metadata
- `GET /api/algorithms/:id` — Full details for a specific algorithm

## Deployment

- **Backend (Render)**: Deployed from `server/` (`npm install` / `npm start`, health check `/api/health`) via [render.yaml](render.yaml).
  - Live API: `https://algovisualizer-lv8i.onrender.com`
- **Frontend (Vercel)**: Deployed from `client/` (`npm run build`, output `dist`) with SPA fallback in [client/vercel.json](client/vercel.json) and `VITE_API_URL` set to the Render API URL.
  - Live App: https://algo-visualizer-gules-sigma.vercel.app
