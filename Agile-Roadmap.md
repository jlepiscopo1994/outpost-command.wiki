# Agile Sprint Roadmap (Phase 1)

This roadmap outlines the implementation plan for the Phase 1 Monolith REST API. Tasks are tracked using the project's GitHub Board.

---

## 🔹 Sprint 1: Domain & Persistence Layer (Active)
- [ ] **Task 1:** Implement Gameplay Enums (`Manufacturer`, `Element`, `WeaponType`, `BurstType`, `ClassType`).
- [ ] **Task 2:** Create `Unit.java` JPA Entity with `@PrePersist` timestamp hook.
- [ ] **Task 3:** Create `TacticalLog.java` JPA Entity with `@ManyToOne` relationship to `Unit`.
- [ ] **Task 4:** Implement `UnitRepository` and `TacticalLogRepository` interfaces with custom query methods.
- [ ] **Task 5:** Verify PostgreSQL container startup & execute table auto-creation test.

---

##🔹 Sprint 2: DTOs & Request Validation
- [ ] **Task 6:** Create immutable Java Records for Unit requests (`CreateUnitRequest`, `UpdateUnitRequest`).
- [ ] **Task 7:** Create immutable Java Records for Unit responses (`UnitResponse`, `UnitSummaryResponse`).
- [ ] **Task 8:** Create Java Records for Tactical Log payload data (`CreateTacticalLogRequest`, `TacticalLogResponse`).
- [ ] **Task 9:** Apply Jakarta Bean Validation annotations (`@NotBlank`, `@NotNull`) to DTOs.

---

## 🔹 Sprint 3: Service Layer & Exception Handling
- [ ] **Task 10:** Implement `UnitService` with `@Transactional` read/write operations.
- [ ] **Task 11:** Implement business validation logic (duplicate name check & crossover `ABNORMAL` manufacturer assignment).
- [ ] **Task 12:** Implement `TacticalLogService` for attaching strategy notes to units.
- [ ] **Task 13:** Build `GlobalExceptionHandler` (`@RestControllerAdvice`) for clean JSON error responses.

---

## 🔹 Sprint 4: REST Controllers & API Endpoints 
- [ ] **Task 14:** Implement `UnitController` exposing `POST /api/v1/units` and `GET /api/v1/units`.
- [ ] **Task 15:** Add request filtering to `GET /api/v1/units` by `originIp` and `burstType`.
- [ ] **Task 16:** Implement `GET /api/v1/units/{id}` endpoint returning full unit details and attached logs.
- [ ] **Task 17:** Implement `POST /api/v1/units/{id}/logs` endpoint for attaching tactical notes.