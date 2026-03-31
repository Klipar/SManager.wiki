Extract all tasks:
``` Json
{
    "type":"request",
    "action":"get-all-tasks",
    "id":1,
    "data":{}
}
```

and response:
``` Json
{
    "type":"response",
    "id":1,
    "status":"ok",
    "data":{
        "message":"Successfully extracted all tasks.",
        "task":[
            {
                "core_id":1,
                "delete_script":"echo delete scrypt",
                "description":"task descryption",
                "id":1,
                "install_script":"echo install scrypt",
                "name":"task name 1",
                "restart_policy":"always",
                "run_script":"echo run scrypt",
                "status":"Stopped"
            },
            {
                "core_id":1,
                "delete_script":"echo delete scrypt",
                "description":"task descryption",
                "id":2,
                "install_script":"echo install scrypt",
                "name":"task name 2",
                "restart_policy":"always",
                "run_script":"echo run scrypt",
                "status":"Stopped"
            }
        ]
    },
    "code":200
}
```