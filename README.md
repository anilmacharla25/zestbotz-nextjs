# VelocityTech — Production Next.js 14 Application

> Converted from Figma AI export to a production-grade full-stack Next.js application.

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Framework | Next.js 14 (App Router) |
| Language | TypeScript (strict) |
| Styling | Tailwind CSS |
| Database | PostgreSQL + Prisma ORM |
| Auth | JWT — httpOnly cookies (access + refresh) |
| State | Zustand |
| Validation | Zod |
| UI Components | Radix UI primitives |

## Project Structure

```
├── app/
│   ├── (auth)/             # Login & Register (route group)
│   ├── (dashboard)/        # Protected dashboard area
│   ├── api/                # API routes (auth, users, contact)
│   └── page.tsx            # Public landing page
├── components/
│   ├── features/           # Feature-specific UI (auth forms, dashboard)
│   ├── layout/             # Header, Footer, Sidebar
│   ├── sections/           # Landing page sections
│   └── ui/                 # Generic primitives (Button, Input, Card…)
├── lib/                    # Core utilities (db, auth, utils, validations)
├── services/               # Business logic layer
├── repositories/           # Database access layer (Prisma)
├── hooks/                  # Custom React hooks
├── store/                  # Zustand global state
├── types/                  # TypeScript types
├── config/                 # Site config & env validation
├── prisma/                 # Schema + migrations
└── middleware.ts            # JWT-based route protection
```

## Quick Start

```bash
# 1. Install
npm install

# 2. Configure
cp .env.local.example .env.local   # then fill in DATABASE_URL and JWT secrets

# 3. Database
npm run db:generate
npm run db:push

# 4. Run
npm run dev
```

## Routes

| Route | Access | Description |
|-------|--------|-------------|
| `/` | Public | Marketing landing page |
| `/login` | Public | Login (redirect if authenticated) |
| `/register` | Public | Register (redirect if authenticated) |
| `/dashboard` | Protected | User dashboard |
| `/settings` | Protected | Account settings |
| `POST /api/auth/login` | Public | Login, sets httpOnly cookies |
| `POST /api/auth/register` | Public | Register, sets httpOnly cookies |
| `POST /api/auth/logout` | Auth | Clears cookies |
| `GET /api/users` | ADMIN only | List users paginated |
| `POST /api/contact` | Public | Submit contact form |

## Architecture Decisions

**Repository Pattern** — All Prisma calls are isolated in `repositories/`. Swap the ORM without touching business logic.

**Service Layer** — Business rules live in `services/`. API routes are thin wrappers that just parse input and return responses.

**JWT via httpOnly cookies** — Tokens are inaccessible to JavaScript. Protects against XSS. Refresh tokens enable long sessions.

**Server Components by default** — Data fetching happens on the server; client components only used for interactivity (forms, navigation state).

**Middleware protection** — Runs at the edge before any page renders, so protected routes are never served to unauthenticated users.

## Deployment on Vercel

1. Push to GitHub
2. Import project in Vercel
3. Add environment variables (DATABASE_URL, JWT_SECRET, JWT_REFRESH_SECRET, NEXT_PUBLIC_APP_URL)
4. Deploy — Vercel auto-detects Next.js

Use a managed PostgreSQL provider like Neon, Supabase, or Railway for the database.
