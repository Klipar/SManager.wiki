## Get All Cores Request

Returns a list of all registered cores.

### Request format

```json
{
    "type": "request",
    "action": "get-all-cores",
    "id": 1
}
```

### Fields

* `type`: must be `"request"`
* `action`: must be `"get-all-cores"`
* `id`: request identifier (will be mirrored in the response)
* `data`: not required

---

## Behavior

* The handler:

  * Queries the `cores` table
  * Extracts the following fields:

    * `id`
    * `ip`
    * `name`
* Returns all records as an array

---

## Successful Response

```json
{
    "type": "response",
    "id": 1,
    "status": "ok",
    "code": 200,
    "message": "Successfully extracted cores on this agent.",
    "data": {
        "cores": [
            {
                "id": 1,
                "ip": "127.0.0.1",
                "name": "core-1"
            }
        ]
    }
}
```

---

## Error Response

### No cores found / database error

```json
{
    "type": "response",
    "id": 1,
    "status": "error",
    "code": 404,
    "message": "No cores found"
}
```

---

## Status Enum

Possible values for `status`:

* `"ok"` — request completed successfully
* `"error"` — request failed

---

## Notes

* This handler does not require authentication explicitly in code, but it is expected to be used after successful authentication.
* The `data.cores` field contains an array of core objects.
* If no records are found or a database error occurs, an error response is returned.
* The `id` in the response always matches the request `id`.
