# Smart Khata AI — Deployment Guide

This guide walks you through deploying Smart Khata AI on **Vercel** (frontend + backend API) and **Render** (Python face recognition service).

---

## Prerequisites

- GitHub repo with the latest code pushed
- MongoDB Atlas cluster already set up
- Node.js 18+ (for local testing)

---

## Step 1: MongoDB Atlas — Allow All IP Addresses

1. Log in to [MongoDB Atlas](https://cloud.mongodb.com).
2. Go to **Network Access** under Security.
3. Click **Add IP Address** → **Allow Access from Anywhere** (`0.0.0.0/0`).
4. Save. This is required because Vercel's serverless functions use dynamic IPs.

---

## Step 2: Deploy Python Face Service to Render

1. Log in to [Render](https://render.com).
2. Click **New** → **Web Service**.
3. Connect your GitHub repo.
4. Render will auto-detect `render.yaml` at the repo root — confirm the settings:
   - **Name:** `smart-khata-face-service`
   - **Root Directory:** `python_face_service` (inside `Smart-Khata-AI/`)
   - **Runtime:** Python
   - **Build Command:** `pip install -r requirements.txt`
   - **Start Command:** `uvicorn app:app --host 0.0.0.0 --port $PORT`
5. Click **Deploy**. Wait for the build to finish (first build takes ~2–5 minutes).
6. Copy the service URL — it will look like `https://smart-khata-face-service.onrender.com`.

> **Free tier note:** Render free services spin down after 15 minutes of inactivity. The first face scan after idle will take ~30 seconds while it wakes up.

---

## Step 3: Deploy to Vercel

1. Log in to [Vercel](https://vercel.com).
2. Click **Add New Project** and import your GitHub repo.
3. Vercel will detect the `vercel.json` at the repo root. Leave framework detection as **Vite**.
4. Before deploying, go to **Environment Variables** and add ALL of the following:

| Variable | Value | Notes |
|---|---|---|
| `MONGODB_URI` | `mongodb+srv://...` | Your full Atlas connection string |
| `MONGO_DB_NAME` | `smart_khata_ai` | Database name |
| `GOOGLE_CLIENT_ID` | `...apps.googleusercontent.com` | From Google Cloud Console |
| `PYTHON_FACE_SERVICE_URL` | `https://smart-khata-face-service.onrender.com` | Render URL from Step 2 |
| `SMART_KHATA_PASSWORD_SETUP_TOKEN` | (random 32+ char secret) | For one-time password setup |
| `NODE_ENV` | `production` | Enables production mode |
| `VERCEL` | `1` | Tells backend to skip local Python subprocess |

5. Click **Deploy**.

---

## Step 4: Verify Deployment

1. Once Vercel deploy is complete, visit your Vercel URL.
2. Check the backend API: `https://<your-vercel-url>/api/auth/status`
   - You should see `{"user":null,"business":null}` — this means the API is live.
3. Try registering or logging in through the app UI.
4. Test face recognition — the first scan may be slow if Render is waking up.

---

## Troubleshooting

- **MongoDB connection errors:** Double-check `MONGODB_URI` is correct and `0.0.0.0/0` is in Atlas Network Access.
- **Face recognition not working:** Check that `PYTHON_FACE_SERVICE_URL` is set correctly in Vercel and the Render service is running (visit `<render-url>/health`).
- **VERCEL env var missing:** Without `VERCEL=1`, the server will try to spawn a local Python process and fail in the serverless environment.
- **Google sign-in not working:** Make sure `GOOGLE_CLIENT_ID` matches the client ID in your Google Cloud Console OAuth credentials, and your Vercel domain is added to the Authorized JavaScript origins.
