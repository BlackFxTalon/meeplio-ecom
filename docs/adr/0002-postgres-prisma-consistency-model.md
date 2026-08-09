# Keep consistency in PostgreSQL with explicit application transactions

Meeplio Store keeps all application data in a private PostgreSQL `app` schema managed through Prisma migrations, with NestJS as the only data-access path. PostgreSQL enforces local invariants through foreign keys, unique indexes, enums, checks, restricted grants, and partial/expression indexes, while NestJS transactions enforce cross-table workflows such as Cart merge, Checkout, Stock Reservation, Payment, and Order transitions.

## Considered options

- Supabase's exposed `public` schema with RLS was rejected because the browser never accesses data directly and authorization belongs to NestJS; a private schema and least-privilege runtime role create a smaller interface.
- Global `SERIALIZABLE` isolation was rejected in favor of `READ COMMITTED` with conditional updates, consistent row-lock ordering, and bounded retries.
- Trigger-driven workflow was rejected because it would split business orchestration between NestJS and hidden database behavior; triggers are not used for lifecycle transitions.
- Application-only validation was rejected for invariants PostgreSQL can enforce reliably, including ownership shape, ranges, uniqueness, and nonnegative Stock.
- A separate search service was rejected for the MVP; PostgreSQL `pg_trgm` indexes and weighted SQL queries cover the 30–50 Game Catalog.

## Consequences

Prisma-generated migration SQL must be reviewed and extended with checks, partial/expression indexes, `pg_trgm`, and grants. Checkout uses atomic conditional Stock updates, idempotency records, and time-limited Stock Reservations; cleanup workers use `FOR UPDATE SKIP LOCKED`. CI must apply the real migration chain to disposable PostgreSQL and verify promised constraints and indexes through executed SQL rather than schema-text assertions.
