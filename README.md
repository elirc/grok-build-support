# grokbuildsupportproject

Full-stack Customer Support Ticketing + Knowledge Base Platform

**Goal**: Help upskill from junior to mid/senior SWE by building a realistic internal/customer support tool that small-to-mid size companies actually use.

This is a CRUD-focused fullstack web app emphasizing:
- Advanced domain modeling (tickets, articles, workflows)
- Proper API design (RBAC, filtering, search, audit)
- Layered architecture (backend) and feature-based React architecture (frontend)
- Testing strategy (unit, integration, E2E plans)
- Real-world patterns valued at startups (workflows, permissions, search)

## Tech Stack (Modern JS Startup Style)
- **Backend**: Node.js + TypeScript + Express + Prisma + PostgreSQL
- **Frontend**: React + TypeScript + Vite + TanStack Query + Tailwind + React Router + Zod
- Auth: JWT + role-based (Customer, Agent, Admin)
- Other: Zod validation, heavy comments for learning

## Domain
- Users (with roles)
- Tickets (with status workflow, comments, attachments stub)
- Knowledge Base Articles (with search, categories, publishing)
- Agents can assign, comment, resolve tickets
- Customers can submit and view tickets + browse KB

## Project Structure
```
grokbuildsupportproject/
├── backend/                 # Node/TS/Express/Prisma API
│   ├── src/
│   │   ├── routes/
│   │   ├── controllers/
│   │   ├── services/
│   │   ├── repositories/
│   │   ├── middleware/
│   │   └── types/
│   └── prisma/
├── frontend/                # React/TS/Vite app
│   └── src/
│       ├── features/        # tickets, kb, admin, etc.
│       ├── components/
│       ├── hooks/
│       ├── api/
│       └── lib/
├── docker-compose.yml
├── JOURNAL.md               # Senior SWE thought process
├── PHASE_PLANS.md           # Phased learning roadmap
└── README.md
```

## How to Use for Upskilling
1. Read **JOURNAL.md** first (explains architectural decisions and trade-offs).
2. Read **PHASE_PLANS.md** for a structured path to build out features while learning.
3. Explore code — every important file has detailed comments explaining *why* things are done this way, how files interact, and common pitfalls.
4. Extend in phases. Don't just copy — modify and add comments to your own changes.

This project is designed for learning, not production. The comments, journal, and plans are the main value.

Start by reading the docs, then the backend entry point and a service file.
