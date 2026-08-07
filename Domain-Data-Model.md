# Domain Data Model

Outpost Command models two primary entities connected via a **1-to-Many** relationship:

1. **`Unit` (`units` table)**: Represents combat unit metadata for both native Nikkes and external crossover characters.
2. **`TacticalLog` (`tactical_logs` table)**: Stores unstructured combat notes, skill breakdowns, and team synergy guides linked to a parent unit via `unit_id` foreign key.

---

## Gameplay Enums (`com.nikke.outpost.enums`) 

All categorical fields are defined as Java enums and stored as `@Enumerated(EnumType.STRING)` in PostgreSQL:

| Enum Class | Allowed Values | Description |
| :--- | :--- | :--- |
| **`Manufacturer`** | `ELYSION`, `MISSILIS`, `TETRA`, `PILGRIM`, `ABNORMAL` | Archetype manufacturer (`ABNORMAL` reserved for external IPs). |
| **`Element`** | `FIRE`, `WATER`, `WIND`, `ELECTRIC`, `IRON` | Unit elemental code. |
| **`WeaponType`** | `AR`, `SMG`, `SG`, `RL`, `SR`, `MG` | Weapon classification (Assault Rifle, Shotgun, Rocket Launcher, etc.). |
| **`BurstType`** | `BURST_1`, `BURST_2`, `BURST_3` | Burst skill tier for squad rotation chains. |
| **`ClassType`** | `ATTACKER`, `DEFENDER`, `SUPPORTER` | Tactical battlefield role. |

---

## Schema Architecture

### 1. `units` Entity 
* `id` (`BIGINT`, Primary Key, Auto-increment)
* `name` (`VARCHAR`, Unique, Not Null)
* `origin_ip` (`VARCHAR`, Not Null) — e.g., `"Nikke"`, `"NieR:Automata"`, `"Chainsaw Man"`
* `manufacturer` (`VARCHAR`, Enum, Not Null)
* `element` (`VARCHAR`, Enum, Not Null)
* `weapon_type` (`VARCHAR`, Enum, Not Null)
* `burst_type` (`VARCHAR`, Enum, Not Null)
* `class_type` (`VARCHAR`, Enum, Not Null)
* `created_at` (`TIMESTAMP`, Auto-generated via `@PrePersist`)

### 2. `tactical_logs` Entity
* `id` (`BIGINT`, Primary Key, Auto-increment)
* `unit_id` (`BIGINT`, Foreign Key $\rightarrow$ `units.id`, Lazy Fetch)
* `title` (`VARCHAR`, Not Null)
* `content` (`TEXT`, Not Null) — Knowledge base source text for Phase 3 vector embeddings.
* `created_at` (`TIMESTAMP`, Auto-generated via `@PrePersist`)

---

## Core Business Rules
* **Lore Consistency Rule:** If `originIp` is anything other than `"Nikke"`, the Service layer automatically enforces `manufacturer = ABNORMAL`.
* **Cascading Operations:** Deleting a `Unit` automatically cascades and removes all attached `TacticalLog` records (`CascadeType.ALL`, `orphanRemoval = true`).