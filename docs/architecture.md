# Requirements and decisions

| ID | Requirement | Verification |
|---|---|---|
| R1 | Register nonblank requirements and deliveries | Java validation tests; API smoke pending |
| R2 | Link records many-to-many without duplicates | Database primary/foreign keys; integration pending |
| R3 | Update delivery status and unlink records | API smoke pending |
| R4 | Show linked and complete requirements | Four Node tests |
| R5 | Persist records across restarts | Compose volume; integration pending |

## ADR-001: Modular monolith
One Spring Boot service and a React UI reduce operational overhead. No distributed transaction or service discovery is required.

## ADR-002: Relational traceability
Use a join table with composite primary key and foreign keys. Parameterized SQL keeps persistence explicit. Trade-off: schema changes need managed migrations in production; initial schema is sufficient for this MVP.

## ADR-003: Derived completion
Compute coverage and completion from links and delivery status rather than storing duplicate state. Unlinked requirements are never complete. This is a tracking heuristic, not acceptance evidence.

## ADR-004: Local deployment
Compose and same-origin reverse proxy simplify setup. No authentication is implemented; bind the UI to loopback and do not expose it publicly.
