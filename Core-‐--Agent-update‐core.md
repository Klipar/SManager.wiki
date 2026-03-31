Request for updating core:
``` Json
{
  "type": "request",
  "action": "update-core",
  "id": 1,
  "data": {
	"id":1,
	"ip":"99.99.99.99",
	"name":"new name",
	"port":33
  }
}
```
Success response
``` Json
{
    "type":"response",
    "id":1,
    "status":"ok",
    "data":{
        "cores":{
            "id":1,
            "ip":"99.99.99.99",
            "name":"new name",
            "port":33
        },
        "message":"Successfully updated core."
    },
    "code":200
}
````