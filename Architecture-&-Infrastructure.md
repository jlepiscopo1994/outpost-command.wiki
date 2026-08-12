# Architecture & Infrastructure

## Phase 1 Monolithic Base
Phase 1 uses a clean, layered monolithic architecture (Controller → Service → Repository → Database).

<img width="782" height="1114" alt="Phase-1" src="https://github.com/user-attachments/assets/663c6821-4ac4-4ad2-8da4-675e2e855c7e" />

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
```


# Architecture & Infrastructure (Phase 2)

Outpost Command uses a production-ready, cloud-native architecture built with **Java 21** and **Spring Boot 3.x**. 

In Phase 2, the application transitioned from local containerized execution to an **automated, tested, containerized, and cloud-ready backend platform** deployed on **Amazon Web Services (AWS)** with decoupled **Amazon S3** object storage.

---

## System Architecture Diagram

This diagram maps the client layer, cloud runtime infrastructure on AWS, persistent cloud storage, and the automated testing/CI-CD pipeline.

![Outpost Command Phase 2 Architecture](https://raw.githubusercontent.com/jlepiscopo1994/outpost-command/a83cd6e9b26d67237b6aafc15aa8c4c012a9d3d2/docs/images/Phase-2.png)