This handler deletes all **inactive (finished)** runs associated with a specific task. A run is considered inactive if it has both a `return_code` and an `end_time`.

---

## Delete Inactive Runs Request

This request removes all completed runs for the specified task from the database.

### Request format

```json
{
    "type": "request",
    "action": "delete-inactive-runs",
    "id": 1,
    "data": {
        "id": 42
    }
}
````

### Fields

* `type`: must be `"request"`
* `action`: must be `"delete-inactive-runs"`
* `id`: request identifier
* `data.id`: task identifier whose inactive runs should be deleted

---

## Behavior

* Deletes all runs where:

  * `return_code IS NOT NULL`
  * `end_time IS NOT NULL`
  * `task_id = data.id`
* Active (running) runs are **not affected**
* Returns the number of deleted records

---

## Successful Response

```json
{
    "type": "response",
    "id": 1,
    "status": "ok",
    "code": 200,
    "message": "Successfully deleted 10 inactive runs"
}
```

---

## Error Response

### Missing or Invalid Data

```json
{
    "type": "response",
    "id": 1,
    "status": "error",
    "code": 400,
    "message": "Failed to delete runs, bad request"
}
```

### Database Error

```json
{
    "type": "response",
    "id": 1,
    "status": "error",
    "code": 400,
    "message": "Failed to delete inactive runs"
}
```

---

## Status Enum

Possible values for `status`:

* `"ok"` — deletion completed successfully
* `"error"` — request failed

---

## Notes

* Only **finished runs** are deleted
* Only runs belonging to the specified `task_id` are affected
* Running or incomplete runs remain untouched
* Operation is irreversible
* The response `id` matches the request `id`

