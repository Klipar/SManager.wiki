Executing `update-task` request:
``` Json
{
    "type":"request",
    "action":"update-task",
    "id":1,
    "data":{
        "id":2,
        "name":"new name",
        "description":"task descryption",
        "install_script":"echo install scrypt",
        "run_script":"echo run scrypt",
        "delete_script":"echo delete scrypt",
        "restart_policy":"always"
    }
}
```
response:
``` Json
{
    "type":"response",
    "id":1,
    "status":"ok",
    "data":{
        "message":"Successfully updated task.",
        "task":{
            "core_id":1,
            "delete_script":"echo delete scrypt",
            "description":"task descryption",
            "id":2,
            "install_script":"echo install scrypt",
            "name":"new name",
            "restart_policy":"always",
            "run_script":"echo run scrypt",
            "status":"Stopped"
        }
    },
    "code":200
}
```