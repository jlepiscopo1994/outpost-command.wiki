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


# Phase 3 Architecture: Distributed Microservices, Event Mesh & AI Intelligence

![Phase 3 Target Architecture](https://github.com/jlepiscopo1994/outpost-command/blob/main/docs/images/Phase-3.png)

## 1. Architectural Vision & Core Philosophy

Phase 3 transitions the Nikke Outpost Command platform from a hardened modular monolith into a distributed, event-driven microservices ecosystem. The primary engineering goals for this phase are:

* **Domain Isolation (Database-per-Service)**: Eliminate shared state and cascading failures by enforcing bounded contexts with isolated datastores.
* **Asynchronous Decoupling**: Offload inter-service dependencies onto an Apache Kafka event backbone.
* **Zero-Trust Security**: Standardize identity federation, centralized OAuth2/OIDC token validation, and granular Role-Based Access Control (RBAC).
* **Generative & Semantic Intelligence**: Augment squad tactics, kit balancing, and custom character creation with Spring AI, vector embeddings, and cloud-native multimodal pipelines.

---

## 2. Component Breakdown & Architectural Rationale

### 🔐 1. Identity & Edge Security Layer

#### **Keycloak IAM (Identity & Access Management)**
* **Role**: Centralized identity provider for standard Commanders and Central Government Admins.
* **Reasoning**:
  * Offloads authentication, credential storage, and token issuance from downstream application services.
  * Issues standard RFC-7519 JSON Web Tokens (JWTs) embedding fine-grained claims (`ROLE_COMMANDER`, `ROLE_CENTRAL_GOVERNMENT`).
  * Enables seamless token rotation and standardized multi-tenant RBAC policies across all REST endpoints.

#### **Spring Cloud Gateway**
* **Role**: Reverse proxy, SSL termination point, unified edge router, and rate limiter.
* **Reasoning**:
  * **Unified Entry Point**: Clients interact with a single endpoint domain rather than tracking multiple microservice hosts and port configurations.
  * **Edge Token Validation**: Performs cryptographic signature verification on incoming bearer tokens before requests ever traverse the internal private network.
  * **Cross-Cutting Concerns**: Handles CORS configuration, correlation ID propagation (for distributed tracing), and path-based routing.

---

### 📦 2. Microservice Bounded Contexts

#### **`roster-service` (The Authoritative Catalog)**
* **Datastore**: Dedicated PostgreSQL (`roster_db`)
* **Role**: Single source of truth for all native Nikke entities, stats, burst stages, weapons, manufacturers, and weapon skill trees.
* **Reasoning**:
  * **JSON/Datamine Ingestion Engine**: Provides idempotent local file and remote datamine synchronization (`nikke-roster-seed.json`) to seed baseline character data automatically without mock friction.
  * **Catalog Isolation**: Changes to static character kits and game balance values do not lock or disrupt active player inventories or squad configurations.

#### **`commander-service` (Player State & Acquisition)**
* **Datastore**: Dedicated PostgreSQL (`commander_db`)
* **Role**: Manages Commander player profiles, gem balances, recruitment banners (gacha logic), and unlocked Nikke unit inventories.
* **Reasoning**:
  * **High Write-Throughput Domain**: Separates high-frequency gacha pull and inventory mutations from read-heavy catalog queries.
  * **Loose Catalog Coupling**: References Nikke units solely by their canonical `unit_id` from the `roster-service`, eliminating foreign key constraints across physical databases.

#### **`outpost-service` (Tactical Compositions & Strategy Engine)**
* **Datastore**: Dedicated PostgreSQL + `pgvector` (`outpost_db`)
* **Role**: Squad composition builder, burst synergy validator, combat log auditing, and semantic tactical recommendations.
* **Reasoning**:
  * **Synergy Validation**: Encapsulates game logic verifying squad formations (e.g., Burst I $\rightarrow$ Burst II $\rightarrow$ Burst III chains).
  * **Semantic Vector Search**: Stores high-dimensional vector embeddings of combat logs and squad compositions to deliver contextual recommendations for boss counters and team builds.

#### **`ai-scout-service` (Generative Kit Balancer & Multimodal Pipeline)**
* **Datastore**: In-memory / dedicated vector cache + Object Storage
* **Role**: AI-driven custom Nikke generation, kit balancing agent, and asset pipeline integration.
* **Reasoning**:
  * **Contextual Balance Agent**: Queries live catalog data to prevent kit over-saturation, stat power creep, and duplicate skill templates.
  * **Multimodal Asset Push**: Interacts with Diffusion/LLM APIs for dynamic unit portraits, pushes generated binary assets to **Amazon S3**, and serves cached images via **CloudFront CDNs**.

---

### ⚡ 3. Asynchronous Event Mesh (Apache Kafka)

Rather than using point-to-point synchronous REST/gRPC calls between services—which introduce tight coupling, latency chains, and cascading outages—Phase 3 uses **Apache Kafka** for guaranteed, asynchronous domain event streaming.

┌─────────────────┐       unit.discovered       ┌──────────────────┐
│ roster-service  │────────────────────────────►│ outpost-service  │
└─────────────────┘                             │ (Embeddings Sync)│
└──────────────────┘
┌─────────────────┐       unit.recruited        ┌──────────────────┐
│commander-service│────────────────────────────►│ outpost-service  │
└─────────────────┘                             │ (Inventory Sync) │
└──────────────────┘
┌─────────────────┐      squad.dispatched       ┌──────────────────┐
│ outpost-service │────────────────────────────►│ ai-scout-service │
└─────────────────┘                             │(Tactics Ingestion│
└──────────────────┘

#### Event Catalog
| Topic Name | Producer | Consumers | Business Trigger |
| :--- | :--- | :--- | :--- |
| **`unit.discovered`** | `roster-service` | `outpost-service`, `ai-scout-service` | Ingestion pipeline adds a new base unit to the catalog; downstream caches and vector indices update automatically. |
| **`unit.recruited`** | `commander-service` | `outpost-service` | A commander pulls a Nikke via gacha; unlocks that unit in their squad-builder roster. |
| **`squad.dispatched`** | `outpost-service` | `ai-scout-service`, Analytics | A squad enters a simulation/mission; tactical logs stream into the AI context pool for meta evaluation. |

---

### ☁️ 4. External Infrastructure & Cloud Assets

* **Amazon S3 & CloudFront**: Secure object store for high-resolution Nikke art and AI-generated portraits, served via edge caching.
* **OpenAI / Ollama Integration**: Powering the kit balance heuristics and prompt engineering routines within `ai-scout-service`.

---

## 3. Communication Matrix

| Source | Destination | Protocol | Authentication / Security |
| :--- | :--- | :--- | :--- |
| Client Apps | `api-gateway` | HTTPS (REST) | Keycloak Bearer JWT (`Authorization: Bearer <token>`) |
| `api-gateway` | Microservices | HTTP/2 (Internal) | Validated JWT context / Mutual TLS (mTLS) |
| `roster-service` | Apache Kafka | Kafka Protocol | SASL / SSL |
| `commander-service` | Apache Kafka | Kafka Protocol | SASL / SSL |
| `outpost-service` | Apache Kafka | Kafka Protocol | SASL / SSL |
| `ai-scout-service` | Amazon S3 | HTTPS (AWS SDK) | IAM Instance Profiles & Role ARN Delegation |