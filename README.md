# TaskFlow - Task Management App

A full stack task manager I built with Next.js on the frontend and a TypeScript + Express API on the backend. Users can sign up, create tasks, set priority and due dates, and track progress from a dashboard.

## Tech Stack

**Frontend:** Next.js 14 (App Router), TypeScript, Tailwind CSS, Zustand, react-hot-toast, date-fns

**Backend:** Node.js, Express 5, TypeScript, Prisma, PostgreSQL

**Auth & Security:** JWT (access + refresh tokens), bcryptjs, express-validator, Helmet, CORS, Morgan logging

## Features

* Register / login with JWT auth. Access tokens refresh silently in the background, and logout invalidates the refresh token on the server.
* Create, edit and delete tasks with title, description, priority and due date.
* One-click status toggle (Pending -> In Progress -> Completed).
* Search (debounced), filter by status and priority, sort by date, and pagination.
* Dashboard with task counts (total, pending, in progress, completed).
* Overdue and due-today highlighting on task cards.
* Skeleton loading states while data loads.

## Project Structure

```
task-management/
├── backend/    # Express + TypeScript API (Prisma, PostgreSQL)
│   ├── prisma/       # schema, migrations, seed data
│   └── src/
│       ├── controllers/
│       ├── middleware/   # auth + validation
│       ├── routes/
│       └── utils/        # jwt helpers, response format
└── frontend/   # Next.js app
    └── src/
        ├── app/          # auth + dashboard pages
        ├── components/   # task list, cards, filters, modal
        ├── store/        # Zustand stores (auth, tasks)
        └── lib/api.ts    # API client
```

## API Endpoints

| Method | Endpoint | What it does |
|---|---|---|
| POST | `/auth/register` | Create an account |
| POST | `/auth/login` | Log in, returns access + refresh token |
| POST | `/auth/refresh` | Get a new access token |
| POST | `/auth/logout` | Invalidate refresh token |
| GET | `/auth/me` | Current user |
| GET | `/tasks` | List tasks (search, filters, pagination) |
| POST | `/tasks` | Create a task |
| GET | `/tasks/stats` | Task counts by status |
| GET | `/tasks/:id` | Get one task |
| PATCH | `/tasks/:id` | Update a task |
| DELETE | `/tasks/:id` | Delete a task |
| PATCH | `/tasks/:id/toggle` | Move task to the next status |

Full request/response details are in [backend/readme.md](backend/readme.md).

## Running Locally

You need Node.js 18+ and PostgreSQL.

**Backend**

```bash
cd backend
npm install
# create .env with DATABASE_URL, PORT, CORS_ORIGIN, JWT_ACCESS_SECRET, JWT_REFRESH_SECRET
npx prisma migrate dev
npm run db:seed
npm run dev
```

API runs on http://localhost:5000

**Frontend**

```bash
cd frontend
npm install
# create .env.local with NEXT_PUBLIC_API_URL=http://localhost:5000
npm run dev
```

The seed script adds a demo user and some sample tasks so you can log in and try things straight away (details in the backend readme).

## More

* [Backend README](backend/readme.md)
* [Frontend README](frontend/readme.md)
