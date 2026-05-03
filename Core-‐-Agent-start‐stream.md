This handler subscribes the client to a real-time stream of execution updates (`runs`). After joining, the client will continuously receive events about run creation and updates.

---

## Start Stream Request

This request initializes a subscription to the `execution_stream`.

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
* `data`: not required

---

## Behavior

* Requires an **authenticated connection**
* Subscribes the client to the `execution_stream` group
* After successful subscription:

  * Returns a full snapshot of all existing `runs`
  * Starts pushing real-time updates to the client

---

## Successful Response (Initial Snapshot)

```json
{
    "type": "response",
    "id": 1,
    "status": "ok",
    "data": {
        "runs": [
            {
                "id": 35,
                "task_id": 2,
                "core_id": 5,
                "script": "Install",
                "output": "[STDOUT] installing....\n",
                "return_code": 0,
                "start_time": "2026-05-03T17:13:10.382541",
                "end_time": "2026-05-03T17:13:12.390261"
            }
        ]
    },
    "code": 200,
    "message": "Joined execution_stream"
}
```

---

## Stream Events

After subscription, the server sends **push messages** with action `execution_stream`.

### Event format

```json
{
    "type": "request",
    "action": "execution_stream",
    "id": 0,
    "data": [
        {
            "id": 36,
            "task_id": 2,
            "core_id": 5,
            "script": "Install",
            "output": "[STDOUT] installing....\n",
            "return_code": null,
            "start_time": "2026-05-03T17:35:26.277534",
            "end_time": null
        }
    ]
}
```

### Fields

Each object in `data` represents a `run`:

* `id`: run identifier
* `task_id`: related task ID
* `core_id`: core ID (nullable)
* `script`: executed script name
* `output`: stdout/stderr output (can grow over time)
* `return_code`:

  * `null` — still running
  * `0` — success
  * non-zero — failure
* `start_time`: ISO timestamp
* `end_time`:

  * `null` — still running
  * timestamp — execution finished

---

## Update Semantics

* The same `run` can be sent multiple times as it updates:

  * initial state (started)
  * intermediate output updates
  * final state (with `end_time` and `return_code`)
* Clients should treat events as **state updates**, not unique entries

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

* `"ok"` — subscription successful
* `"error"` — request failed

---

## Notes

* Subscription is tied to `core_id` from the authenticated context
* On success, the client receives:

  1. Full snapshot (`runs`)
  2. Continuous real-time updates
* Stream messages use `"type": "request"` (server-initiated events)
* The `id` field in stream events is independent and may not match client request IDs
* Occasional `"Failed to parse JSON"` messages indicate malformed client input and are unrelated to the stream itself
