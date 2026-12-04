# LIFECYCLE — Engineering Management System

A focused software engineering portfolio MVP for tracing requirements to delivery records. A React interface consumes a Spring Boot REST API backed by PostgreSQL.

## Quick start
Install Docker with Compose, set `DATABASE_PASSWORD` in your shell to a password of your choice, then run `docker compose up --build`. Open http://localhost:8088. Create a requirement and a delivery, link them, and change the delivery status to DELIVERED. The matrix distinguishes unlinked, in-progress and complete requirements. Stop with `docker compose down`; the database volume persists.

## Architecture
```mermaid
flowchart LR
  UI[React UI] --> API[Spring Boot REST API]
  API --> DB[(PostgreSQL)]
  DB --- R[Requirements]
  DB --- L[Trace links]
  DB --- D[Deliveries]
```
See [requirements and ADRs](docs/architecture.md).

## Verification
Run `mvn -f backend/pom.xml verify` with Java 17 and Maven; run `npm install`, `npm test` and `npm run build` inside frontend. CI defines these checks. The local verification record is in docs/verification.md.

## API
GET and POST /api/requirements and /api/deliveries; GET and POST /api/links; PATCH /api/deliveries/{id}; DELETE /api/links/{requirement}/{delivery}. POST bodies use title, status (deliveries), or requirementId and deliveryId (links). PATCH accepts status. Link creation is idempotent.

## Limitations
Single workspace, no authentication, audit trail, release integration, or requirement editing. Completion means all linked deliveries are marked delivered, not proof of acceptance or deployment. Use locally only. No secrets are committed. Dependency lockfile and full integration tests remain future work.

MIT license.
