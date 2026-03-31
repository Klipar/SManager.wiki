Create new task on agent:
``` Json
{
  "type": "request",
  "action": "new-task",
  "id": 1,
  "data": {
	"name" : "task name",
	"description" : "task descryption",
	"install_script" : "echo install scrypt",
	"run_script" : "echo run scrypt",
	"delete_script" : "echo delete scrypt",
	"restart_policy" : "always"
  }
}
```
and response would be:
``` Json
{
    "type":"response",
    "id":1,
    "status":"ok",
    "data":{
        "message":"Successfully created new task.",
        "task":{
            "core_id":1,
            "delete_script":"echo delete scrypt",
            "description":"task descryption",
            "id":2,
            "install_script":"echo install scrypt",
            "name":"task name",
            "restart_policy":"always",
            "run_script":"echo run scrypt",
            "status":"Stopped"
        }
    },
    "code":200
}
```
of some fail.
