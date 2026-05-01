This handler subscribes the client to a live execution stream for tasks. After subscribing, the client will receive real-time updates about task execution.

---

## Start Stream Request

This request subscribes the authenticated client to the `execution_stream`.

### Request format

```json
{
    "type": "request",
    "action": "start-stream",
    "id": 1
}
```

### Fields

* `type`: must be `"request"`
* `action`: must be `"start-stream"`
* `id`: request identifier
* `data`: not used

---

## Behavior

* Requires an **authenticated connection**
* Extracts `core_id` from the connection context
* Subscribes the client to the group:

  * `"execution_stream"`
* If subscription is successful, the client begins receiving real-time task execution events
* If the client is already subscribed, an error response is returned

---

## Stream Data

Once subscribed, the client will receive messages containing:

* `stdout` — standard output stream (incremental chunks)
* `return_code` — process exit code (on completion)
* `end_time` — task finish timestamp (UTC)

---

[[Stream Message Format](https://github.com/Klipar/SManager/wiki/Agent-%E2%80%90-Core-execution_stream)](https://github.com/Klipar/SManager/wiki/Agent-%E2%80%90-Core-execution_stream)

---

## Successful Response

```json
{
    "type": "response",
    "id": 1,
    "status": "ok",
    "code": 200,
    "message": "Joined execution_stream"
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

### Already subscribed

```json
{
    "type": "response",
    "id": 1,
    "status": "error",
    "code": 208,
    "message": "Already joined execution_stream"
}
```

---

## Status Enum

Possible values for `status`:

* `"ok"` — successfully subscribed to stream
* `"error"` — subscription failed

---

## Notes

* Subscription is tied to the `core_id` of the authenticated client
* Multiple clients with the same `core_id` may receive the same stream
* This handler only establishes the subscription and does not return stream data directly
* Stream events are delivered asynchronously after successful subscriptionThis handler subscribes the client to a live execution stream for tasks. After subscribing, the client will receive real-time updates about task execution.

---

## Start Stream Request

This request subscribes the authenticated client to the `execution_stream`.

### Request format

```json
{
    "type": "request",
    "action": "start-stream",
    "id": 1
}
```

### Fields

* `type`: must be `"request"`
* `action`: must be `"start-stream"`
* `id`: request identifier
* `data`: not used

---

## Behavior

* Requires an **authenticated connection**
* Extracts `core_id` from the connection context
* Subscribes the client to the group:

  * `"execution_stream"`
* If subscription is successful, the client begins receiving real-time task execution events
* If the client is already subscribed, an error response is returned

---

## Stream Data

Once subscribed, the client will receive messages containing:

* `stdout` — standard output stream (incremental chunks)
* `return_code` — process exit code (on completion)
* `end_time` — task finish timestamp (UTC)

---

[Stream Message Format](https://github.com/Klipar/SManager/wiki/Agent-%E2%80%90-Core-execution_stream)

---

## Successful Response

```json
{
    "type": "response",
    "id": 1,
    "status": "ok",
    "code": 200,
    "message": "Joined execution_stream"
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

### Already subscribed

```json
{
    "type": "response",
    "id": 1,
    "status": "error",
    "code": 208,
    "message": "Already joined execution_stream"
}
```

---

## Status Enum

Possible values for `status`:

* `"ok"` — successfully subscribed to stream
* `"error"` — subscription failed

---

## Notes

* Subscription is tied to the `core_id` of the authenticated client
* Multiple clients with the same `core_id` may receive the same stream
* This handler only establishes the subscription and does not return stream data directly
* Stream events are delivered asynchronously after successful subscription