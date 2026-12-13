# Crewpal

Crewpal is a full-stack project management and team collaboration web application built for organizing workspaces, projects, sprints, and tasks in one place.

## Features

- **Authentication & Access Control:** JWT-based login and role-based permissions across workspaces.
- **Organizations & Teams:** Manage organizations, members, and user profiles.
- **Projects & Boards:** Create projects, track progress, and manage tasks on Kanban boards.
- **Sprints & Meetings:** Plan, start, and complete sprints with scheduled meetings and calendar views.
- **Tasks, Comments & Attachments:** Create and assign tasks, discuss updates, and attach files.
- **Reports, Search & Notifications:** View progress reports, search across the workspace, receive notifications, and track audit logs.

## Tech Stack

- **Frontend:** React, TypeScript, Vite, Tailwind CSS, Zustand, Axios
- **Backend:** NestJS, TypeScript, PostgreSQL, Passport/JWT, Jest

## Project Structure

```text
.
├── frontend/           # React + Vite web application
│   └── src/
├── backend/            # NestJS + PostgreSQL API
│   ├── scripts/        # Database initialization script
│   └── src/            # API modules and database config
└── render.yaml         # Optional backend deployment config
```

## Getting Started

### Prerequisites

- Node.js (v20+ recommended)
- PostgreSQL database

### 1. Backend Setup

```bash
cd backend
npm install
```

Copy `backend/.env.example` to `backend/.env` and fill in your `DATABASE_URL` and `JWT_SECRET` (plus optional `SMTP_*` values for email notifications).

```bash
npm run db:init
npm run start:dev
```

The API runs on `http://localhost:3000` by default.

### 2. Frontend Setup

```bash
cd frontend
npm install
```

Optionally create `frontend/.env` to point the frontend to your local backend:

```env
VITE_API_BASE_URL=http://localhost:3000
```

Start the dev server:

```bash
npm run dev
```

The app runs on `http://localhost:5173`.

## Common Scripts

| Location | Command | Description |
|---|---|---|
| `frontend/` | `npm run dev` | Start the frontend dev server |
| `frontend/` | `npm run build` | Typecheck and build the frontend |
| `frontend/` | `npm run lint` | Lint the frontend |
| `backend/` | `npm run start:dev` | Start the API in watch mode |
| `backend/` | `npm run build` | Compile the backend and run DB init |
| `backend/` | `npm test` | Run backend unit tests |
