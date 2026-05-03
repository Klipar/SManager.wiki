This handler subscribes the client to a real-time stream of execution updates (`runs`). After joining, the client will receive only **new updates and snapshots**, without an initial full history.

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
* Does **not** send previous runs on connect
* After subscription, the client will receive:

  * Real-time updates for new or updated runs
  * Periodic or event-based **snapshots** (full or partial state)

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

---

## Snapshot vs Update

* **Update event**:

  * Contains changes for specific runs (e.g. new run, output update, completion)
* **Snapshot event**:

  * Contains a broader state (may include multiple runs)
  * Can be sent periodically or on internal triggers

⚠️ No initial snapshot is guaranteed immediately after connection.

---

## Run Object Fields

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
* No historical data is sent on connect
* Stream messages use `"type": "request"` (server-initiated events)
* The `id` field in stream events is independent from client request IDs
* Repeated subscription attempts return an error
