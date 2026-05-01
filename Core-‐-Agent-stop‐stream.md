This handler unsubscribes the client from the execution stream. After calling this, the client will no longer receive any task execution updates.

---

## Stop Stream Request

This request removes the client from the `execution_stream`.

### Request format

```json id="z3wq9x"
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
* `data`: not used

---

## Behavior

* Requires an **authenticated connection**
* Extracts `core_id` from the connection context
* Removes the client from the group:

  * `"execution_stream"`
* If successful, the client stops receiving any stream events
* If the client is not subscribed, an error is returned

---

## Stream Lifecycle

* `start-stream` → subscribe to stream
* receive execution events (`stdout`, exit info)
* `stop-stream` → unsubscribe from stream

---

[Stream Message Format](https://github.com/Klipar/SManager/wiki/Agent-%E2%80%90-Core-execution_stream)


---

## Successful Response

```json id="4gk2lm"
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

```json id="y8p1dc"
{
    "type": "response",
    "id": 1,
    "status": "error",
    "code": 401,
    "message": "Not authenticated!..."
}
```

### Already unsubscribed

```json id="t5a9nf"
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
* `"error"` — operation failed

---

## Notes

* Unsubscription is tied to the `core_id` of the authenticated client
* Safe to call once; repeated calls return an error
* This handler only affects stream subscription and does not stop running tasks