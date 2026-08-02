# OnAir Scheduling API

This API allows you to manage TV programs and place them into a broadcast schedule grid, with support for conflict detection, licensing rights windows, regional restrictions, and role-based access. This is a self-designed API for learning and portfolio purposes, modeled on real-world TV broadcast scheduling systems. Do not provide any personal information.

The API is available at `https://your-mock-id.mock.pstmn.io`

## Endpoints

- [Status](#status)
- [Programs](#programs)
  * [Get all programs](#get-all-programs)
  * [Get a single program](#get-a-single-program)
  * [Create a new program](#create-a-new-program)
  * [Update a program](#update-a-program)
  * [Delete a program](#delete-a-program)
- [Schedule](#schedule)
  * [Get the schedule grid](#get-the-schedule-grid)
  * [Get a single schedule entry](#get-a-single-schedule-entry)
  * [Create a schedule entry](#create-a-schedule-entry)
  * [Update a schedule entry](#update-a-schedule-entry)
  * [Publish a schedule entry](#publish-a-schedule-entry)
  * [Cancel a schedule entry](#cancel-a-schedule-entry)
  * [Check for scheduling conflicts](#check-for-scheduling-conflicts)
- [Rights](#rights)
  * [Get the rights window for a program](#get-the-rights-window-for-a-program)
- [API Authentication](#api-authentication)
  * [Register a new API client](#register-a-new-api-client)

## Status

**`GET /status`**

Returns the status of the API.

- `UP` indicates that the API is running as expected.
- `DOWN` indicates that the API is currently not working.

## Programs

### Get all programs

**`GET /programs`**

Returns a list of programs.

**Parameters**

| Name        | Type    | In    | Description                                                                                                     |
| ----------- | ------- | ----- | ---------------------------------------------------------------------------------------------------------------- |
| `genre`     | string  | query | Optional - Filters programs by genre. Can be one of: news, drama, sports, documentary, entertainment, kids.      |
| `results`   | integer | query | Optional - Specifies the number of results you want. Must be a number between 1 and 50. Defaults to 20.          |
| `available` | boolean | query | Optional - Filters programs by whether they currently fall within an active licensing rights window.            |

**Status codes**

| Status code     | Description                                         |
| --------------- | --------------------------------------------------- |
| 200 OK          | Indicates a successful response.                    |
| 400 Bad Request | Indicates that the parameters provided are invalid. |

### Get a single program

**`GET /programs/:programId`**

Returns a single program.

**Parameters**

| Name        | Type    | In   | Description                                       |
| ----------- | ------- | ---- | -------------------------------------------------- |
| `programId` | string  | path | Specifies the id of the program you wish to retrieve. |

**Status codes**

| Status code   | Description                                              |
| ------------- | --------------------------------------------------------- |
| 200 OK        | Indicates a successful response.                          |
| 404 Not found | Indicates that there is no program with the specified id. |

### Create a new program

**`POST /programs`**

**Parameters**

| Name                        | Type    | In     | Description                                                                    |
| --------------------------- | ------- | ------ | -------------------------------------------------------------------------------- |
| `Authorization`             | string  | header | Specifies the bearer token of the API client.                                    |
| `title`                     | string  | body   | Specifies the title of the program.                                              |
| `genre`                     | string  | body   | Specifies the genre of the program.                                              |
| `durationMinutes`           | integer | body   | Specifies the duration of the program, in minutes. Must be between 1 and 1440.   |
| `rating`                    | string  | body   | Optional. Specifies the content rating (e.g. G, PG, PG-13, R).                    |
| `language`                  | string  | body   | Optional. Specifies the primary language code (e.g. en, fr, ro).                  |
| `rightsWindow.startDate`    | string  | body   | Specifies the start date of the licensing rights window (YYYY-MM-DD).            |
| `rightsWindow.endDate`      | string  | body   | Specifies the end date of the licensing rights window (YYYY-MM-DD).              |
| `regionalRestrictions`      | array   | body   | Optional. Specifies a list of regions where the program cannot be aired.         |

**Status codes**

| Status code      | Description                                                                                        |
| ----------------- | --------------------------------------------------------------------------------------------------- |
| 201 Created       | Indicates that the program has been created successfully.                                           |
| 400 Bad Request   | Indicates that the parameters provided are invalid.                                                  |
| 401 Unauthorized  | Indicates that the request has not been authenticated. Check the response body for additional details. |

Example request body:

```json
{
  "title": "Evening News",
  "genre": "news",
  "durationMinutes": 30,
  "rating": "PG",
  "language": "en",
  "rightsWindow": {
    "startDate": "2026-01-01",
    "endDate": "2026-12-31"
  },
  "regionalRestrictions": []
}
```

### Update a program

**`PATCH /programs/:programId`**

**Parameters**

| Name              | Type   | In     | Description                                     |
| ----------------- | ------ | ------ | ------------------------------------------------ |
| `programId`       | string | path   | Specifies the program id.                        |
| `Authorization`   | string | header | Specifies the bearer token of the API client.    |
| `title`           | string | body   | Optional. Specifies the updated title.           |
| `genre`           | string | body   | Optional. Specifies the updated genre.           |
| `durationMinutes` | integer| body   | Optional. Specifies the updated duration.        |

**Status codes**

| Status code      | Description                                                                                        |
| ----------------- | --------------------------------------------------------------------------------------------------- |
| 200 OK            | Indicates that the program has been updated successfully.                                            |
| 400 Bad Request   | Indicates that the parameters provided are invalid.                                                   |
| 401 Unauthorized  | Indicates that the request has not been authenticated. Check the response body for additional details. |
| 404 Not found     | Indicates that there is no program with the specified id.                                             |

Example request body:

```json
{
  "title": "Evening News - Updated"
}
```

### Delete a program

**`DELETE /programs/:programId`**

**Parameters**

| Name            | Type   | In     | Description                                   |
| --------------- | ------ | ------ | ---------------------------------------------- |
| `programId`     | string | path   | Specifies the program id.                      |
| `Authorization` | string | header | Specifies the bearer token of the API client.  |

**Status codes**

| Status code      | Description                                                                                              |
| ----------------- | ----------------------------------------------------------------------------------------------------------- |
| 200 OK            | Indicates that the program has been deleted successfully.                                                    |
| 401 Unauthorized  | Indicates that the request has not been authenticated. Check the response body for additional details.       |
| 404 Not found     | Indicates that there is no program with the specified id.                                                     |
| 409 Conflict      | Indicates that the program is currently assigned to a schedule entry and cannot be deleted until removed.     |

## Schedule

### Get the schedule grid

**`GET /schedule`**

Returns the schedule grid for a given channel and date.

**Parameters**

| Name      | Type   | In    | Description                                                    |
| --------- | ------ | ----- | ---------------------------------------------------------------- |
| `channel` | string | query | Specifies the id of the channel you want the grid for.          |
| `date`    | string | query | Specifies the date of the grid, in YYYY-MM-DD format.            |
| `range`   | string | query | Optional. Specifies a range instead of a single date. Can be `day` (default) or `week`. |

**Status codes**

| Status code     | Description                                         |
| --------------- | ---------------------------------------------------- |
| 200 OK          | Indicates a successful response.                     |
| 400 Bad Request | Indicates that the parameters provided are invalid.  |

### Get a single schedule entry

**`GET /schedule/:scheduleId`**

**Parameters**

| Name         | Type   | In   | Description                                       |
| ------------ | ------ | ---- | -------------------------------------------------- |
| `scheduleId` | string | path | Specifies the id of the schedule entry to retrieve. |

**Status codes**

| Status code   | Description                                                       |
| ------------- | -------------------------------------------------------------------- |
| 200 OK        | Indicates a successful response.                                      |
| 404 Not found | Indicates that there is no schedule entry with the specified id.      |

### Create a schedule entry

**`POST /schedule`**

Assigns a program to a channel/time slot in the grid. The request is automatically checked for conflicts, duration mismatches, licensing rights, and regional restrictions before the entry is created.

**Parameters**

| Name             | Type   | In     | Description                                             |
| ---------------- | ------ | ------ | ---------------------------------------------------------- |
| `Authorization`  | string | header | Specifies the bearer token of the API client. Requires Scheduler or Approver role. |
| `programId`      | string | body   | Specifies the id of the program to schedule.               |
| `channelId`      | string | body   | Specifies the id of the channel.                            |
| `date`           | string | body   | Specifies the broadcast date, in YYYY-MM-DD format.         |
| `startTime`      | string | body   | Specifies the start time, in HH:MM (24h) format.            |
| `endTime`        | string | body   | Specifies the end time, in HH:MM (24h) format.               |
| `adBreaks`       | array  | body   | Optional. Specifies a list of ad break objects (`startTime`, `durationSeconds`). |

**Status codes**

| Status code      | Description                                                                                                    |
| ----------------- | ------------------------------------------------------------------------------------------------------------------- |
| 201 Created       | Indicates that the schedule entry has been created successfully.                                                     |
| 400 Bad Request   | Indicates that the parameters provided are invalid, or the program's duration does not match the slot duration.      |
| 401 Unauthorized  | Indicates that the request has not been authenticated. Check the response body for additional details.               |
| 403 Forbidden     | Indicates insufficient permissions, an active regional restriction, or that the slot falls outside the program's licensing rights window. |
| 409 Conflict      | Indicates that the requested slot overlaps with an existing schedule entry on the same channel.                       |

Example request body:

```json
{
  "programId": "prog_1001",
  "channelId": "chan_01",
  "date": "2026-08-02",
  "startTime": "20:00",
  "endTime": "20:30"
}
```

### Update a schedule entry

**`PATCH /schedule/:scheduleId`**

Moves or reschedules an entry. Entries with status `Published` or `Aired` cannot be updated through this endpoint.

**Parameters**

| Name            | Type   | In     | Description                                                        |
| --------------- | ------ | ------ | --------------------------------------------------------------------- |
| `scheduleId`    | string | path   | Specifies the schedule entry id.                                        |
| `Authorization` | string | header | Specifies the bearer token of the API client.                          |
| `date`          | string | body   | Optional. Specifies the updated broadcast date.                        |
| `startTime`     | string | body   | Optional. Specifies the updated start time.                            |
| `endTime`       | string | body   | Optional. Specifies the updated end time.                              |
| `version`       | integer| body   | Specifies the version of the entry being updated (used to detect concurrent edits). |

**Status codes**

| Status code      | Description                                                                                                          |
| ----------------- | -------------------------------------------------------------------------------------------------------------------- |
| 200 OK            | Indicates that the schedule entry has been updated successfully.                                                        |
| 400 Bad Request   | Indicates that the parameters provided are invalid.                                                                     |
| 401 Unauthorized  | Indicates that the request has not been authenticated.                                                                  |
| 404 Not found     | Indicates that there is no schedule entry with the specified id.                                                        |
| 409 Conflict      | Indicates that the entry is `Published`/`Aired` and cannot be edited directly, or that a concurrent edit was detected (the submitted `version` no longer matches the current version). |

### Publish a schedule entry

**`POST /schedule/:scheduleId/publish`**

Publishes a `Scheduled` entry, sending it toward the playout system. Requires the Approver role.

**Parameters**

| Name            | Type   | In     | Description                                                       |
| --------------- | ------ | ------ | --------------------------------------------------------------------- |
| `scheduleId`    | string | path   | Specifies the schedule entry id.                                        |
| `Authorization` | string | header | Specifies the bearer token of the API client. Requires Approver role.   |

**Status codes**

| Status code      | Description                                                                                     |
| ----------------- | --------------------------------------------------------------------------------------------------- |
| 200 OK            | Indicates that the entry has been published successfully.                                            |
| 401 Unauthorized  | Indicates that the request has not been authenticated.                                                |
| 403 Forbidden     | Indicates that the API client does not have the Approver role required to publish.                    |
| 404 Not found     | Indicates that there is no schedule entry with the specified id.                                       |
| 409 Conflict      | Indicates that the entry is not in `Scheduled` status and therefore cannot be published.               |

### Cancel a schedule entry

**`POST /schedule/:scheduleId/cancel`**

Cancels a `Scheduled` entry and frees the slot.

**Parameters**

| Name            | Type   | In     | Description                                     |
| --------------- | ------ | ------ | -------------------------------------------------- |
| `scheduleId`    | string | path   | Specifies the schedule entry id.                     |
| `Authorization` | string | header | Specifies the bearer token of the API client.        |

**Status codes**

| Status code      | Description                                                                                |
| ----------------- | ---------------------------------------------------------------------------------------------- |
| 200 OK            | Indicates that the entry has been canceled successfully.                                         |
| 401 Unauthorized  | Indicates that the request has not been authenticated.                                           |
| 404 Not found     | Indicates that there is no schedule entry with the specified id.                                  |
| 409 Conflict      | Indicates that the entry has already been `Published` or `Aired` and can no longer be canceled.   |

### Check for scheduling conflicts

**`POST /schedule/check-conflict`**

Validates a proposed slot against existing entries without saving it. Useful for showing a warning in a UI before the scheduler commits the change.

**Parameters**

| Name        | Type   | In   | Description                                    |
| ----------- | ------ | ---- | ------------------------------------------------- |
| `channelId` | string | body | Specifies the channel to check.                    |
| `date`      | string | body | Specifies the broadcast date.                      |
| `startTime` | string | body | Specifies the proposed start time.                 |
| `endTime`   | string | body | Specifies the proposed end time.                   |

**Status codes**

| Status code     | Description                                                     |
| --------------- | ------------------------------------------------------------------ |
| 200 OK          | Indicates a successful check. See the response body for the result (`hasConflict: true/false`). |
| 400 Bad Request | Indicates that the parameters provided are invalid.                |

Example request body:

```json
{
  "channelId": "chan_01",
  "date": "2026-08-02",
  "startTime": "20:15",
  "endTime": "20:45"
}
```

Example response body:

```json
{
  "hasConflict": true,
  "conflictingEntryId": "sched_5001"
}
```

## Rights

### Get the rights window for a program

**`GET /rights/:programId`**

Returns the licensing rights window and any regional restrictions for a program.

**Parameters**

| Name        | Type   | In   | Description                       |
| ----------- | ------ | ---- | ------------------------------------ |
| `programId` | string | path | Specifies the id of the program.      |

**Status codes**

| Status code   | Description                                                |
| ------------- | -------------------------------------------------------------- |
| 200 OK        | Indicates a successful response.                                 |
| 404 Not found | Indicates that there is no program with the specified id.        |

## API Authentication

All write operations (creating, updating, publishing, or canceling programs and schedule entries) require authentication. To interact with these endpoints, you need to register your API client and obtain an access token.

The endpoints that require authentication expect a bearer token sent in the `Authorization` header.

Example:

`Authorization: Bearer YOUR_TOKEN`

### Roles

| Role        | Permissions                                                            |
| ----------- | ------------------------------------------------------------------------ |
| `Viewer`    | Read-only access to programs and the schedule grid.                       |
| `Scheduler` | All Viewer permissions, plus create/edit/cancel schedule entries in `Draft` or `Scheduled` status. |
| `Approver`  | All Scheduler permissions, plus publish schedule entries.                 |

### Register a new API client

**`POST /api-clients`**

The request body needs to be in JSON format.

| Name          | Type   | In   | Description                                       |
| ------------- | ------ | ---- | ---------------------------------------------------- |
| `clientName`  | string | body | Specifies the name of the API client.                 |
| `clientEmail` | string | body | Specifies the email address of the API client.        |
| `role`        | string | body | Specifies the requested role: `Viewer`, `Scheduler`, or `Approver`. |

Note: You don't need to provide a real email address.

**Status codes**

| Status code     | Description                                                                                                |
| ---------------- | ---------------------------------------------------------------------------------------------------------- |
| 201 Created      | Indicates that the client has been registered successfully.                                                  |
| 400 Bad Request  | Indicates that the parameters provided are invalid.                                                           |
| 409 Conflict     | Indicates that an API client has already been registered with this email address. Use a different email.     |

Example request body:

```json
{
  "clientName": "Postman App",
  "clientEmail": "anca@example.com",
  "role": "Scheduler"
}
```

The response body will contain the access token.
