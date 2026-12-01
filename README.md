# SEU Course Guide (Software Design Course Project)

Full-stack academic portal built with **React** (`seu-course-guide`), **Node.js / Express** (`seu-course-guide-backend`), and **PostgreSQL**.

## Project Structure

- `seu-course-guide/` — React frontend (deployed to **GitHub Pages**)
- `seu-course-guide-backend/` — Express API + PostgreSQL integration (deployed to **Render** + **Neon**)
- `.github/workflows/deploy-pages.yml` — Automated GitHub Pages deployment workflow
- `render.yaml` — Render deployment blueprint for the backend

## Local Development

### 1. Backend (`seu-course-guide-backend`)
```bash
cd seu-course-guide-backend
cp .env.example .env   # Fill in your PostgreSQL credentials
npm install
npm start
```

### 2. Frontend (`seu-course-guide`)
```bash
cd seu-course-guide
npm install
npm start
```
By default, the frontend connects to `http://localhost:5000`. Override via `REACT_APP_API_URL` in `seu-course-guide/.env`.

---

## Hosting from GitHub

GitHub Pages serves the static React frontend, while **Neon** (free PostgreSQL) and **Render** (free Node.js web service) host the database and backend API.

### Step 1: Push to GitHub
Create a new repository on GitHub, then push:
```bash
git remote add origin https://github.com/<your-username>/<your-repo>.git
git push -u origin main
```

### Step 2: Set Up PostgreSQL on Neon
1. Create a free project at [neon.tech](https://neon.tech).
2. Copy the PostgreSQL `DATABASE_URL` connection string.

### Step 3: Deploy Backend on Render
1. Go to [render.com](https://render.com) -> **New +** -> **Web Service** (or **Blueprint** using `render.yaml`) and connect your GitHub repository.
2. Set:
   - **Root Directory**: `seu-course-guide-backend`
   - **Build Command**: `npm install`
   - **Start Command**: `npm start`
3. Add environment variables:
   - `DATABASE_URL` = your Neon connection string
   - `CORS_ORIGIN` = `https://<your-username>.github.io`
4. Copy your deployed Render backend URL (e.g. `https://seu-course-guide-backend.onrender.com`).

### Step 4: Enable GitHub Pages
1. In your GitHub repo, go to **Settings -> Secrets and variables -> Actions -> Variables**.
2. Add a repository variable:
   - Name: `REACT_APP_API_URL`
   - Value: your Render backend URL (e.g. `https://seu-course-guide-backend.onrender.com`)
3. Go to **Settings -> Pages** and set **Source** to **GitHub Actions**.
4. Push to `main` (or re-run the **Deploy Frontend to GitHub Pages** workflow in the **Actions** tab).
