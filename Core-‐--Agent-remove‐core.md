The `RemoveCoreHandler` handles requests to delete an existing core from the system. It verifies the request contains a valid core ID and attempts to remove the corresponding database entry.

---

## Remove Core Request

Deletes a core by its ID.

### Request format

```json
{
    "type": "request",
    "action": "remove-core",
    "id": 2,
    "data": {
        "id": 123
    }
}
```

### Fields

* `type`: must be `"request"`
* `action`: must be `"remove-core"`
* `id`: request identifier (mirrored in the response)
* `data.id`: **integer**, required — ID of the core to remove

---

## Behavior

* The handler:

  * Validates that `data` exists
  * Validates that `data.id` is present and a number
  * Executes a SQL `DELETE` query on the `cores` table using the provided ID
  * Returns success if exactly one row was affected

---

## Successful Response

```json
{
    "type": "response",
    "id": 2,
    "status": "ok",
    "code": 200,
    "message": "Successfully deleted core 123"
}
```

---

## Error Responses

### Missing `data` field

```json
{
    "type": "response",
    "id": 2,
    "status": "error",
    "code": 400,
    "message": "Missing data"
}
```

### Invalid or missing `data.id` / deletion failed

```json
{
    "type": "response",
    "id": 2,
    "status": "error",
    "code": 400,
    "message": "Failed to delete core, bad request"
}
```

---

## Status Enum

Possible values for `status`:

* `"ok"` — core was successfully deleted
* `"error"` — request failed due to invalid input or deletion failure

---

## Notes

* The `id` field in the request is required and returned in the response for correlation.
* Only one core can be deleted per request; multiple deletions are not supported.
* If the core does not exist or the ID is invalid, the handler returns a `400` error.
