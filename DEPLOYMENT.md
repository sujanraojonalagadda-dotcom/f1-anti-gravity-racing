# Deployment Guide

## 1. GitHub Setup
You just initialized the git repo. Push it to GitHub:
1. Create a new repository on GitHub.
2. Run:
   ```bash
   git remote add origin https://github.com/YOUR_USERNAME/f1-racing.git
   git branch -M main
   git push -u origin main
   ```

## 2. Deploy Backend (Render.com)
1. Sign up for [Render](https://render.com).
2. Create **New Web Service**.
3. Connect your GitHub repo.
4. Settings:
   - **Root Directory**: `server`
   - **Build Command**: `npm install`
   - **Start Command**: `node index.js`
5. Click **Create Web Service**.
6. **Copy the URL** provided (e.g., `https://f1-racing-api.onrender.com`).

## 3. Deploy Frontend (Vercel)
1. Sign up for [Vercel](https://vercel.com).
2. **Add New Project**.
3. Connect your GitHub repo.
4. Settings:
   - **Root Directory**: `client`
   - **Framework Preset**: Vite
   - **Environment Variables**:
     - Name: `VITE_SERVER_URL`
     - Value: `https://f1-racing-api.onrender.com` (The URL from Step 2)
5. Click **Deploy**.

## 4. Play!
Visit the Vercel URL to race. Share the link with friends!
