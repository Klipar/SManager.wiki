This section describes the actual data format of messages delivered through the execution stream.

---

## Execution Stream Message Format

After subscribing via `start-stream`, the client will receive real-time messages representing task execution events.

Each message follows the standard response wrapper, where `data` contains the stream event payload.

### General structure

```json id="6k2xv1"
{
    "type": "response",
    "id": 0,
    "status": "ok",
    "code": 200,
    "message": "stream-event",
    "data": {
        "type": "EVENT_TYPE",
        ...
    }
}
```

* `type`: always `"response"`
* `status`: always `"ok"` for stream events
* `code`: always `200`
* `message`: `"stream-event"` (constant identifier for stream messages)
* `data`: contains the actual event payload (see below)

---

## Event Types

### 1. Stdout Event

Emitted whenever a task produces new standard output.

```json id="p9t2mw"
{
    "type": "stdout",
    "run_id": 123,
    "new_output": "some output chunk"
}
```

#### Fields

* `type`: `"stdout"`
* `run_id`: **integer** — unique task run identifier
* `new_output`: **string** — newly produced output chunk (not the full output)

---

### 2. Exit Event

Emitted when a task finishes execution.

```json id="r4h8zn"
{
    "type": "exit",
    "run_id": 123,
    "return_code": 0,
    "end_time": "2026-05-01T12:00:00Z"
}
```

#### Fields

* `type`: `"exit"`
* `run_id`: **integer** — unique task run identifier
* `return_code`: **integer** — process exit code
* `end_time`: **string (ISO 8601)** — UTC timestamp of task completion

---

## Delivery Semantics

* Events are sent **incrementally** as they are produced
* `stdout` events may arrive multiple times per task
* `exit` event is sent **once per task** and marks completion
* Event order is preserved per connection

---

## Notes

* `run_id` is used to correlate events belonging to the same task
* Clients should treat `stdout` as a stream (append-only)
* Absence of an `exit` event means the task is still running
* No `stderr` is currently emitted as a separate event type (if added later, it will follow the same pattern)
