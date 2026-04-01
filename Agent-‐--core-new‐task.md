This handler manages creation of new tasks and stores them in the database, associating each task with the authenticated core.

---

## New Task Request

Clients use this request to create a new task. The request **must include all required fields**. The `core_id` is inferred from the authenticated connection.

### Request format

```json
{
    "type": "request",
    "action": "new-task",
    "id": 1,
    "data": {
        "name": "Task Name",
        "description": "Optional description",
        "install_script": "bash install.sh",
        "run_script": "bash run.sh",
        "delete_script": "bash delete.sh",
        "restart_policy": "always"
    }
}
```

### Fields

* `type`: `"request"`
* `action`: `"new-task"`
* `id`: request identifier
* `data`:

  * `name` **string**, required — task name
  * `description` **string**, optional — human-readable description
  * `install_script` **string**, optional — script to run on installation
  * `run_script` **string**, optional — script to execute the task
  * `delete_script` **string**, optional — script to delete or clean up the task
  * `restart_policy` **string**, required — task restart behavior

    * Possible values:

      * `"no"` — do not restart
      * `"always"` — always restart
      * `"on-failure"` — restart only on failure

---

## Behavior

* Parses and validates the incoming JSON into `NewTaskRequestDTO`.
* Inserts the task into the `tasks` table with:

  * `status` defaulting to `stopped`
  * `core_id` from the authenticated connection context
* Returns the created task in the response on success.

---

## Successful Response

```json
{
    "type": "response",
    "id": 1,
    "status": "ok",
    "code": 200,
    "data": {
        "task": {
            "id": 123,
            "core_id": 1,
            "name": "Task Name",
            "description": "Optional description",
            "install_script": "bash install.sh",
            "run_script": "bash run.sh",
            "delete_script": "bash delete.sh",
            "restart_policy": "always",
            "status": "stopped"
        }
    },
    "message": "Successfully created new task."
}
```

---

## Error Responses

### Missing `data` field

```json
{
    "type": "response",
    "id": 1,
    "status": "error",
    "code": 400,
    "message": "Missing data"
}
```

### Invalid request format

```json
{
    "type": "response",
    "id": 1,
    "status": "error",
    "code": 400,
    "message": "Invalid new-task request"
}
```

### Failed to insert task

```json
{
    "type": "response",
    "id": 1,
    "status": "error",
    "code": 400,
    "message": "Failed to create new task"
}
```

---

## Status Enum

* `"ok"` — task created successfully
* `"error"` — task creation failed

---

## Notes

* Each task is linked to the core initiating the request.
* All scripts are stored as plain text and executed externally.
* `TaskStatus` defaults to `"stopped"` when a task is created.
