The `UpdateCoreHandler` is responsible for updating existing cores in the system. It validates the request, applies changes to the database, and returns a structured response.

---

## Update Core Request

Updates the `ip` and `name` of a core by its `id`.

### Request format

```json
{
    "type": "request",
    "action": "update-core",
    "id": 2,
    "data": {
        "id": 1,
        "ip": "192.168.1.10",
        "name": "Core-1"
    }
}
```

### Fields

* `type`: must be `"request"`
* `action`: must be `"update-core"`
* `id`: unique request identifier
* `data`: **object**, required

  * `id`: **integer**, core identifier
  * `ip`: **string**, new IP address for the core
  * `name`: **string**, new name for the core

---

## Behavior

* Parses the incoming `data` into `CoresDTO`
* Validates that `data` exists and is properly formatted
* Executes an SQL `UPDATE` query on the `cores` table:

  * Updates `ip` and `name` where `id` matches
  * Returns the updated core record

---

## Successful Response

```json
{
    "type": "response",
    "id": 2,
    "status": "ok",
    "code": 200,
    "message": "Successfully updated core.",
    "data": {
        "core": {
            "id": 1,
            "ip": "192.168.1.10",
            "name": "Core-1"
        }
    }
}
```

---

## Error Responses

### Missing `data`

```json
{
    "type": "response",
    "id": 2,
    "status": "error",
    "code": 400,
    "message": "Missing data"
}
```

### Invalid request format

```json
{
    "type": "response",
    "id": 2,
    "status": "error",
    "code": 400,
    "message": "Invalid update-core request"
}
```

### Database update failure

```json
{
    "type": "response",
    "id": 2,
    "status": "error",
    "code": 400,
    "message": "Failed to update core"
}
```

---

## Status Enum

Possible values for `status`:

* `"ok"` — core updated successfully
* `"error"` — request failed due to validation or database error

---

## Notes

* Only the `ip` and `name` fields are updated; other fields remain unchanged.
* The `id` in the response matches the request `id`.
* `data.core` in the response contains the updated core record.
