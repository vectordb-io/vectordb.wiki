
* proto 文件

```
message DropIndexRequest {
  repeated string index_names = 1;
}

message DropIndexReply {
  int32 code = 1;
  string msg = 2;
}
```

* 控制台命令演示 删除一个索引

```
(vector-cli) 127.0.0.1:38000> drop index test_table_dim10#annoy#1628985904
{
    "code": 0,
    "msg": "1 index dropped"
}
```

* 控制台命令演示 批量删除多个索引

```
(vector-cli) 127.0.0.1:38000> drop index {"index_names":["test_table_dim10#annoy#1628985933", "test_table_dim10#annoy#1628985956"]}
{
    "code": 0,
    "msg": "2 index dropped"
}
```
