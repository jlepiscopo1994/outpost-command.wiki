# REST API Endpoint Specification

Base Endpoint: `/api/v1`

| HTTP Method | Path | Description | Request Body | Response Status |
| :--- | :--- | :--- | :--- | :--- |
| `POST` | `/api/v1/units` | Register new combat unit | `CreateUnitRequest` | `201 Created` |
| `GET` | `/api/v1/units` | Fetch all units (supports `originIp` & `burstType` query params) | None | `200 OK` |
| `GET` | `/api/v1/units/{id}` | Fetch unit details with attached tactical logs | None | `200 OK` / `404 Not Found` |
| `POST` | `/api/v1/units/{id}/logs` | Attach a new tactical log note | `CreateTacticalLogRequest` | `201 Created` |

---

## Example Query Filters
```http
GET /api/v1/units?originIp=NieR:Automata
GET /api/v1/units?burstType=BURST_3