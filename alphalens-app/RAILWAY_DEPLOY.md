# Railway Deployment Guide — AlphaLens PE

## Overview
You will create 3 things on Railway:
1. PostgreSQL database
2. Backend service (FastAPI)
3. Frontend service (React)

---

## Step 1 — Sign up and create project

1. Go to railway.app
2. Click "Login with GitHub" — authorize it
3. Click "New Project"
4. Click "Empty Project"

---

## Step 2 — Add PostgreSQL database

Inside your new project:
1. Click "New" (inside the project canvas)
2. Click "Database"
3. Click "Add PostgreSQL"
4. Wait about 30 seconds — it turns green when ready
5. Click on the PostgreSQL block
6. Click "Variables" tab
7. Find "DATABASE_URL" — click the copy icon next to it
8. SAVE THIS — you need it in Step 3

---

## Step 3 — Deploy Backend service

1. Click "New" inside the project canvas
2. Click "GitHub Repo"
3. Select your "alphalens-pe" repository
4. Click "Add variables" when it asks — we will do this next
5. Click on the new service block that appeared
6. Click "Settings" tab
7. Scroll to "Build" section — set:
   - Dockerfile Path:  Dockerfile.backend
   - Build Context:    /  (just a forward slash)
8. Click "Variables" tab
9. Add these variables one by one (click "New Variable" for each):

   DATABASE_URL    = paste the URL you copied in Step 2
   SECRET_KEY      = alphalens2024secretkey32charslong
   CORS_ORIGINS    = https://alphalens-frontend.up.railway.app

10. Click "Deploy" button

Wait for the build to finish — about 3-5 minutes.
You will see logs showing "Application startup complete" when it's ready.

---

## Step 4 — Get your backend URL

1. Click on the backend service
2. Click "Settings" tab
3. Scroll to "Networking" section
4. Click "Generate Domain"
5. Copy the URL — looks like: https://alphalens-pe-production-xxxx.up.railway.app
6. SAVE THIS — you need it for the frontend

---

## Step 5 — Deploy Frontend service

1. Click "New" inside the project canvas
2. Click "GitHub Repo"
3. Select "alphalens-pe" again
4. Click on the new service block
5. Click "Settings" tab
6. Scroll to "Build" section — set:
   - Dockerfile Path:  Dockerfile.frontend
   - Build Context:    /  (just a forward slash)
7. Click "Variables" tab
8. Add this variable:

   VITE_API_URL = https://YOUR-BACKEND-URL.up.railway.app
   (paste the backend URL from Step 4 — no trailing slash)

9. Click "Deploy"

Wait 3-5 minutes for build to finish.

---

## Step 6 — Get your frontend URL and update CORS

1. Click on the frontend service
2. Click "Settings" → "Networking" → "Generate Domain"
3. Copy the frontend URL
4. Go back to the BACKEND service → "Variables"
5. Update CORS_ORIGINS to your actual frontend URL:
   CORS_ORIGINS = https://YOUR-FRONTEND-URL.up.railway.app
6. Railway redeploys the backend automatically

---

## Step 7 — Open the app and import data

1. Open your frontend URL in browser
2. Click "Import Data" in the top navigation
3. Upload MM_Buyout_Fund_Manager_Info_Masked.xlsx
4. All charts and tables will populate from the live database

---

## Troubleshooting

If backend fails to start — check Variables tab has DATABASE_URL set correctly.
If frontend shows blank page — check VITE_API_URL matches your backend URL exactly.
If charts show no data — go to Import Data page and re-upload the Excel file.
