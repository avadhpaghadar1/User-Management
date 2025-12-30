# Mini User Management System (MERN)

Backend Developer Intern Assessment — Purple Merit Technologies.

## Overview
Full-stack User Management System with authentication, role-based authorization (admin/user), and user lifecycle management (activate/deactivate).

## Tech Stack
- Backend: Node.js, Express
- Database: MongoDB Atlas (Mongoose)
- Auth: JWT (Bearer token)
- Password hashing: bcrypt
- Validation: zod
- API Docs: Swagger UI
- Frontend: React (Vite), React Router, Axios
- Notifications: react-hot-toast
- Testing: Jest + Supertest (+ mongodb-memory-server)

## Repo Structure
- `backend/` Express API
- `frontend/` React app

## Setup (Local)

### 1) Backend
From `backend/`:

1. Install deps
   - `npm install`

2. Create `backend/.env` (do NOT commit). Example variables:
   - `PORT=5000`
   - `MONGODB_URI=<your MongoDB Atlas URI>`
   - `JWT_SECRET=<long random secret>`
   - `JWT_EXPIRES_IN=7d`
   - `CORS_ORIGIN=http://localhost:5173`

3. (Optional) Seed an admin user
   - Set in `.env`:
     - `SEED_ADMIN_EMAIL=admin@example.com`
     - `SEED_ADMIN_FULLNAME=Admin User`
     - `SEED_ADMIN_PASSWORD=StrongPass1`
   - Run: `npm run seed`

4. Run API
   - Dev: `npm run dev`
   - Prod: `npm start`

5. API Health
- `GET http://localhost:5000/health`

6. Swagger UI
- `http://localhost:5000/api/docs`

### 2) Frontend
From `frontend/`:

1. Install deps
   - `npm install`

2. Create `frontend/.env` (do NOT commit)
   - `VITE_API_BASE_URL=http://localhost:5000`

3. Run
   - `npm run dev`

## Environment Variables (List Only)
Backend (`backend/.env`):
- `PORT`
- `NODE_ENV`
- `MONGODB_URI`
- `JWT_SECRET`
- `JWT_EXPIRES_IN`
- `CORS_ORIGIN`
- `SEED_ADMIN_EMAIL` (optional)
- `SEED_ADMIN_FULLNAME` (optional)
- `SEED_ADMIN_PASSWORD` (optional)

Frontend (`frontend/.env`):
- `VITE_API_BASE_URL`

## API Endpoints
Base URL: `/api`

### Auth
- `POST /auth/signup`  
  Request: `{ "fullName": "...", "email": "...", "password": "..." }`  
  Response: `{ "token": "...", "user": { ... } }`

- `POST /auth/login`  
  Request: `{ "email": "...", "password": "..." }`  
  Response: `{ "token": "...", "user": { ... } }`

- `GET /auth/me` (protected)

- `POST /auth/logout`

### User
- `GET /users/me` (protected)
- `PUT /users/me` (protected) — update full name/email
- `PUT /users/me/password` (protected) — change password

### Admin
- `GET /admin/users?page=1&limit=10` (admin-only)
- `PATCH /admin/users/:id/activate` (admin-only)
- `PATCH /admin/users/:id/deactivate` (admin-only)

## Testing
From `backend/`:
- Unit/integration tests: `npm test`
- Smoke check (API flow + response shapes): `npm run smoke`

## Deployment Notes
- Backend: Render/Railway (set `MONGODB_URI`, `JWT_SECRET`, `CORS_ORIGIN`)
- Frontend: Vercel/Netlify (set `VITE_API_BASE_URL` to backend URL)
- DB: MongoDB Atlas

## Security Note
Your message included a MongoDB Atlas connection string with credentials. Treat it as compromised:
- Move it to `backend/.env` only
- Rotate the DB user password in Atlas before submitting
