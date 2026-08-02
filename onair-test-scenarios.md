# Test Scenarios — OnAir Scheduling API Testing Portfolio

32 scenarios, organized by category, testing the API contract defined in [`api-design.md`](api-design.md).

## Functional (CRUD)
| # | Scenario |
|---|---|
| 1 | Verify creating a program with valid metadata succeeds |
| 2 | Verify retrieving a program returns correct data |
| 3 | Verify updating program metadata succeeds |
| 4 | Verify deleting a program succeeds |
| 5 | Verify assigning a program to a schedule slot succeeds |
| 6 | Verify retrieving the schedule grid for a channel/date returns correctly ordered entries |

## Scheduling Conflict Detection (Domain-Specific)
| # | Scenario |
|---|---|
| 7 | Verify two programs cannot be scheduled on the same channel with overlapping time slots |
| 8 | Verify a program's duration matches its allocated slot duration |
| 9 | Verify ad breaks inserted within a program do not overlap with program content |
| 10 | Verify the conflict-check endpoint correctly flags an overlapping slot before it's saved |
| 11 | Verify back-to-back programs with no gap are accepted |

## Boundary / Time-Based
| # | Scenario |
|---|---|
| 12 | Verify a program that spans midnight is scheduled correctly across the day boundary |
| 13 | Verify the broadcast day boundary (e.g., 06:00) is respected when grouping programs by "day" |
| 14 | Verify minimum program duration is accepted |
| 15 | Verify maximum program duration is handled correctly or rejected per business rules |

## Business Rules (Licensing & Regional)
| # | Scenario |
|---|---|
| 16 | Verify a program cannot be scheduled outside its licensing rights window |
| 17 | Verify a program scheduled exactly at the rights window boundary is handled correctly |
| 18 | Verify a program with a regional blackout restriction cannot be scheduled for the restricted region |
| 19 | Verify a rerun cannot be scheduled to overlap with its original airing |

## State Transitions
| # | Scenario |
|---|---|
| 20 | Verify a schedule entry moves correctly through Draft → Scheduled → Published → Aired |
| 21 | Verify a "Published" entry cannot be edited without an explicit unpublish/change-request step |
| 22 | Verify canceling a "Scheduled" entry updates its status to "Canceled" and frees the slot |
| 23 | Verify an "Aired" entry cannot be retroactively edited |

## Concurrency
| # | Scenario |
|---|---|
| 24 | Verify two simultaneous edits to the same schedule slot are handled safely |
| 25 | Verify the second of two concurrent saves receives a clear conflict error rather than overwriting the first silently |

## Security / Roles
| # | Scenario |
|---|---|
| 26 | Verify a user with "Viewer" role cannot create or modify schedule entries |
| 27 | Verify only users with "Scheduler" or "Approver" roles can publish a schedule entry |
| 28 | Verify an unauthenticated request to any endpoint returns 401 |

## Referential Integrity
| # | Scenario |
|---|---|
| 29 | Verify deleting a program that is already scheduled is blocked, or cascades correctly per business rules |
| 30 | Verify deleting a channel with an active schedule grid is blocked |

## Performance
| # | Scenario |
|---|---|
| 31 | Verify retrieving a full week's schedule grid responds within an acceptable threshold |
| 32 | Verify publishing a complete daily grid completes within an acceptable threshold |

---

## Coverage Summary

| Category | Scenario Count |
|---|---|
| Functional (CRUD) | 6 |
| Scheduling conflict detection | 5 |
| Boundary/time-based | 4 |
| Business rules (licensing/regional) | 4 |
| State transitions | 4 |
| Concurrency | 2 |
| Security/Roles | 3 |
| Referential integrity | 2 |
| Performance | 2 |
| **Total** | **32** |

This distribution deliberately weights domain-specific business-rule scenarios (conflict detection, licensing, concurrency) more heavily than a generic CRUD API — reflecting where the real complexity and risk lives in a broadcast scheduling system.
