* proto 文件

```
message DropTableRequest {
  string table_name = 1;
}

message DropTableReply {
  int32 code = 1;
  string msg = 2;
}
```

* 控制台命令演示

```
(vector-cli) 127.0.0.1:38000> drop table test_table_dim10
{
    "code": 0,
    "msg": "drop table test_table_dim10 ok"
}
```
