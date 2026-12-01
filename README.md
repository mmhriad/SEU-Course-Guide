# SEU Course Guide

[![Live Demo](https://img.shields.io/badge/Live%20Demo-GitHub%20Pages-6366f1?style=for-the-badge&logo=github)](https://mmhriad.github.io/SEU-Course-Guide/)
[![React](https://img.shields.io/badge/Frontend-React-61DAFB?style=for-the-badge&logo=react&logoColor=000)](https://react.dev/)
[![Express](https://img.shields.io/badge/Backend-Express-000000?style=for-the-badge&logo=express)](https://expressjs.com/)
[![PostgreSQL](https://img.shields.io/badge/Database-PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=fff)](https://www.postgresql.org/)

Full-stack academic resource portal for Southeast University (SEU) students — built as our **Software Design Course Project** by **Team Three Bits**.

**Live Website:** [https://mmhriad.github.io/SEU-Course-Guide/](https://mmhriad.github.io/SEU-Course-Guide/)

---

## Interface Preview

### Landing & Authentication Portal
![Landing and Sign Up Page](docs/screenshots/home-page.png)

### Student Dashboard
![Student Dashboard Overview](docs/screenshots/student-dashboard.png)

### Course Tree Mapping & Prerequisites
![Course Tree Mapping](docs/screenshots/course-tree-map.png)

### Admin Control Board
![Admin Dashboard](docs/screenshots/admin-dashboard.png)

---

## Key Features

- **Role-Based Authentication** — Student registration/login and Admin moderation portal.
- **Course Notes & Directory Manager** — Browse organized course folders, upload PDFs/documents, and review pending uploads via Admin approval.
- **Question Bank** — Upload, search, and view past Mid/Final exam papers by course code and academic year.
- **Course Tree Map** — Semester-by-semester CSE curriculum roadmap with course prerequisites.
- **Top Scholars Leaderboard & Profile Management** — Academic rankings, student profile update requests with Admin approval, and student feedback submission.

---

## Project Structure

- `seu-course-guide/` — React frontend (deployed to **GitHub Pages**)
- `seu-course-guide-backend/` — Express API + PostgreSQL integration (deployed to **Render** + **Neon**)
- `docs/screenshots/` — Application interface screenshots for documentation
- `.github/workflows/deploy-pages.yml` — Automated GitHub Pages deployment workflow
- `render.yaml` — Render deployment blueprint for the backend

---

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

GitHub Pages serves the static React frontend, while **Neon** (PostgreSQL) and **Render** (Node.js web service) host the database and backend API.

1. **PostgreSQL (Neon)**: Create a project at [neon.tech](https://neon.tech) and copy the `DATABASE_URL` connection string.
2. **Backend (Render)**: Create a Blueprint or Web Service connected to this repo (`seu-course-guide-backend`) with `DATABASE_URL` and `CORS_ORIGIN=https://mmhriad.github.io`.
3. **Frontend (GitHub Pages)**: Add `REACT_APP_API_URL` under **Settings → Secrets and variables → Actions → Variables**, set **Settings → Pages → Source** to **GitHub Actions**, and run **Deploy Frontend to GitHub Pages**.
