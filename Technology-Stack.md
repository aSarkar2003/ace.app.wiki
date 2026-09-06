# ACE — Final Initial Technology Stack

## Decision

ACE will use a production-oriented web architecture based on:

- Next.js
- React
- TypeScript
- Magic UI
- shadcn/ui
- Tailwind CSS
- FastAPI
- Python
- PostgreSQL
- Supabase
- SQLAlchemy
- OpenAI
- Docker
- GitHub Actions
- Vercel

## Frontend

**Next.js + React + TypeScript**

Next.js is the primary web application framework.

Reasons:

- Production-ready React framework
- App Router
- Server-side rendering
- Streaming support
- Strong TypeScript ecosystem
- Excellent Vercel integration
- Large contributor ecosystem

## UI

**Magic UI + shadcn/ui + Tailwind CSS**

Magic UI is the preferred source for polished animated/interface components.

shadcn/ui provides foundational UI primitives.

Tailwind CSS provides the styling system.

### UI implementation rule

1. Use Magic UI when an appropriate component exists.
2. Use shadcn/ui for foundational components.
3. Create custom components only when neither provides an appropriate implementation.
4. Components must remain accessible and responsive.
5. Avoid unnecessary animation that negatively affects usability or performance.

Magic UI components are added directly to the codebase, allowing ACE to customize and maintain them rather than depending on a closed component runtime.

## Backend

**FastAPI + Python**

FastAPI is selected because ACE requires:

- AI integration
- PDF processing
- document processing
- asynchronous APIs
- background processing
- future RAG/ML capabilities

Python provides the strongest ecosystem for these workloads.

## Database

**PostgreSQL**

PostgreSQL is the primary application database.

It will store:

- users/application profiles
- documents
- conversations
- messages
- permissions
- application configuration
- AI usage metadata
- document-processing metadata

## Database and Authentication Hosting

**Supabase**

Supabase is the selected managed platform for:

- PostgreSQL
- Authentication
- JWT authentication
- Row Level Security
- database management

Supabase Auth will be used for user authentication.

PostgreSQL RLS will provide database-level authorization where appropriate.

## ORM

**SQLAlchemy 2.x**

SQLAlchemy will provide database access for the FastAPI backend.

**Alembic** will manage schema migrations.

Application code should not scatter raw SQL throughout API route handlers.

## API Architecture

**REST + OpenAPI**

API endpoints will be versioned:

```text
/api/v1/
```

Example:

```text
GET    /api/v1/users/me
GET    /api/v1/documents
POST   /api/v1/documents
GET    /api/v1/documents/{id}
POST   /api/v1/chat
GET    /api/v1/health
```

AI responses may use Server-Sent Events (SSE) for streaming.

GraphQL is not required for the initial architecture.

## Authentication

**Supabase Auth**

Initial authentication should support:

- Email/password
- Magic links where appropriate
- OAuth providers where required

FastAPI will validate authentication tokens and enforce application authorization.

## AI Integration

**OpenAI Responses API**

AI access must be isolated behind an internal provider abstraction.

```text
AI Service
    |
    +-- OpenAI Provider
    |
    +-- Future providers
```

Application business logic must not directly depend on provider-specific SDK calls.

The AI service should support:

- generation
- streaming
- structured output
- tool calling
- model configuration
- error handling
- usage tracking

## PDF Processing

**PyMuPDF**

Initial document pipeline:

```text
PDF Upload
    ↓
Validation
    ↓
Storage
    ↓
PyMuPDF extraction
    ↓
Text normalization
    ↓
Chunking
    ↓
Persistence
    ↓
AI/RAG processing
```

OCR and advanced document processing can be added later.

## Docker

Docker will provide reproducible development and CI environments.

Docker Compose will be used for local multi-service development.

## Testing

### Backend

**pytest**

Used for:

- unit tests
- service tests
- API tests
- database tests
- PDF processing tests
- AI provider tests

### Frontend

**Vitest**

Used for:

- utility tests
- component tests
- client-side logic

### End-to-End

**Playwright**

Critical user journeys should have browser-level coverage.

Example:

```text
Register
   ↓
Login
   ↓
Upload PDF
   ↓
Create conversation
   ↓
Ask question
   ↓
Receive AI response
```

## CI/CD

**GitHub Actions**

Pull requests should execute:

1. Lint
2. Type checking
3. Frontend tests
4. Backend tests
5. Security/dependency checks
6. Build verification
7. E2E smoke tests where appropriate

Production deployment should occur after successful protected-branch merges.

## Documentation

**Markdown + MkDocs Material**

Documentation will be version controlled with the repository.

Required documentation:

- Architecture
- Development setup
- Environment variables
- Authentication
- Database
- API
- AI integration
- PDF processing
- Testing
- Deployment
- Contribution workflow

## Hosting

### Frontend

**Vercel**

Next.js will be deployed to Vercel.

### Database/Auth

**Supabase**

PostgreSQL and authentication will be hosted by Supabase.

### Backend

The FastAPI service must remain independently deployable as a Python service.

Vercel is the primary frontend/application deployment platform; the Python service may use an appropriate Python-capable deployment target when required.

## Architecture

```text
                         ┌─────────────────┐
                         │     Browser     │
                         └────────┬────────┘
                                  │
                                  ▼
                    ┌──────────────────────────┐
                    │          Vercel          │
                    │ Next.js + React + Magic  │
                    │ UI + shadcn + Tailwind   │
                    └────────────┬─────────────┘
                                 │
                            HTTPS / REST
                                 │
                                 ▼
                    ┌──────────────────────────┐
                    │         FastAPI          │
                    │        Python API        │
                    └──────┬─────────┬─────────┘
                           │         │
              ┌────────────┘         └─────────────┐
              ▼                                    ▼
       ┌──────────────┐                     ┌──────────────┐
       │   Supabase   │                     │    OpenAI    │
       │ PostgreSQL   │                     │ Responses API│
       │ Auth + RLS   │                     └──────────────┘
       └──────────────┘
              │
              ▼
       ┌──────────────┐
       │ PDF / Docs   │
       │   PyMuPDF    │
       └──────────────┘
```

## Alternatives

| Area | Selected | Alternative | Reason |
|---|---|---|---|
| Frontend | Next.js | React/Vite | Next.js provides a complete production framework |
| UI | Magic UI | Other UI libraries | Magic UI fits the desired ACE visual direction |
| Backend | FastAPI | Django/NestJS | Better fit for Python AI/document workloads |
| DB | PostgreSQL | MongoDB | Relational model better fits ACE |
| DB platform | Supabase | Self-hosted PostgreSQL | Lower operational overhead |
| ORM | SQLAlchemy | Prisma/Drizzle | Natural fit for Python |
| API | REST | GraphQL | Simpler initial architecture |
| AI | OpenAI abstraction | Direct SDK usage | Avoids provider lock-in |
| PDF | PyMuPDF | Other PDF frameworks | Lightweight and effective initial solution |
| Hosting | Vercel | Self-hosted | Lower deployment complexity |
| CI/CD | GitHub Actions | Other CI systems | Native GitHub integration |

## Final Decision

The ACE initial technology stack is approved for implementation.

Technology choices should not be repeatedly reopened.

Any future architectural change should be documented as an Architecture Decision Record (ADR).

## Acceptance Criteria

- [x] Frontend framework selected
- [x] UI framework selected
- [x] Backend framework selected
- [x] Database selected
- [x] Database/Auth hosting selected
- [x] ORM selected
- [x] API architecture selected
- [x] Authentication selected
- [x] AI integration selected
- [x] PDF processing selected
- [x] Docker selected
- [x] Testing framework selected
- [x] CI/CD selected
- [x] Documentation tooling selected
- [x] Hosting platform selected
- [x] Alternatives documented
- [x] Production architecture documented

**Status: READY TO CLOSE**