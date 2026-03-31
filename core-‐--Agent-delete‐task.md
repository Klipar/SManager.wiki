Request for deleting task:
``` Json
{
    "type":"request",
    "action":"remove-task",
    "id":1,
    "data":{
		"id":2
    }
}
```
And success response:
``` Json
{
    "type":"response",
    "id":1,
    "status":"ok",
    "data":{
        "message":"Successfully deleted task 2"
    },
    "code":200
}
```
fail response:
``` Json
{
    "type":"response",
    "id":1,
    "status":"error",
    "data":{
        "message":"Failed to delete task, bad request"
    },
    "code":400
}
```