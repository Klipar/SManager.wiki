## Create Core Request

This handler creates a new core entry in the system and generates an authentication token for it.

---

### Request format

```json
{
    "type": "request",
    "action": "new-core",
    "id": 1,
    "data": {
        "ip": "127.0.0.1",
        "name": "core-name"
    }
}
```

### Fields

* `type`: must be `"request"`
* `action`: must be `"new-core"`
* `id`: request identifier
* `data.ip`: **string**, required

  * IP address (can include port depending on implementation, must be unique)
* `data.name`: **string**, required

  * Human-readable core name

---

## Behavior

* The handler:

  * Validates that `data` exists
  * Deserializes input into `CreateCoreDto`
  * Generates:

    * `token` (returned to client)
    * `token_hash` (stored in database)
  * Inserts a new record into the `cores` table
* The `token` is **only returned once** and is not stored in plain form

---

## Successful Response

```json
{
    "type": "response",
    "id": 1,
    "status": "ok",
    "code": 200,
    "message": "Created successfully!",
    "data": {
        "token": "GENERATED_TOKEN"
    }
}
```

---

## Error Responses

### Missing `data`

```json
{
    "type": "response",
    "id": 1,
    "status": "error",
    "code": 400,
    "message": "Missing data"
}
```

### Invalid request body

```json
{
    "type": "response",
    "id": 1,
    "status": "error",
    "code": 400,
    "message": "Invalid new-core request"
}
```

### Duplicate IP (unique constraint violation)

```json
{
    "type": "response",
    "id": 1,
    "status": "error",
    "code": 409,
    "message": "Core with this IP and port already exists."
}
```

### Internal server error

```json
{
    "type": "response",
    "id": 1,
    "status": "error",
    "code": 500,
    "message": "Failed to create new core."
}
```

---

## Status Enum

Possible values for `status`:

* `"ok"` — request completed successfully
* `"error"` — request failed

---

## Notes

* The `token` must be stored securely by the client — it is required for authentication.
* The system stores only `token_hash`, not the raw token.
* IP (and port, if included) must be unique across cores.
* The `id` in the response always matches the request `id`.
