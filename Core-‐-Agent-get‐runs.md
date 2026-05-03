This handler returns a full list of all execution runs stored in the system. Unlike `start-stream`, it is a one-time request and does not create a subscription.

---

## Get Runs Request

This request retrieves all runs from the database.

### Request format

```json
{
    "type": "request",
    "action": "get-runs",
    "id": 1
}
```

### Fields

* `type`: must be `"request"`
* `action`: must be `"get-runs"`
* `id`: request identifier
* `data`: not required

---

## Behavior

* Fetches all records from the `runs` table
* Returns them as a single response
* Does **not** require subscription
* Does **not** stream updates

---

## Successful Response

```json
{
    "type": "response",
    "id": 1,
    "status": "ok",
    "data": {
        "runs": [
            {
                "id": 35,
                "task_id": 2,
                "core_id": 5,
                "script": "Install",
                "output": "[STDOUT] installing....\n",
                "return_code": 0,
                "start_time": "2026-05-03T17:13:10.382541",
                "end_time": "2026-05-03T17:13:12.390261"
            }
        ]
    },
    "code": 200,
    "message": "Successfully extracted all runs."
}
```

---

## Run Object Fields

* `id`: run identifier
* `task_id`: related task ID
* `core_id`: core ID (nullable)
* `script`: executed script name
* `output`: stdout/stderr output
* `return_code`:

  * `null` — still running
  * `0` — success
  * non-zero — failure
* `start_time`: ISO timestamp
* `end_time`:

  * `null` — still running
  * timestamp — execution finished

---

## Error Response

```json
{
    "type": "response",
    "id": 1,
    "status": "error",
    "code": 400,
    "message": "Failed to extract runs"
}
```

---

## Status Enum

Possible values for `status`:

* `"ok"` — runs successfully retrieved
* `"error"` — request failed

---

## Notes

* Returns the **entire dataset** without filtering
* Can be used to manually fetch state instead of subscribing
* The `id` in the response matches the request `id`
