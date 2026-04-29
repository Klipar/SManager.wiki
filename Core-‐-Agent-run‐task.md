<html><head></head><body><p>This handler is responsible for executing a task script on demand. It validates the request, selects the correct script type, and delegates execution to the task manager.</p><hr><h2>Run Task Request</h2><p>This request starts execution of a task script (install, run, or delete) by task ID.</p><h3>Request format</h3><pre><code class="language-json">{
    "type": "request",
    "action": "run-task",
    "id": 1,
    "data": {
        "task_id": 42,
        "script_type": "run"
    }
}
</code></pre><hr><h2>Fields</h2><ul><li><p><code>type</code>: must be <code>"request"</code></p></li><li><p><code>action</code>: must be <code>"run-task"</code></p></li><li><p><code>id</code>: request identifier</p></li><li><p><code>data</code>:</p><ul><li><p><code>task_id</code>: <strong>integer</strong>, required — ID of the task to execute</p></li><li><p><code>script_type</code>: <strong>string</strong>, required — type of script to run</p></li></ul></li></ul><hr><h2>Script Types</h2><p>Possible values of <code>script_type</code>:</p><ul><li><p><code>"install"</code> → runs installation script (<code>install.sh</code>)</p></li><li><p><code>"run"</code> → executes main task script (<code>run.sh</code>)</p></li><li><p><code>"delete"</code> → executes cleanup script (<code>delete.sh</code>)</p></li></ul><p>Each type maps internally to a specific script stored in the task record.</p><hr><h2>Behavior</h2><ul><li><p>Validates that <code>data</code> exists</p></li><li><p>Deserializes request into <code>RunTaskDTO</code></p></li><li><p>Calls task execution via:</p><ul><li><p><code>TaskManager::run_task(task_id, script_type)</code></p></li></ul></li><li><p>Selects script from task based on <code>ScriptType</code></p></li><li><p>Executes asynchronously</p></li></ul><hr><h2>Successful Response</h2><pre><code class="language-json">{
    "type": "response",
    "id": 1,
    "status": "ok",
    "code": 200,
    "message": "Successfully started task."
}
</code></pre><hr><h2>Error Responses</h2><h3>Missing <code>data</code></h3><pre><code class="language-json">{
    "type": "response",
    "id": 1,
    "status": "error",
    "code": 400,
    "message": "Missing data"
}
</code></pre><hr><h3>Invalid request format</h3><pre><code class="language-json">{
    "type": "response",
    "id": 1,
    "status": "error",
    "code": 400,
    "message": "Invalid run-task request"
}
</code></pre><hr><h3>Task execution failure</h3><pre><code class="language-json">{
    "type": "response",
    "id": 1,
    "status": "error",
    "code": 400,
    "message": "Failed to start tasks",
    "data": {
        "error": "ERROR_MESSAGE"
    }
}
</code></pre><hr><h2>ScriptType Enum</h2><p>Internal representation of script execution type:</p><ul><li><p><code>Install</code> → <code>"install"</code></p></li><li><p><code>Run</code> → <code>"run"</code></p></li><li><p><code>Delete</code> → <code>"delete"</code></p></li></ul><h3>File mapping</h3>
Variant | Script file
-- | --
Install | install.sh
Run | run.sh
Delete | delete.sh

<hr><h2>Notes</h2><ul><li><p>Execution is asynchronous and delegated to <code>TaskManager</code></p></li><li><p>If script for selected type is missing, execution may fail inside task manager</p></li><li><p>The handler does not return execution output, only start status</p></li><li><p>Error details are optionally returned in <code>data.error</code> field</p></li></ul></body></html>