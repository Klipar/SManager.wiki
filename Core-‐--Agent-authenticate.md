The first message after establishing a connection **must** be an authentication request. This handler is responsible for validating the client using a token and binding the connection to a specific core.

---

## Authenticate Request

This request can be executed **only once per connection**. Any repeated attempt will result in an error.

### Request format

```json
{
    "type": "request",
    "action": "authenticate",
    "id": 1,
    "data": {
        "token": "TOKEN"
    }
}
```

### Fields

* `type`: must be `"request"`
* `action`: must be `"authenticate"`
* `id`: request identifier (will be mirrored in the response)
* `data.token`: **string**, required

  * Raw token provided by the client
  * Internally hashed using SHA-256 and Base64 before validation

---

## Behavior

* The handler:

  * Verifies the connection is not already authenticated
  * Validates that the client IP is available
  * Hashes the provided token (`SHA-256 + Base64`)
  * Searches for a matching record in the database (`cores` table) using:

    * `token_hash`
    * `ip`
* If successful:

  * Marks the connection as authenticated
  * Stores the core ID in the connection context

---

## Successful Response

```json
{
    "type": "response",
    "id": 1,
    "status": "ok",
    "code": 200,
    "message": "Authorized successfully!"
}
```

---

## Error Responses

### Invalid token or IP mismatch

```json
{
    "type": "response",
    "id": 1,
    "status": "error",
    "code": 401,
    "message": "Failed to authenticate. Your token invalid ur assigned to different ip address. If you using proxy you should change assigned ip."
}
```

### Missing `data` field

```json
{
    "type": "response",
    "id": 1,
    "status": "error",
    "code": 400,
    "message": "Invalid auth request, field 'data' is not exist."
}
```

### Missing or invalid `data.token`

```json
{
    "type": "response",
    "id": 1,
    "status": "error",
    "code": 400,
    "message": "Invalid auth request, field 'data.token' is not exist or not string."
}
```

### Double authentication attempt

```json
{
    "type": "response",
    "id": 1,
    "status": "error",
    "code": 401,
    "message": "Double authorization"
}
```

### Internal socket/IP error

```json
{
    "type": "response",
    "id": 1,
    "status": "error",
    "code": 500,
    "message": "Socket error, unable to check ip"
}
```

---

## Status Enum

Possible values for `status`:

* `"ok"` — request completed successfully
* `"error"` — request failed

---

## Notes

* Authentication is **IP-bound**: the token must match the client IP.
* If a proxy is used, the assigned IP must match the one stored in the system.
* The `id` in the response always matches the request `id`.
* The `data` field is not used in responses for this handler.
