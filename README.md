# Workforce Management System

**Workforce and resource planning — scheduling, attendance, budgets, and demand (PCP) in one web app.**

<p align="center">
  <img src="frontend/public/logo.png" alt="Workforce Management System logo" width="96" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/React-19-00ffc6?style=for-the-badge&logo=react&logoColor=00ffc6&labelColor=0d1117" alt="React 19" />
  <img src="https://img.shields.io/badge/TypeScript-Vite-00ffc6?style=for-the-badge&logo=typescript&logoColor=00ffc6&labelColor=0d1117" alt="TypeScript Vite" />
  <img src="https://img.shields.io/badge/Express-API-00ffc6?style=for-the-badge&logo=express&logoColor=00ffc6&labelColor=0d1117" alt="Express" />
  <img src="https://img.shields.io/badge/MongoDB-Mongoose-00ffc6?style=for-the-badge&logo=mongodb&logoColor=00ffc6&labelColor=0d1117" alt="MongoDB" />
  <img src="https://img.shields.io/badge/Zustand-State-00ffc6?style=for-the-badge&labelColor=0d1117" alt="Zustand" />
</p>

## Overview

A full-stack web app for enterprise-style workforce management. The React frontend and Express API share this monorepo. People sign in with role-based access, then work across projects, tasks, HR, timesheets, attendance, budgets, reports, and a workforce-demand PCP module. Implementation status against the internal requirements list is tracked in [docs/MODULE_MAP.md](./docs/MODULE_MAP.md). The requirements outline is in [docs/SOW.md](./docs/SOW.md).

## Features

- **Auth and access** — login, JWT-protected routes, role guards, and an in-app theme sync
- **Executive dashboard** — KPI cards, workforce / attendance / timesheet charts, and PDF export (optional email of the report)
- **Projects and tasks** — project list and detail, task scheduling, drag-and-drop (dnd-kit), risks, and issues
- **Resource planning** — resource views and assignee suggestions / capacity helpers from the API
- **HR** — employee directory and profiles, skills, leave, assignments, and performance cards
- **Timesheets and attendance** — submission, approval-related flows, and attendance tracking
- **Budgets and reports** — budget records, cost helpers, and report endpoints
- **PCP (workforce demand planning)** — request intake, lists, detail, approval queue, revisions, executive dashboard, AI insights, assistant, and admin pages
- **In-app assistant** — chatbot UI backed by an optional Groq API key on the server
- **Documents, notifications, and audit logs** — upload/download documents, notification inbox, and audit log API
- **Responsive shell** — sidebar navigation filtered by system and PCP roles

## Tech stack

| Layer | Technology |
|-------|------------|
| Frontend | React 19, TypeScript, Vite, Tailwind CSS 4, Zustand, React Router 7, Recharts, dnd-kit, jsPDF, Lucide |
| Backend | Node.js, Express, Mongoose, JWT (`jsonwebtoken`), bcryptjs, Nodemailer |
| Database | MongoDB (URI configured via env; example database name `workforce_management`) |
| AI (optional) | Groq, used by the in-app assistant |

## Project structure

```
├── docs/
│   ├── SOW.md
│   └── MODULE_MAP.md
├── backend/
│   ├── server.js / app.js / api/index.js
│   ├── routes/              # auth, employees, attendance, pcp, CRUD, dashboard
│   ├── models/ services/ middleware/ repositories/
│   └── .env.example
├── frontend/
│   ├── src/pages/           # Dashboard, projects, HR, PCP, …
│   ├── src/components/
│   ├── src/stores/
│   ├── public/logo.png
│   └── .env.example
└── package.json             # Root scripts: install:all, dev, build
```

## Getting started

```bash
npm run install:all

cp backend/.env.example backend/.env
cp frontend/.env.example frontend/.env   # optional; leave VITE_API_URL empty to use the Vite proxy

npm run dev
```

- Frontend: [http://localhost:5173](http://localhost:5173) (proxies `/api` to the backend)
- Backend API: [http://localhost:3001](http://localhost:3001) (`/api/...`)

```bash
npm run build                 # frontend production build
cd backend && npm start       # API without watch
cd backend && npm run test:db
```

Demo seeding is **disabled by default**. To load sample data later, set `ALLOW_SEED` in `backend/.env` and run:

```bash
cd backend && npm run seed
```

## Environment variables

Names only. Copy the example files and set values locally. Never commit secrets.

**Backend (`backend/.env`)**

| Name | Used for |
|------|----------|
| `MONGODB_URI` | MongoDB connection string |
| `FRONTEND_URL` | CORS origin(s), comma-separated |
| `PORT` | API port in local dev (host platforms may set this) |
| `FORCE_PUBLIC_DNS` | Workaround if `mongodb+srv` DNS fails on Windows |
| `JWT_SECRET` | JWT signing secret (required in production) |
| `JWT_EXPIRES` | Token lifetime |
| `SMTP_HOST` | Optional SMTP for dashboard PDF email |
| `SMTP_PORT` | SMTP port |
| `SMTP_SECURE` | SMTP TLS flag |
| `SMTP_USER` | SMTP username |
| `SMTP_PASS` | SMTP password |
| `SMTP_FROM` | SMTP from address |
| `GROQ_API_KEY` | Optional in-app assistant |
| `GROQ_MODEL` | Optional Groq model name |
| `ALLOW_SEED` | Enables the seed script when set |

`NODE_ENV` and `VERCEL` may be set by the host; they are not required in the example file for local work.

**Frontend (`frontend/.env`)**

| Name | Used for |
|------|----------|
| `VITE_API_URL` | API base URL. Leave empty in local dev to use the Vite `/api` proxy to `http://localhost:3001`. |

## Author

**Moaz Munawar**

- Portfolio: [moazmalik.com](https://moazmalik.com)
- GitHub: [@Moaz007Malik](https://github.com/Moaz007Malik)
- LinkedIn: [linkedin.com/in/moaz-munawar](https://www.linkedin.com/in/moaz-munawar/)
