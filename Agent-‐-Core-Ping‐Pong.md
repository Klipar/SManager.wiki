This handler is used to verify that the connection is alive. It does not require any input data and always responds with a success message.

---

## Ping Request

This request is used as a heartbeat mechanism to keep the connection active.

### Request format

```json
{
    "type": "request",
    "action": "ping",
    "id": 1
}
```

### Fields

* `type`: must be `"request"`
* `action`: must be `"ping"`
* `id`: request identifier
* `data`: not required

---

## Behavior

* Does not validate or use `data`
* Always returns a successful response
* Can be sent periodically to prevent connection timeout

---

## Successful Response

```json
{
    "type": "response",
    "id": 1,
    "status": "ok",
    "code": 200,
    "message": "Pong!"
}
```

---

## Status Enum

Possible values for `status`:

* `"ok"` — request processed successfully
* `"error"` — not used in this handler

---

## Notes

* Recommended interval: less than **60 seconds**
* If no messages (including `ping`) are received within **60 seconds**, the connection may be considered inactive and closed
* The `id` in the response always matches the request `id`
* This handler does not return any `data` field
