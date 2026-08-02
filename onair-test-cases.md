# Test Cases — OnAir Scheduling API Testing Portfolio

Detailed test cases for all 32 scenarios defined in [`test-scenarios.md`](test-scenarios.md). API contract reference: [`api-design.md`](api-design.md).

---

## Functional (CRUD)

### TC-01 — Create valid program
- **Endpoint:** `POST /programs`
- **Steps:** Send POST with `title`, `durationMinutes`, `genre`
- **Expected Result:** Status 201; response contains new `id` and matching fields
- **Priority:** High

### TC-02 — Retrieve program
- **Endpoint:** `GET /programs/{id}`
- **Steps:** Send GET using an existing program ID
- **Expected Result:** Status 200; response `id` matches the requested program
- **Priority:** High

### TC-03 — Update program metadata
- **Endpoint:** `PUT /programs/{id}`
- **Steps:** Send PUT with an updated `title`
- **Expected Result:** Status 200; response reflects the updated title
- **Priority:** Medium

### TC-04 — Delete program
- **Endpoint:** `DELETE /programs/{id}`
- **Steps:** Send DELETE on a program not currently scheduled
- **Expected Result:** Status 200/204; subsequent GET on the same ID returns 404
- **Priority:** Medium

### TC-05 — Assign program to schedule slot
- **Endpoint:** `POST /schedule`
- **Steps:** Send POST with `programId`, `channelId`, `date`, `startTime`, `endTime`
- **Expected Result:** Status 201; response contains new schedule entry `id`, status `Draft` or `Scheduled`
- **Priority:** High

### TC-06 — Retrieve schedule grid
- **Endpoint:** `GET /schedule?channel={id}&date={date}`
- **Steps:** Send GET for a channel/date with multiple existing entries
- **Expected Result:** Status 200; entries returned sorted by `startTime`
- **Priority:** Medium

---

## Scheduling Conflict Detection

### TC-07 — Overlapping slot rejected
- **Endpoint:** `POST /schedule`
- **Steps:** Attempt to schedule a program on Channel 1, 20:00–21:00, when another program already occupies 20:30–21:30
- **Expected Result:** Status 409; error identifies the overlapping entry
- **Priority:** High

### TC-08 — Duration mismatch flagged
- **Endpoint:** `POST /schedule`
- **Steps:** Schedule a 45-minute program into a 30-minute slot
- **Expected Result:** Status 400; error indicates duration/slot mismatch
- **Priority:** Medium

### TC-09 — Ad break overlap rejected
- **Endpoint:** `POST /schedule`
- **Steps:** Add an ad break starting after the program's end time
- **Expected Result:** Status 400; error indicates ad break falls outside program window
- **Priority:** Medium

### TC-10 — Conflict-check endpoint flags overlap
- **Endpoint:** `POST /schedule/check-conflict`
- **Steps:** Submit a proposed slot that overlaps an existing entry
- **Expected Result:** Status 200; response body `hasConflict: true` with conflicting entry ID
- **Priority:** High

### TC-11 — Back-to-back programs accepted
- **Endpoint:** `POST /schedule`
- **Steps:** Schedule Program A 20:00–21:00 and Program B 21:00–22:00 on the same channel
- **Expected Result:** Both succeed with status 201; no conflict flagged
- **Priority:** Medium

---

## Boundary / Time-Based

### TC-12 — Midnight rollover handled
- **Endpoint:** `POST /schedule`
- **Steps:** Schedule a program 23:30–00:30
- **Expected Result:** Status 201; entry correctly spans two calendar dates without splitting incorrectly
- **Priority:** High

### TC-13 — Broadcast day boundary respected
- **Endpoint:** `GET /schedule?channel={id}&date={date}`
- **Steps:** Request the grid for a "day" defined as 06:00–05:59, and verify a program airing at 01:00 is grouped under the previous broadcast day
- **Expected Result:** Status 200; program correctly attributed to the broadcast day, not the calendar day
- **Priority:** Medium

### TC-14 — Minimum duration accepted
- **Endpoint:** `POST /programs`
- **Steps:** Create a program with `durationMinutes=1`
- **Expected Result:** Status 201; program created successfully
- **Priority:** Low

### TC-15 — Maximum duration handled
- **Endpoint:** `POST /programs`
- **Steps:** Create a program with `durationMinutes=1440` (24 hours)
- **Expected Result:** Status 201 if within policy, or 400 with a clear limit-exceeded error — document actual observed behavior
- **Priority:** Low

---

## Business Rules (Licensing & Regional)

### TC-16 — Rights window enforced
- **Endpoint:** `POST /schedule`
- **Steps:** Attempt to schedule a program for a date outside its `rightsWindow`
- **Expected Result:** Status 403; error references rights/licensing restriction
- **Priority:** High

### TC-17 — Rights window boundary date
- **Endpoint:** `POST /schedule`
- **Steps:** Schedule a program exactly on its `rightsWindow.endDate`
- **Expected Result:** Status 201; entry accepted as the boundary date is inclusive (per documented rule)
- **Priority:** Medium

### TC-18 — Regional blackout enforced
- **Endpoint:** `POST /schedule`
- **Steps:** Attempt to schedule a program with `regionalRestrictions: ["EU-blackout"]` for a channel in the EU region
- **Expected Result:** Status 403; error references regional restriction
- **Priority:** High

### TC-19 — Rerun overlap rejected
- **Endpoint:** `POST /schedule`
- **Steps:** Attempt to schedule a rerun of a program that overlaps its original airing time
- **Expected Result:** Status 409; error indicates conflict with original airing
- **Priority:** Medium

---

## State Transitions

### TC-20 — Full lifecycle transition
- **Endpoint:** `POST /schedule` → `/publish` → mark aired
- **Steps:** Move an entry through Draft → Scheduled → Published → Aired
- **Expected Result:** Each transition returns 200; final status is `Aired`
- **Priority:** High

### TC-21 — Published entry immutable
- **Endpoint:** `PUT /schedule/{id}`
- **Steps:** Attempt to directly edit a "Published" entry
- **Expected Result:** Status 409; error indicates a change request/unpublish is required
- **Priority:** Medium

### TC-22 — Cancel frees the slot
- **Endpoint:** `POST /schedule/{id}/cancel`
- **Steps:** Cancel a "Scheduled" entry, then attempt to schedule a new program in the same slot
- **Expected Result:** Cancel returns 200 with status `Canceled`; new scheduling in the freed slot succeeds
- **Priority:** Medium

### TC-23 — Aired entry immutable
- **Endpoint:** `PUT /schedule/{id}`
- **Steps:** Attempt to edit an entry with status `Aired`
- **Expected Result:** Status 409; error indicates aired entries cannot be modified
- **Priority:** High

---

## Concurrency

### TC-24 — Concurrent edit conflict
- **Endpoint:** `PUT /schedule/{id}` (x2, simulated)
- **Steps:** Send two near-simultaneous updates to the same entry with different data
- **Expected Result:** Second request returns 409 Conflict rather than silently overwriting
- **Priority:** High

### TC-25 — Conflict error clarity
- **Endpoint:** `PUT /schedule/{id}`
- **Steps:** Trigger a concurrent-edit conflict (as in TC-24) and inspect the error response
- **Expected Result:** Response clearly states the entry was modified since it was last read (optimistic locking failure), not a generic error
- **Priority:** Medium

---

## Security / Roles

### TC-26 — Viewer role blocked from editing
- **Endpoint:** `POST /schedule`
- **Steps:** Send request using a "Viewer" role token
- **Expected Result:** Status 403; error indicates insufficient permissions
- **Priority:** High

### TC-27 — Only Scheduler/Approver can publish
- **Endpoint:** `POST /schedule/{id}/publish`
- **Steps:** Attempt to publish using a "Scheduler" token, then again using a "Viewer" token
- **Expected Result:** Scheduler request succeeds (200); Viewer request fails (403)
- **Priority:** High

### TC-28 — Unauthenticated request blocked
- **Endpoint:** Any endpoint, e.g. `GET /schedule`
- **Steps:** Send request with no auth token
- **Expected Result:** Status 401
- **Priority:** High

---

## Referential Integrity

### TC-29 — Delete scheduled program blocked
- **Endpoint:** `DELETE /programs/{id}`
- **Steps:** Attempt to delete a program currently assigned to a schedule slot
- **Expected Result:** Status 409; error indicates the program is in use and must be removed from the schedule first
- **Priority:** Medium

### TC-30 — Delete channel with active grid blocked
- **Endpoint:** `DELETE /channels/{id}`
- **Steps:** Attempt to delete a channel that has active schedule entries
- **Expected Result:** Status 409; error indicates the channel has an active schedule
- **Priority:** Low

---

## Performance

### TC-31 — Full week grid performance
- **Endpoint:** `GET /schedule?channel=1&range=week`
- **Steps:** Request a full week of schedule data for one channel
- **Expected Result:** Status 200; response time < 1500ms
- **Priority:** Low

### TC-32 — Publish full daily grid performance
- **Endpoint:** `POST /schedule/{id}/publish` (batch/daily grid)
- **Steps:** Publish a full day's grid of entries for one channel
- **Expected Result:** Status 200; completes within an acceptable threshold (e.g. < 3000ms)
- **Priority:** Low

---

## Summary Table

| ID | Title | Category | Priority |
|---|---|---|---|
| TC-01 | Create valid program | Functional | High |
| TC-02 | Retrieve program | Functional | High |
| TC-03 | Update program metadata | Functional | Medium |
| TC-04 | Delete program | Functional | Medium |
| TC-05 | Assign program to schedule slot | Functional | High |
| TC-06 | Retrieve schedule grid | Functional | Medium |
| TC-07 | Overlapping slot rejected | Conflict detection | High |
| TC-08 | Duration mismatch flagged | Conflict detection | Medium |
| TC-09 | Ad break overlap rejected | Conflict detection | Medium |
| TC-10 | Conflict-check endpoint flags overlap | Conflict detection | High |
| TC-11 | Back-to-back programs accepted | Conflict detection | Medium |
| TC-12 | Midnight rollover handled | Boundary | High |
| TC-13 | Broadcast day boundary respected | Boundary | Medium |
| TC-14 | Minimum duration accepted | Boundary | Low |
| TC-15 | Maximum duration handled | Boundary | Low |
| TC-16 | Rights window enforced | Business rules | High |
| TC-17 | Rights window boundary date | Business rules | Medium |
| TC-18 | Regional blackout enforced | Business rules | High |
| TC-19 | Rerun overlap rejected | Business rules | Medium |
| TC-20 | Full lifecycle transition | State transition | High |
| TC-21 | Published entry immutable | State transition | Medium |
| TC-22 | Cancel frees the slot | State transition | Medium |
| TC-23 | Aired entry immutable | State transition | High |
| TC-24 | Concurrent edit conflict | Concurrency | High |
| TC-25 | Conflict error clarity | Concurrency | Medium |
| TC-26 | Viewer role blocked from editing | Security/Roles | High |
| TC-27 | Only Scheduler/Approver can publish | Security/Roles | High |
| TC-28 | Unauthenticated request blocked | Security/Roles | High |
| TC-29 | Delete scheduled program blocked | Referential integrity | Medium |
| TC-30 | Delete channel with active grid blocked | Referential integrity | Low |
| TC-31 | Full week grid performance | Performance | Low |
| TC-32 | Publish full daily grid performance | Performance | Low |
