# Finova

Finova is a full-stack personal finance dashboard built with React, Vite, Express, and MongoDB.

## Local development

Requirements:

- Node.js 20 or newer
- npm
- MongoDB running locally or a MongoDB Atlas connection string

1. Install dependencies:

   ```bash
   npm run install:all
   ```

2. Copy the backend environment template:

   ```bash
   cp backend/.env.example backend/.env
   ```

   On Windows PowerShell, use `Copy-Item backend/.env.example backend/.env`.

3. Set `MONGODB_URI` and a random `JWT_ACCESS_SECRET` in `backend/.env`. Start MongoDB locally if using the local URI.

4. Start both applications:

   ```bash
   npm run dev
   ```

   Frontend: `http://localhost:5173`  
   API: `http://localhost:4000`

## Verification

```bash
npm run build
```

The production frontend is built into `frontend/dist` and, in production, is served by the Express backend.

## Deployment

See [DEPLOYMENT.md](DEPLOYMENT.md) for the complete GitHub and Render deployment procedure, environment variables, and post-deployment checks.

## GitHub

Secrets and local environment files must not be committed. Commit source code, lockfiles, templates, and deployment configuration; do not commit `node_modules`, `dist`, `.env`, or `.env.*` files (except templates such as `.env.example`).
