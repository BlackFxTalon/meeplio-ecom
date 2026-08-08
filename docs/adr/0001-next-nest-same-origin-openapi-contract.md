# Use a same-origin Next.js/NestJS split with an OpenAPI-generated client

Meeplio Store is a monorepo with Next.js as the web/SSR application and NestJS as the sole owner of business rules, authentication, Prisma/PostgreSQL access, background scheduling, media storage integration, and administrative operations. A reverse proxy exposes both under one origin (`/api/v1/*` to NestJS, all other routes to Next.js); NestJS generates OpenAPI and Orval generates the TypeScript fetch client and TanStack Query hooks consumed by the web app.

## Considered options

- A Next.js BFF or Server Actions for domain mutations were rejected because they would duplicate the NestJS interface and spread business orchestration across two applications.
- Sharing Nest DTOs or Prisma types directly with the web app was rejected because it couples presentation code to the API implementation; OpenAPI is the seam instead.
- GraphQL and direct browser access to Supabase were rejected because the MVP has one first-party client and benefits more from a small REST interface with server-owned credentials and permissions.

## Consequences

NestJS owns migrations, seed, validation, permissions, Cart/Checkout/Payment orchestration, and health interfaces. The browser and Next SSR use the generated client; CI must regenerate OpenAPI and Orval output and fail on contract drift. Same-origin routing simplifies protected cookies and removes general-purpose CORS, while deployment must route and health-check two application processes.
