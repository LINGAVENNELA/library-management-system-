# Library Management (Single-folder MERN Starter)

## What this is
A minimal unified MERN starter where backend (Express + MongoDB) and frontend (React + Vite) live inside one repository.

This package includes:
- Backend API with Users and Books (seed endpoint for admin)
- React frontend (client/) with starter App and Tailwind-ready setup
- README with PowerShell instructions

## Quick start (PowerShell on Windows)
1. Unzip to Desktop (or wherever you like).
2. Open PowerShell and navigate:
```powershell
cd ~/Desktop/library-management
```
3. Install root dev dependencies (concurrently + nodemon) and backend deps:
```powershell
npm install
```
4. Install client deps:
```powershell
cd client
npm install
cd ..
```
5. Copy `.env.example` to `.env` and adjust:
```powershell
copy .env.example .env
```
6. Seed admin user (start server first or call endpoint later):
```powershell
npm run server
# in browser: http://localhost:5000/api/users/seed-admin
```
7. Start full dev (opens server + client):
```powershell
npm run dev
```

Backend runs on port 5000. Frontend on port 5173.

## Notes
- This is a starter template. Expand models, validation, auth middleware, and frontend pages as needed.
- If you want the prebuilt UI polished (DaisyUI theme, charts, etc.), tell me and I will extend the client.
