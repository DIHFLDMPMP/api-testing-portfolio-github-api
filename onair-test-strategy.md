# Test Strategy — OnAir Scheduling API Testing Portfolio

## 1. Objective

Demonstrate API test design grounded in real broadcast-industry domain knowledge, covering scheduling conflict detection, licensing rules, state transitions, concurrency, and role-based access — for a TV program scheduling system in the style of Operative's OnAir platform.

## 2. API Under Test

- **Type:** Self-designed API contract (see [`api-design.md`](api-design.md)), since the real Operative OnAir platform has no public API
- **Test environment:** Postman Mock Server, configured with example responses matching the API design document
- **Why a mock server:** it allows a full, realistic test suite to be built and automated without requiring access to a real production broadcast system — the same approach a QA engineer would use to validate an API contract during early development, before the real backend exists

## 3. Scope

**In scope:**
- Program CRUD operations
- Schedule entry lifecycle (Draft → Scheduled → Published → Aired / Canceled)
- Scheduling conflict detection
- Licensing rights window enforcement
- Regional blackout restrictions
- Concurrency handling (optimistic locking)
- Role-based access control (Viewer / Scheduler / Approver)

**Out of scope:**
- Actual playout system integration (downstream of this API)
- EPG (Electronic Program Guide) export/sync
- Billing and ratecard management (separate Operative product area)

## 4. Testing Approach — Per-Endpoint Methodology

Each endpoint is tested using the same six-lens methodology applied across this portfolio series (functional → negative → boundary → security → state/concurrency → non-functional), with extra weight on **business-rule validation**, since this domain has more embedded business logic than a typical CRUD API:

| Lens | Applied Here |
|---|---|
| Functional | Valid program/schedule creation, retrieval, update |
| Negative | Invalid duration, missing required fields |
| Boundary | Midnight rollover, broadcast-day boundary, min/max duration |
| Business rules | Conflict detection, rights windows, regional blackout, rerun overlap |
| State/Concurrency | Status lifecycle transitions, simultaneous edits |
| Security/Roles | Viewer/Scheduler/Approver permission checks |
| Non-functional | Full-week grid retrieval performance |

## 5. Test Types Covered

| Type | Description |
|---|---|
| Functional | CRUD operations for programs and schedule entries |
| Negative | Invalid input handling |
| Boundary | Time/date edge cases |
| Business rule validation | Domain-specific rules (conflicts, rights, blackout) |
| State transition | Schedule entry lifecycle |
| Concurrency | Simultaneous edit handling |
| Security/Roles | Role-based access control |
| Referential integrity | Deletion of in-use resources |
| Performance | Grid retrieval and publish response times |

## 6. Environment

- **Mock server:** Postman Mock Server simulating the API design in `api-design.md`
- **Environment variables managed in Postman:**
  - `mock_base_url` → generated Postman mock server URL
  - `viewer_token` / `scheduler_token` / `approver_token` → simulated role tokens for access-control tests

## 7. Tools

- **Postman** — mock server configuration, request building, automated test scripts
- **Newman** — command-line execution for repeatable/CI runs
- **GitHub Actions** *(optional)* — runs the Newman suite automatically on every push

## 8. Entry & Exit Criteria

**Entry criteria:**
- API design document finalized
- Mock server configured with example responses for all defined scenarios

**Exit criteria:**
- All 32 defined test scenarios executed at least once against the mock server
- Results documented in an exported Newman HTML report

## 9. Risks & Assumptions

- Because this is a mock server, response behavior is only as accurate as the examples configured — the value of this project is in the **test design and domain reasoning**, not live system validation.
- Business rules (conflict detection, rights windows, broadcast-day boundary) are documented in `api-design.md` based on realistic industry practice, not from Operative's actual internal implementation.

## 10. Reporting

- Results captured via Newman's HTML reporter after each run (`reports/newman-html-report.html`)
- Summary of pass/fail counts included in the repository README
