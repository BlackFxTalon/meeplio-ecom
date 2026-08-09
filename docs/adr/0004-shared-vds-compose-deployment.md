# Deploy an isolated Compose stack behind the shared host Nginx

Meeplio Store runs at `meeplio.andyv.online` on the existing 2 CPU / 2 GB Timeweb VDS as an isolated Docker Compose stack containing Next.js web, NestJS API/scheduler, and one-shot migration/backup jobs. The existing host Nginx remains the only public entry point; web and API bind loopback ports only, while CI builds immutable GHCR images and the VDS performs no source checkout, dependency install, or image build.

## Considered options

- A separate VDS was rejected for the portfolio MVP because current capacity is sufficient and the user chose economical co-hosting.
- Migrating the existing host services or proxy into containers was rejected because it broadens risk to `internomebel.ru` and the MTProto decoy without helping Meeplio.
- Kubernetes, Swarm, replicas, and a blue-green stack were rejected because their memory and operational cost exceed the single-node availability target.
- Building from source on the VDS was rejected because the host has only 2 GB RAM and production must run the exact artifact validated by CI.
- Automatic database rollback was rejected because restoring a backup can destroy newer data; application rollback changes images/config only, while schema changes follow expand/contract migrations.
- A permanent staging stack was rejected in favor of local Compose, ephemeral CI services, and a single production environment.

## Consequences

Host Nginx routes `/api/v1/*` to the loopback API and all other traffic to Next.js, with TLS, request identity, limits, and shared edge headers. Containers are non-root/read-only with fixed resource limits; the host gains emergency swap, staged firewall hardening, a restricted deploy account, bounded logs, and explicit health/smoke gates that include existing co-hosted services. Releases allow brief downtime and retain current/previous image digests. Encrypted nightly PostgreSQL backups go to separate Timeweb S3 with RPO ≤24 hours, RTO ≤4 hours, and periodic restore drills; VDS snapshots alone are not treated as database backups.
