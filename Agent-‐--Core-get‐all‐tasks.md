The `GetAllTaskHandler` is responsible for retrieving all tasks from the database. It does **not require authentication data** but relies on the connection context to log actions.

---

## Get All Tasks Request

This request retrieves a full list of tasks stored in the system.

### Request format

```json
{
    "type": "request",
    "action": "get-all-tasks",
    "id": 1
}
```

### Fields

* `type`: must be `"request"`
* `action`: must be `"get-all-tasks"`
* `id`: request identifier (mirrored in the response)
* `data`: optional; not used for this request

---

## Behavior

* Executes a SQL query: `SELECT * FROM tasks`
* Returns all rows from the `tasks` table as JSON
* Each task is represented as a `Task` object
* On success:

  * Status is `"ok"`
  * `data.tasks` contains the list of all tasks
* On failure:

  * Status is `"error"`
  * `data` is `null`

---

## Successful Response

```json
{
    "type": "response",
    "id": 1,
    "status": "ok",
    "code": 200,
    "message": "Successfully extracted all tasks.",
    "data": {
        "tasks": [
            {
                "id": 1,
                "name": "Task 1",
                "description": "Example task",
                "status": "ok",
                "restart_policy": "always",
                "core_id": 2
            },
            {
                "id": 2,
                "name": "Task 2",
                "description": "Another task",
                "status": "starting",
                "restart_policy": "on-failure",
                "core_id": 1
            }
        ]
    }
}
```

---

## Error Response

```json
{
    "type": "response",
    "id": 1,
    "status": "error",
    "code": 400,
    "message": "Failed to extract tasks",
    "data": null
}
```

---

## TaskStatus Enum Values

Possible values for `Task.status`:

* `"ok"` — task completed successfully
* `"starting"` — task is currently starting
* `"failed"` — task execution failed
* `"stopped"` — task was stopped manually
* `"executed"` — task has been executed once

---

## RestartPolicy Enum Values

Possible values for `Task.restart_policy`:

* `"no"` — do not restart automatically
* `"always"` — restart automatically after completion
* `"on-failure"` — restart only if the task fails

---

## Notes

* No authentication token is required, but the connection context is used for logging.
* The `id` in the response always matches the request `id`.
* The response contains all task fields as stored in the database.
