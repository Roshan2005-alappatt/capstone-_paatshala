# MERN Expense Tracker

This is a starter MERN stack Expense Tracker app. It includes a simple Express + MongoDB API server and a React (Vite) frontend.

Folders:
- `server/` - Node.js + Express API
- `client/` - React (Vite) frontend

Quick start (PowerShell):

1. Install dependencies for server and client:

```powershell
cd 'c:/Users/S/Desktop/expense tracker/server'; npm install; cd ../client; npm install
```

2. Start MongoDB (if not using a hosted URI). On Windows, run your MongoDB service or use Docker.

3. Run server and client in separate terminals:

Server:
```powershell
cd 'c:/Users/S/Desktop/expense tracker/server'; npm run dev
```

Client:
```powershell
cd 'c:/Users/S/Desktop/expense tracker/client'; npm run dev
```

By default the client expects the API at `http://localhost:5000`. To change, set `VITE_API_URL` in `client/.env`.
