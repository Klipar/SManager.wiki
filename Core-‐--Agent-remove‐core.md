Request `remove-core`:
``` Json
{
    "type": "request",
    "action": "remove-core",
    "id": 1,
    "data": {
        "id":2
    }
}
```
Success response:
``` Json
{
    "type":"response",
    "id":1,
    "status":"ok",
    "data":{
        "message":"Successfully deleted core 2"
    },
    "code":200
}
```
Failed response:
``` Json
{
    "type":"response",
    "id":1,
    "status":"error",
    "data":{
        "message":"Failed to delete core, bad request"
    },
    "code":400
}
```