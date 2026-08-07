# Architecture & Infrastructure

## Phase 1 Monolithic Base
Phase 1 uses a clean, layered monolithic architecture (Controller → Service → Repository → Database).

![Phase 1 Architecture](./docs/images/Phase-1.png)

---

## Layer Responsibilities
* **Controller Layer:** HTTP routing, REST status codes, and input validation via Hibernate Validator.
* **Service Layer:** Business rules, transactional boundaries (`@Transactional`), and Entity-to-DTO conversion using modern Java Records.
* **Repository Layer:** Spring Data JPA interface abstractions for SQL queries.
* **Database Layer:** PostgreSQL running in Docker with the `pgvector/pgvector:pg16` image to prevent database migration debt in future AI phases.

---

## Docker Container Execution
```bash
# Spin up PostgreSQL pgvector container
docker compose up -d

# Verify container status
docker ps