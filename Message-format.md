A messaging standard is used for communication:
``` Json
{
  "type": "request",
  "action": "some action",
  "id": 1,
  "data": {
    ...
  }
}
```
and response
``` json{
{
  "type": "response",
  "status": "ok",
  "id": 1,
  "data": {
   ...
  }
}
```
Explanation:
 - `id` of requedt
 - `status` can be `ok` or `error`.