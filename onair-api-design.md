# API Design — OnAir Scheduling API (Broadcast Domain)

Since the real Operative OnAir platform does not expose a public API, this document defines a realistic API contract for the same problem domain (TV broadcast scheduling), based on genuine domain experience. This contract is what the test suite in this repository is built against, using a Postman Mock Server.

## Domain Context

A TV broadcast scheduling system manages **programs** (content assets) and their placement into a **schedule grid** (channel × date × time slot), while enforcing business rules around licensing, regional restrictions, and broadcast-day boundaries.

## Resources

### Program
```json
{
  "id": "prog_1001",
  "title": "Evening News",
  "genre": "News",
  "durationMinutes": 30,
  "rating": "PG",
  "language": "en",
  "rightsWindow": {
    "startDate": "2026-01-01",
    "endDate": "2026-12-31"
  },
  "regionalRestrictions": ["EU-blackout"]
}
```

### Schedule Entry
```json
{
  "id": "sched_5001",
  "programId": "prog_1001",
  "channelId": "chan_01",
  "date": "2026-08-02",
  "startTime": "20:00",
  "endTime": "20:30",
  "status": "Scheduled",
  "adBreaks": [
    { "startTime": "20:10", "durationSeconds": 120 }
  ]
}
```

## Endpoints

| Method | Endpoint | Description |
|---|---|---|
| POST | `/programs` | Create a program |
| GET | `/programs/{id}` | Retrieve program details |
| PUT | `/programs/{id}` | Update program metadata |
| DELETE | `/programs/{id}` | Delete a program |
| POST | `/schedule` | Assign a program to a channel/time slot |
| GET | `/schedule?channel={id}&date={date}` | Retrieve the schedule grid |
| PUT | `/schedule/{id}` | Move/reschedule an entry |
| POST | `/schedule/{id}/publish` | Publish a scheduled entry |
| POST | `/schedule/{id}/cancel` | Cancel a scheduled entry |
| GET | `/rights/{programId}` | Check licensing window for a program |
| POST | `/schedule/check-conflict` | Validate a proposed slot against existing entries |

## Status Codes Used

| Code | Meaning in this API |
|---|---|
| 200 | Successful GET/update |
| 201 | Resource created |
| 400 | Invalid input (validation error) |
| 401 | Missing/invalid authentication |
| 403 | Authenticated but not authorized (role or business-rule restriction, e.g. rights window) |
| 409 | Conflict (overlapping schedule, concurrent edit, entry already published) |

## Schedule Entry Status Lifecycle

```
Draft → Scheduled → Published → Aired
                 ↘ Canceled
```

- **Draft:** created but not yet placed in a confirmed slot
- **Scheduled:** placed in the grid, conflict-checked, not yet sent to playout
- **Published:** sent toward the playout system; direct edits blocked
- **Aired:** confirmed as broadcast; immutable
- **Canceled:** removed from the grid before airing

## Business Rules Enforced

1. No two schedule entries may overlap on the same channel.
2. A program's duration must match its allocated slot duration.
3. Ad breaks must fall entirely within the program's time window.
4. A schedule entry cannot be created outside its program's licensing rights window.
5. A program with a regional restriction cannot be scheduled for that region.
6. A "Published" entry requires an explicit unpublish/change-request step before editing.
7. An "Aired" entry can never be edited.
8. Concurrent edits to the same entry are resolved via optimistic locking (second writer receives a 409).

## Roles

| Role | Permissions |
|---|---|
| Viewer | Read-only access to programs and schedule |
| Scheduler | Create/edit/cancel schedule entries (Draft/Scheduled only) |
| Approver | All Scheduler permissions + publish entries |

This document is the reference contract for all test scenarios and test cases in this repository.
