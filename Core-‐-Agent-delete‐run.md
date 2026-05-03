This handler deletes a run by its ID. Only **completed runs** can be removed.

---

## Delete Run Request

This request deletes a specific run from the database.

### Request format

```json
{
    "type": "request",
    "action": "delete-run",
    "id": 1,
    "data": {
        "id": 36
    }
}
```

### Fields

* `type`: must be `"request"`
* `action`: must be `"delete-run"`
* `id`: request identifier
* `data.id`: **number | string**, required

  * Run ID to delete
  * Can be integer or string convertible to integer

---

## Behavior

* Validates input and extracts `run_id`
* Checks if the run exists
* Ensures the run is **completed**:

  * `return_code != null`
  * `end_time != null`
* Deletes the run if conditions are met

---

## Successful Response

```json
{
    "type": "response",
    "id": 1,
    "status": "ok",
    "code": 200,
    "message": "Successfully deleted completed run with ID: 36"
}
```

---

## Error Responses

### Missing or invalid `data`

```json
{
    "type": "response",
    "id": 1,
    "status": "error",
    "code": 400,
    "message": "Invalid request data. Expected JSON object with 'id' field."
}
```

### Missing or invalid `id`

```json
{
    "type": "response",
    "id": 1,
    "status": "error",
    "code": 400,
    "message": "Missing or invalid 'id' field. Please provide a valid run ID."
}
```

### Invalid ID format

```json
{
    "type": "response",
    "id": 1,
    "status": "error",
    "code": 400,
    "message": "Invalid ID format"
}
```

### Run not found

```json
{
    "type": "response",
    "id": 1,
    "status": "error",
    "code": 404,
    "message": "Run with ID: 36 not found"
}
```

### Run is not completed

```json
{
    "type": "response",
    "id": 1,
    "status": "error",
    "code": 400,
    "message": "Cannot delete run with ID: 36. Run is not completed yet."
}
```

### Deletion failed (state changed)

```json
{
    "type": "response",
    "id": 1,
    "status": "error",
    "code": 400,
    "message": "Failed to delete run. The run may have been modified."
}
```

### Database error

```json
{
    "type": "response",
    "id": 1,
    "status": "error",
    "code": 500,
    "message": "Database error: ..."
}
```

---

## Status Enum

Possible values for `status`:

* `"ok"` — run successfully deleted
* `"error"` — request failed

---

## Notes

* Only completed runs can be deleted
* A run is considered completed when:

  * `return_code` is not `null`
  * `end_time` is not `null`
* The `id` in the response matches the request `id`
* Deletion is safe-guarded to prevent removing active runs
