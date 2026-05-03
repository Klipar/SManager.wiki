This handler deletes all **inactive (finished)** runs from the system. A run is considered inactive if it has both a `return_code` and an `end_time`.

---

## Delete Inactive Runs Request

This request removes all completed runs from the database.

### Request format

```json
{
    "type": "request",
    "action": "delete-inactive-runs",
    "id": 1
}
```

### Fields

* `type`: must be `"request"`
* `action`: must be `"delete-inactive-runs"`
* `id`: request identifier
* `data`: not required

---

## Behavior

* Deletes all runs where:

  * `return_code IS NOT NULL`
  * `end_time IS NOT NULL`
* Active (running) tasks are **not affected**
* Returns the number of deleted records

---

## Successful Response

```json
{
    "type": "response",
    "id": 1,
    "status": "ok",
    "data": {
        "deleted_count": 10,
        "message": "Successfully deleted 10 inactive runs"
    },
    "code": 200,
    "message": "Successfully deleted 10 inactive runs"
}
```

---

## Response Fields

* `data.deleted_count`: number of deleted runs
* `data.message`: additional info message

---

## Error Response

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
* Running or incomplete runs remain untouched
* Operation is irreversible
* The `id` in the response matches the request `id`
