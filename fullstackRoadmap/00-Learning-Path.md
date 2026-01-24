# E-Commerce Project - Structured Learning Path

> **Philosophy**: One concept at a time. Understand deeply before moving forward. No rushing.

---

## How This Works

```
Each Module = 1 Focused Session
Each Session = Learn → Implement → Verify → Move On
```

**Rules:**
1. Don't skip ahead - each module builds on previous
2. Mark checkbox only when you TRULY understand
3. Ask "why" for everything - be able to explain it
4. Take breaks between modules - let it sink in

---

# STAGE 1: FOUNDATION (Before Writing Code)

## Module 1.1: Understanding SDLC
- [ ] What is SDLC and why it matters
- [ ] Agile vs Waterfall - when to use what
- [ ] Scrum basics (Sprints, Backlog, Standups)
- [ ] User Stories format: "As a [user], I want [feature], so that [benefit]"
- [ ] Acceptance Criteria writing
- [ ] **Hands-on**: Write 5 user stories for our e-commerce

**Checkpoint**: Can you explain SDLC to a non-technical person?

---

## Module 1.2: Software Requirements Specification (SRS)
- [ ] What is SRS and its purpose
- [ ] Functional vs Non-Functional requirements
- [ ] How to gather requirements
- [ ] Writing clear, testable requirements
- [ ] **Hands-on**: Create SRS document for our project

**Checkpoint**: Can you differentiate between functional and non-functional requirements?

---

## Module 1.3: Product Requirements Document (PRD)
- [ ] SRS vs PRD - the difference
- [ ] MoSCoW prioritization (Must/Should/Could/Won't)
- [ ] MVP definition
- [ ] Success metrics (KPIs)
- [ ] **Hands-on**: Create PRD with prioritized features

**Checkpoint**: Can you justify why a feature is "Must Have" vs "Nice to Have"?

---

## Module 1.4: Technical Design Document (TDD)
- [ ] What goes into a TDD
- [ ] Technology selection with justification
- [ ] Component breakdown
- [ ] Risk assessment
- [ ] **Hands-on**: Create TDD for our project

**Checkpoint**: Can you defend your technology choices?

---

# STAGE 2: SYSTEM DESIGN (Thinking Before Building)

## Module 2.1: Architecture Fundamentals
- [ ] Monolith vs Microservices - real trade-offs
- [ ] When to use what (hint: start monolith)
- [ ] C4 Model for diagramming
- [ ] **Hands-on**: Draw architecture diagram for our e-commerce

**Checkpoint**: Can you explain why we're NOT using microservices initially?

---

## Module 2.2: API Design Principles
- [ ] REST fundamentals (Resources, Verbs, Status Codes)
- [ ] Richardson Maturity Model (Levels 0-3)
- [ ] API versioning strategies
- [ ] Request/Response design
- [ ] Error response format (RFC 7807)
- [ ] **Hands-on**: Design API endpoints for Products module

**Checkpoint**: What's the difference between PUT and PATCH?

---

## Module 2.3: OpenAPI/Swagger
- [ ] What is OpenAPI specification
- [ ] Writing API documentation
- [ ] Schema definitions
- [ ] Auto-generating docs
- [ ] **Hands-on**: Write OpenAPI spec for 3 endpoints

**Checkpoint**: Can you read and write OpenAPI YAML?

---

## Module 2.4: Database Design
- [ ] Relational vs NoSQL - real use cases
- [ ] Entity Relationship Diagrams (ERD)
- [ ] Normalization (1NF, 2NF, 3NF) - when to break rules
- [ ] Primary keys, Foreign keys, Indexes
- [ ] **Hands-on**: Design ERD for our e-commerce

**Checkpoint**: Can you explain why we normalized/denormalized a table?

---

## Module 2.5: Caching Concepts
- [ ] Why caching matters (latency numbers)
- [ ] Cache layers (Browser, CDN, App, DB)
- [ ] Cache strategies (Cache-Aside, Write-Through)
- [ ] Cache invalidation - the hard problem
- [ ] TTL strategies
- [ ] **Hands-on**: Identify what to cache in our app

**Checkpoint**: What's the hardest problem in caching?

---

# STAGE 3: DEVELOPMENT SETUP (Professional Environment)

## Module 3.1: Git Mastery
- [ ] Git internals (commits, trees, blobs)
- [ ] Branching strategies (GitFlow vs Trunk-based)
- [ ] Conventional commits format
- [ ] Writing good commit messages
- [ ] **Hands-on**: Initialize repo with proper structure

**Checkpoint**: Can you explain what happens when you run `git commit`?

---

## Module 3.2: Code Quality Tools
- [ ] ESLint - what and why
- [ ] Prettier - formatting consistency
- [ ] TypeScript strict mode benefits
- [ ] Pre-commit hooks with Husky
- [ ] **Hands-on**: Setup all tools in project

**Checkpoint**: Why do we need both ESLint AND Prettier?

---

## Module 3.3: Environment Management
- [ ] Why .env files exist
- [ ] Environment hierarchy (dev, staging, prod)
- [ ] Secrets management principles
- [ ] Config validation
- [ ] **Hands-on**: Setup environment structure

**Checkpoint**: Should you commit .env files? Why/why not?

---

# STAGE 4: BACKEND DEVELOPMENT (Server-Side)

## Module 4.1: Clean Architecture
- [ ] Why architecture matters
- [ ] Layers: Controller → Service → Repository
- [ ] Dependency Inversion principle
- [ ] Separation of concerns
- [ ] **Hands-on**: Setup folder structure

**Checkpoint**: Can you explain the flow of a request through layers?

---

## Module 4.2: NestJS Fundamentals
- [ ] Why NestJS (vs Express)
- [ ] Modules, Controllers, Services
- [ ] Dependency Injection
- [ ] Decorators
- [ ] **Hands-on**: Create first module

**Checkpoint**: What problem does Dependency Injection solve?

---

## Module 4.3: Database Integration (Prisma)
- [ ] ORM vs Raw SQL - trade-offs
- [ ] Prisma schema language
- [ ] Migrations workflow
- [ ] Type-safe queries
- [ ] **Hands-on**: Setup Prisma with PostgreSQL

**Checkpoint**: What is a migration and why do we need it?

---

## Module 4.4: DTOs and Validation
- [ ] What is a DTO
- [ ] Input validation importance
- [ ] class-validator decorators
- [ ] Transformation with class-transformer
- [ ] **Hands-on**: Create DTOs for User module

**Checkpoint**: Why don't we pass request body directly to service?

---

## Module 4.5: Error Handling
- [ ] Why global error handling
- [ ] Custom exception classes
- [ ] Error response format
- [ ] Logging errors
- [ ] **Hands-on**: Implement error handling

**Checkpoint**: What should an API error response contain?

---

## Module 4.6: Middleware & Guards
- [ ] Request lifecycle in NestJS
- [ ] Middleware use cases
- [ ] Guards for authorization
- [ ] Interceptors for transformation
- [ ] **Hands-on**: Create logging middleware

**Checkpoint**: Middleware vs Guard vs Interceptor - when to use each?

---

# STAGE 5: FRONTEND DEVELOPMENT (Client-Side)

## Module 5.1: Next.js Fundamentals
- [ ] Why Next.js (vs plain React)
- [ ] App Router vs Pages Router
- [ ] Server vs Client Components
- [ ] File-based routing
- [ ] **Hands-on**: Setup Next.js project

**Checkpoint**: When should a component be Server vs Client?

---

## Module 5.2: Component Architecture
- [ ] Atomic Design methodology
- [ ] Atoms → Molecules → Organisms → Templates → Pages
- [ ] Component composition
- [ ] Props vs Children
- [ ] **Hands-on**: Build Button, Input, Card components

**Checkpoint**: Can you categorize any UI into atomic levels?

---

## Module 5.3: State Management
- [ ] Local vs Global state
- [ ] Server state vs Client state
- [ ] TanStack Query for server state
- [ ] Zustand for client state
- [ ] **Hands-on**: Setup state management

**Checkpoint**: When do you need global state vs props?

---

## Module 5.4: Forms & Validation
- [ ] Controlled vs Uncontrolled inputs
- [ ] React Hook Form benefits
- [ ] Zod schema validation
- [ ] Error display patterns
- [ ] **Hands-on**: Build login/register forms

**Checkpoint**: Why not just use useState for forms?

---

## Module 5.5: API Integration
- [ ] Axios setup and interceptors
- [ ] Request/Response handling
- [ ] Loading and error states
- [ ] Optimistic updates
- [ ] **Hands-on**: Connect frontend to backend

**Checkpoint**: What is an interceptor and when would you use it?

---

# STAGE 6: AUTHENTICATION & SECURITY

## Module 6.1: JWT Deep Dive
- [ ] How JWT works (Header, Payload, Signature)
- [ ] Access Token vs Refresh Token
- [ ] Token storage (where and why)
- [ ] Token expiration strategy
- [ ] **Hands-on**: Implement JWT authentication

**Checkpoint**: Why do we need refresh tokens?

---

## Module 6.2: Authorization (RBAC)
- [ ] Authentication vs Authorization
- [ ] Role-Based Access Control
- [ ] Permission matrices
- [ ] Guard implementation
- [ ] **Hands-on**: Implement role-based guards

**Checkpoint**: Can you design a permission system for Admin/User/Guest?

---

## Module 6.3: Security Best Practices
- [ ] OWASP Top 10 overview
- [ ] SQL Injection prevention
- [ ] XSS prevention
- [ ] CSRF protection
- [ ] Rate limiting
- [ ] **Hands-on**: Security audit our code

**Checkpoint**: Can you identify a SQL injection vulnerability?

---

# STAGE 7: TESTING (Quality Assurance)

## Module 7.1: Testing Fundamentals
- [ ] Why testing matters
- [ ] Testing pyramid (Unit, Integration, E2E)
- [ ] Test coverage - what's enough
- [ ] TDD basics
- [ ] **Hands-on**: Write first unit test

**Checkpoint**: Why more unit tests than E2E tests?

---

## Module 7.2: Backend Testing
- [ ] Testing services (mocking dependencies)
- [ ] Testing controllers (supertest)
- [ ] Testing database operations
- [ ] **Hands-on**: Test a complete module

**Checkpoint**: What should you mock vs what should be real?

---

## Module 7.3: Frontend Testing
- [ ] React Testing Library philosophy
- [ ] Testing user interactions
- [ ] Testing hooks
- [ ] **Hands-on**: Test form component

**Checkpoint**: Why "test behavior, not implementation"?

---

## Module 7.4: E2E Testing
- [ ] When E2E is necessary
- [ ] Playwright setup
- [ ] Testing critical user flows
- [ ] **Hands-on**: Test checkout flow

**Checkpoint**: What flows MUST have E2E tests?

---

# STAGE 8: DEVOPS (Deployment Pipeline)

## Module 8.1: Docker Fundamentals
- [ ] What containers solve
- [ ] Dockerfile anatomy
- [ ] Multi-stage builds
- [ ] Docker Compose for local dev
- [ ] **Hands-on**: Containerize our apps

**Checkpoint**: Explain what happens when you run `docker build`

---

## Module 8.2: CI/CD Pipeline
- [ ] What is CI/CD
- [ ] GitHub Actions basics
- [ ] Pipeline stages (Build, Test, Deploy)
- [ ] Environment secrets
- [ ] **Hands-on**: Create complete pipeline

**Checkpoint**: Why run tests in CI if we run them locally?

---

## Module 8.3: Deployment
- [ ] Deployment strategies (Blue-Green, Canary)
- [ ] Environment configuration
- [ ] SSL/TLS setup
- [ ] Domain configuration
- [ ] **Hands-on**: Deploy to cloud

**Checkpoint**: What is Blue-Green deployment?

---

# STAGE 9: MONITORING & LOGGING

## Module 9.1: Logging Strategy
- [ ] Log levels and when to use each
- [ ] Structured logging (JSON)
- [ ] Request correlation IDs
- [ ] **Hands-on**: Implement logging

**Checkpoint**: When to use INFO vs WARN vs ERROR?

---

## Module 9.2: Error Tracking
- [ ] Why Sentry/similar tools
- [ ] Error grouping
- [ ] Alerting setup
- [ ] **Hands-on**: Integrate Sentry

**Checkpoint**: How do you know when production has errors?

---

## Module 9.3: Performance Monitoring
- [ ] Key metrics to track
- [ ] Health check endpoints
- [ ] Dashboard basics
- [ ] **Hands-on**: Create health endpoints

**Checkpoint**: What metrics indicate a healthy application?

---

# STAGE 10: PERFORMANCE OPTIMIZATION

## Module 10.1: Backend Optimization
- [ ] N+1 query problem
- [ ] Database indexing
- [ ] Connection pooling
- [ ] Response compression
- [ ] **Hands-on**: Optimize slow queries

**Checkpoint**: How do you identify an N+1 query?

---

## Module 10.2: Caching Implementation
- [ ] Redis setup
- [ ] What to cache
- [ ] Cache invalidation
- [ ] **Hands-on**: Add caching layer

**Checkpoint**: When should cache be invalidated?

---

## Module 10.3: Frontend Optimization
- [ ] Core Web Vitals
- [ ] Lazy loading
- [ ] Image optimization
- [ ] Bundle analysis
- [ ] **Hands-on**: Achieve 90+ Lighthouse score

**Checkpoint**: What are LCP, FID, CLS?

---

# Progress Tracker

| Stage | Status | Started | Completed |
|-------|--------|---------|-----------|
| 1. Foundation | ⬜ Not Started | - | - |
| 2. System Design | ⬜ Not Started | - | - |
| 3. Dev Setup | ⬜ Not Started | - | - |
| 4. Backend | ⬜ Not Started | - | - |
| 5. Frontend | ⬜ Not Started | - | - |
| 6. Auth & Security | ⬜ Not Started | - | - |
| 7. Testing | ⬜ Not Started | - | - |
| 8. DevOps | ⬜ Not Started | - | - |
| 9. Monitoring | ⬜ Not Started | - | - |
| 10. Performance | ⬜ Not Started | - | - |

---

# How To Use This With Claude

For each module, say:

```
"Let's do Module 1.1: Understanding SDLC"
```

I will:
1. Explain the concept deeply
2. Give real-world examples
3. Connect it to our e-commerce project
4. Guide the hands-on exercise
5. Quiz you before moving on

---

> **Ready?** Say "Let's start Module 1.1" when you're ready to begin.

