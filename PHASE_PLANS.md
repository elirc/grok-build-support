# PHASE PLANS - grokbuildsupportproject

This document provides a structured, progressive roadmap for building out this Customer Support Ticketing + Knowledge Base platform.

The phases are designed to build real mid-to-senior level skills in:
- Domain modeling & workflows
- API design (RBAC, pagination, search)
- Layered/clean architecture
- React patterns with proper state management
- Testing (unit, integration, E2E)
- Production concerns (auditing, validation, error handling)

Each phase includes specific implementation guidance, learning objectives, and suggestions for where to add comments.

## Current State (Foundation / Phase 0)

**What exists now:**
- Folder structure (backend + frontend)
- README.md, JOURNAL.md, PHASE_PLANS.md
- Docker Compose for Postgres
- Basic Prisma schema (Users, Tickets, Articles, Comments)
- Layered backend skeleton (routes, controllers, services, repositories)
- Frontend skeleton with TanStack Query and feature folders
- Heavy comments already in place for upskilling

**Next step**: Implement core authentication + basic CRUD for tickets and articles.

---

## Phase 1: Authentication + Core CRUD (Tickets + Articles)

### Goals
- JWT-based auth with roles (Customer, Agent, Admin)
- Basic ticket lifecycle (create, view, update status, add comments)
- Basic knowledge base (create, view, search articles)
- Proper separation of customer vs internal views

### Backend Implementation Plan
1. **Auth**
   - User model + password hashing (bcrypt)
   - Register / Login endpoints returning JWT
   - Middleware to attach user + role to requests
   - Protect all routes

2. **Tickets**
   - Create ticket (customers)
   - List tickets (scoped by role: customers see own, agents see assigned/unassigned)
   - Update status + add comment
   - Add attachments stub (metadata only for now)

3. **Knowledge Base**
   - CRUD for articles (admin/agent only for editing)
   - Public read access + basic search
   - Categories / tags

4. **General**
   - Zod validation on all inputs
   - Centralized error handling
   - Basic audit fields (createdAt, updatedAt, createdBy)
   - Pagination + simple filtering on lists

**Key places for heavy comments**:
- In services: explain business rules (e.g., "only agents can change status to RESOLVED")
- In middleware: why we check role + ownership
- In routes: why we return different data shapes based on role

### Frontend Implementation Plan
1. **Auth**
   - Login/Register pages
   - Protected routes based on role
   - Store token + user in context or local state + TanStack

2. **Customer View**
   - Submit new ticket form
   - View my tickets + details + comments
   - Browse knowledge base + search

3. **Agent/Admin View**
   - Ticket queue with assignment
   - Update status + add internal notes
   - Article editor (simple)

4. **Shared**
   - Use TanStack Query for all data fetching/mutations
   - Feature folders: features/tickets, features/knowledge-base
   - Good form handling with React Hook Form + Zod

**Learning focus**: How auth context flows from backend to frontend, conditional rendering based on roles.

---

## Phase 2: Workflows, Search & Advanced Queries

### Goals
- Proper ticket status workflow with validation
- Full-text search across tickets + articles
- Advanced filtering + sorting + pagination
- Activity / audit log for tickets

### Backend Implementation Plan
1. **Workflows**
   - Define allowed status transitions in a service (or simple state machine)
   - Prevent invalid changes (e.g., can't close without resolution)

2. **Search**
   - Postgres full-text search or ILIKE + trigram indexes
   - Unified search endpoint (tickets + articles) or separate

3. **Queries**
   - Proper cursor or offset pagination
   - Filters: status, assignee, priority, date range, search term
   - Sorting

4. **Audit**
   - ActivityLog model
   - Log key actions (status change, comment added, assignment)
   - Expose via API for ticket timeline

**Key places for heavy comments**:
- Why transactions are (or aren't) needed
- Search trade-offs (simplicity vs performance)
- How audit logs help with compliance and debugging

### Frontend Implementation Plan
- Search bar with debouncing
- Filter sidebar or toolbar
- Pagination component
- Ticket timeline view (activity log)
- Use URL params for filters (shareable views)

---

## Phase 3: Permissions, Files & Polish

### Goals
- Fine-grained permissions (e.g., agents can only edit their assigned tickets)
- File attachments on tickets and articles
- Better error handling and loading states
- Admin features (user management stub, basic reporting)

### Backend Implementation Plan
1. **Permissions**
   - Move more checks into services
   - Consider a permission service or middleware helpers

2. **Files**
   - Upload metadata + store files (local for now, comment on S3 migration)
   - Link attachments to tickets/articles

3. **Other**
   - Structured logging
   - Better error shapes (Problem Details style)
   - Rate limiting on sensitive endpoints

### Frontend Implementation Plan
- File upload components
- Permission-aware UI (hide/disable buttons)
- Improved loading skeletons and error boundaries
- Simple admin dashboard

---

## Phase 4: Testing Strategy (Critical for Mid/Senior)

### Backend
- Unit tests for services (business logic like status transitions)
- Integration tests for routes (supertest + test DB)
- Focus on authorization and workflow tests

### Frontend
- Component tests (React Testing Library)
- Hook tests for data fetching logic
- E2E tests with Playwright for key flows (submit ticket → agent resolves)

### Additional
- Test data factories
- Mocking strategies
- Coverage goals + what to prioritize

**Learning objective**: Learn to test the "why" (business rules) not just the "what".

---

## Phase 5: Advanced / Stretch Features

Pick based on interest:
- Real-time updates (Socket.io for new comments/ticket assignments)
- SLA tracking + notifications (email stubs or in-app)
- Basic reporting dashboard (tickets by status, resolution time)
- Tagging + smart search suggestions
- Integration stubs (e.g., "link ticket to external system")
- Mobile-responsive improvements or PWA features

### Architecture Evolution
- Consider extracting a shared "domain" or using more explicit DDD patterns
- Evaluate moving some logic to background jobs
- Add API versioning or OpenAPI docs

---

## Suggested Learning Path (Recommended)

1. Complete Phase 1 (auth + basic CRUD) end-to-end.
2. Add Phase 4 testing early — don't wait.
3. Tackle Phase 2 features one at a time (start with status workflow).
4. After each major feature, update JOURNAL.md with your own reflections.
5. Use PHASE 5 for stretch goals once core is solid.

---

## Tips for Maximum Upskilling
- After implementing a feature, ask: "How would this change if we had 10x users?"
- Write comments explaining your own decisions as you code.
- Run through the test strategy in Phase 4 thoroughly.
- Compare your implementation to the comments in the skeleton.

This phased approach mirrors how real features are built in startups while deliberately practicing the skills that separate junior from mid/senior engineers.
