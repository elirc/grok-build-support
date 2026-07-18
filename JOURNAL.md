# SWE Thought Process Journal - grokbuildsupportproject

This journal records the decision-making process behind building this Customer Support Ticketing + Knowledge Base platform as an upskilling exercise for mid/senior CRUD web development at startups or small-mid companies.

## Why This Project?
Support tools are extremely common in real companies (Zendesk, Intercom, Freshdesk, or custom internal tools). They combine:
- Structured CRUD (tickets, articles)
- Workflows and state machines (ticket statuses)
- Search and knowledge management
- Role-based permissions (customer vs agent vs admin)
- Cross-feature interactions (tickets linking to KB articles)

This is perfect for learning beyond basic todo apps. It forces real architecture decisions around data modeling, API design, and separation of concerns.

## High-Level Architecture Decisions

### Backend Layering (Routes → Controllers → Services → Repositories)
I chose a clean layered architecture instead of putting logic in routes or a single "service" layer.

Reasons:
- **Testability**: Business logic in services can be unit tested without HTTP or DB.
- **Maintainability**: As the domain grows (e.g., adding SLAs, escalations, AI suggestions later), changes are isolated.
- **Team scaling**: Different developers can own different layers.
- **Common in startups**: Many small-mid companies start with Express but evolve toward this pattern (or switch to NestJS). Learning it now prevents "spaghetti" code.

Trade-off: Slightly more files initially. Worth it once you have 5+ entities with complex logic.

### Why Prisma + PostgreSQL?
- Postgres is the default for most serious apps at this scale (strong consistency for tickets/workflows).
- Prisma gives excellent TypeScript support and type safety out of the box.
- Migrations are first-class.
- For search, we can later use Postgres full-text search or add Elasticsearch — good learning path.

Avoided Mongo because relational data (tickets have comments, articles have categories, users have roles) benefits from joins and constraints.

### Authentication & RBAC
- JWT for stateless auth (common in API-first apps).
- Roles stored in DB (not just in token) for easier management.
- Middleware attaches user + roles.
- Authorization checks in services (defense in depth — never trust frontend alone).

For multi-role: A user can be a customer in one context and agent in another, but we keep it simple with global roles for this project.

### Frontend Architecture
- Feature-based folders (features/tickets, features/kb) over "pages + components".
  - Scales better.
  - Related code (a ticket form, list, hooks) lives together.
  - Easier to delete or hand off a feature.
- TanStack Query for all server state.
  - Handles caching, loading, errors, refetching.
  - Avoids the classic junior mistake of useEffect + useState for data fetching.
- Separate API client layer.
  - Keeps fetch logic out of components.
  - Easy to mock for testing.
  - Easy to add auth headers or error handling globally.

### Data Modeling Choices
- Tickets have status (PENDING, OPEN, IN_PROGRESS, RESOLVED, CLOSED) as an enum for workflow enforcement.
- Knowledge base articles have status (DRAFT, PUBLISHED) and categories.
- Audit fields on everything (createdAt, updatedAt).
- Soft deletes considered for tickets (common in support tools).

Why? Real support systems need history and can't just delete data.

## Key Trade-offs Discussed
- **Workflows**: Hard-coded status checks in services vs a full state machine library. Chose simple checks for learnability; a library would be overkill for this scale but worth noting.
- **Search**: Start with Postgres ILIKE or basic full-text. Later phases can introduce proper search service. Avoids premature complexity.
- **File attachments**: Stubs only (store metadata, not actual files yet). Real implementation would need cloud storage (S3) + virus scanning.
- **Real-time**: Not included in base (use polling or simple WebSockets in advanced phases). Most startups start without it.
- **Testing**: Heavy emphasis on services (business logic) and API integration tests. E2E is valuable but expensive — focus there last.

## Common Mid-Level Pitfalls This Project Avoids
- Mixing business logic into route handlers or React components.
- Ignoring tenant/scope in queries (even though single-tenant here, the pattern prepares for it).
- Weak validation (using Zod everywhere).
- No separation between customer and agent views.
- Forgetting auditability for support data.

## How the Pieces Interact
- Frontend feature calls api/client.ts → backend route → controller → service → repository → Prisma → DB.
- Auth middleware runs early and attaches user context.
- Services enforce business rules (e.g., "only agents can change status to RESOLVED").
- React components stay dumb and receive data via hooks.

This separation is what allows independent evolution of frontend/backend and makes the system testable.

## Final Notes
This project is deliberately educational. The comments, journal, and phase plans are more important than having a "perfect" running app.

Read the code comments line-by-line. They explain not just "what" but "why".

When extending (see PHASE_PLANS), document your own decisions in JOURNAL.md style.

Good luck — focus on the learning, not shipping.
