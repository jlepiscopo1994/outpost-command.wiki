# Agile Sprint Roadmap (Phase 1)

This roadmap outlines the implementation plan for the Phase 1 Monolith REST API. Tasks are tracked using the project's GitHub Board.

---

## 🔹 Sprint 1: Domain & Persistence Layer (Active)
- [x] **Task 1:** Implement Gameplay Enums (`Manufacturer`, `Element`, `WeaponType`, `BurstType`, `ClassType`).
- [x] **Task 2:** Create `Unit.java` JPA Entity with `@PrePersist` timestamp hook.
- [x] **Task 3:** Create `TacticalLog.java` JPA Entity with `@ManyToOne` relationship to `Unit`.
- [x] **Task 4:** Implement `UnitRepository` and `TacticalLogRepository` interfaces with custom query methods.
- [x] **Task 5:** Verify PostgreSQL container startup & execute table auto-creation test.

---

##🔹 Sprint 2: DTOs & Request Validation
- [x] **Task 6:** Create immutable Java Records for Unit requests (`CreateUnitRequest`, `UpdateUnitRequest`).
- [x] **Task 7:** Create immutable Java Records for Unit responses (`UnitResponse`, `UnitSummaryResponse`).
- [x] **Task 8:** Create Java Records for Tactical Log payload data (`CreateTacticalLogRequest`, `TacticalLogResponse`).
- [x] **Task 9:** Apply Jakarta Bean Validation annotations (`@NotBlank`, `@NotNull`) to DTOs.

---

## 🔹 Sprint 3: Service Layer & Exception Handling
- [x] **Task 10:** Implement `UnitService` with `@Transactional` read/write operations.
- [x] **Task 11:** Implement business validation logic (duplicate name check & crossover `ABNORMAL` manufacturer assignment).
- [x] **Task 12:** Implement `TacticalLogService` for attaching strategy notes to units.
- [x] **Task 13:** Build `GlobalExceptionHandler` (`@RestControllerAdvice`) for clean JSON error responses.

---

## 🔹 Sprint 4: REST Controllers & API Endpoints 
- [x] **Task 14:** Implement `UnitController` exposing `POST /api/v1/units` and `GET /api/v1/units`.
- [x] **Task 15:** Add request filtering to `GET /api/v1/units` by `originIp` and `burstType`.
- [x] **Task 16:** Implement `GET /api/v1/units/{id}` endpoint returning full unit details and attached logs.
- [x] **Task 17:** Implement `POST /api/v1/units/{id}/logs` endpoint for attaching tactical notes.


# Outpost Command — Phase 2 Engineering Roadmap

Phase 2 transitions Outpost Command from a monolithic local development application into a production-hardened, containerized, and cloud-deployed service on Amazon Web Services (AWS).

---


## Sprint Breakdown & Milestone Deliverables

### 🏃 Sprint 5: Automated Testing Suite (Quality Assurance)
* **Objective:** Establish high test coverage using JUnit 5, Mockito, MockMvc, and Testcontainers.
* **Deliverables:**
  * **Task 18:** Unit Service Tests (`JUnit 5` & `Mockito`) — Verify business lore rules (e.g., auto-assigning `ABNORMAL` manufacturer for non-Nikke crossover units).
  * **Task 19:** Controller Layer Tests (`@WebMvcTest` & `MockMvc`) — Validate REST HTTP status codes (201, 400, 409) and JSON serialization.
  * **Task 20:** Database Integration Tests (`Testcontainers`) — Validate repository queries against ephemeral PostgreSQL Docker instances.

---

### 🐳 Sprint 6: Production Containerization
* **Objective:** Package the application into an optimized, lightweight container image ready for cloud execution.
* **Deliverables:**
  * **Task 21:** Multi-Stage Dockerfile — Compile with JDK 21 and run on Alpine JRE to achieve a minimal image size (<200MB).
  * **Task 22:** Spring Boot Actuator — Expose `/actuator/health` endpoints for continuous AWS container health checks.
  * **Task 23:** Docker Compose Orchestration — Configure multi-container local execution (`outpost-app` + `outpost-db`).

---

### ☁️ Sprint 7: AWS Cloud Infrastructure & Deployment
* **Objective:** Provision cloud infrastructure and deploy the application live[cite: 747].
* **Deliverables:**
  * **Task 24:** Amazon RDS PostgreSQL — Provision a cloud database instance with `outpost_db`.
  * **Task 25:** Amazon ECR (Elastic Container Registry) — Push version-tagged production Docker images.
  * **Task 26:** Amazon ECS Fargate & ALB — Deploy serverless application tasks behind an Application Load Balancer.
  * **Task 27:** Live Production Verification — Verify live cloud Swagger UI endpoints over the public internet.