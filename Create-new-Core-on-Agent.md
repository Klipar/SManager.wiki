Possible after Authorization. Using to add new core to Agents db
Request:
``` json
{
  "type": "request",
  "action": "new-core",
  "id": 1,
  "data": {
    "ip" : "1.2.3.4",
    "port" : 123,
    "name" : "my core"
  }
}
```
Response:
``` Json
{
    "type" : "response",
    "id":1,
    "status" : "ok",
    "data":{
        "message" : "Created successfully!",
        "token" : "KV5H1gsaScwTJ+kQ8soVjf4h/cXjiDjMlE0+VRHqRps="
    },
    "code" : 200
}
```

or if pair `IP, port` already exist in table than:
``` json
{
    "type" : "response",
    "id" : 1,
    "status" : "error",
    "data" : {
        "message" :"Core with this IP and port already exists."
    },
    "code" : 409
}

```