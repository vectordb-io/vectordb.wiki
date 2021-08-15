
* proto 文件

```
message ShowTablesRequest {
}

message ShowTablesReply {
  repeated string tables = 1;
}
```

* 控制台命令演示

```
(vector-cli) 127.0.0.1:38000> show tables;
{
    "tables": [
        "test_table_dim10"
    ]
}
```
