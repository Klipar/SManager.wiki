Request `get-all-cores` return all cores which sawed on agent:

``` Json
{
  "type": "request",
  "action": "get-all-cores",
  "id": 1,
  "data": {}
}
```
in success:
``` json
{

    "type":"response",
    "id":1,
    "status":"ok",
    "data":{
        "cores":[
            {
                "id":1,
                "ip":"3.3.3.3",
                "name":"name 1",
                "port":3
            },
            {
                "id":2,
                "ip":"1.2.3.4",
                "name":"name 2",
                "port":999
            }
        ],
        "message":"Successfully extracted cores on this agent."
    },
    "code":200

}
```

or some fail instead.