The first message after establishing a connection should be an authentication request.

## Authenticate request
It is executed only once per raised socket.
``` json
{
  "type": "request",
  "action": "authenticate",
  "id": 1,
  "data": {
    "token" : "TOKEN"
  }
}
```

Agent can response:
``` json
{
    "type" : "response",
    "id" : 1,
    "status" : "ok",
    "data" : {
        "message" : "Authorized successfully!"
    },
    "code" : 200
}
```
or
``` json
{
    "type" : "response",
    "id" : 1,
    "status" : "error",
    "data" : {
        "message" : "Unauthorized"
    },
    "code" : 401
}
```