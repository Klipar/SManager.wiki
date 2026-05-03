This handler unsubscribes the client from the real-time `execution_stream`. After this request, the client will no longer receive run updates.

---

## Stop Stream Request

This request stops the subscription to the `execution_stream`.

### Request format

```json
{
    "type": "request",
    "action": "stop-stream",
    "id": 1
}
```

### Fields

* `type`: must be `"request"`
* `action`: must be `"stop-stream"`
* `id`: request identifier
* `data`: not required

---

## Behavior

* Requires an **authenticated connection**
* Removes the client from the `execution_stream` group
* Stops all future stream events (`execution_stream`) for this client

---

## Successful Response

```json
{
    "type": "response",
    "id": 1,
    "status": "ok",
    "code": 200,
    "message": "Left execution_stream"
}
```

---

## Error Responses

### Not authenticated

```json
{
    "type": "response",
    "id": 1,
    "status": "error",
    "code": 401,
    "message": "Not authenticated!..."
}
```

### Already unsubscribed

```json
{
    "type": "response",
    "id": 1,
    "status": "error",
    "code": 409,
    "message": "Client already left execution_stream"
}
```

---

## Status Enum

Possible values for `status`:

* `"ok"` — successfully unsubscribed
* `"error"` — request failed

---

## Notes

* After successful execution, no further `execution_stream` events will be delivered
* Safe to call after `start-stream`, but repeated calls will return an error
* The `id` in the response matches the request `id`
