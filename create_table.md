* proto 文件

```
message CreateTableRequest {
  string table_name = 1;
  int32 partition_num = 2;
  int32 replica_num = 3;
  int32 dim = 4;
}

message CreateTableReply {
  int32 code = 1;
  string msg = 2;
}
```

* 控制台命令演示

```
(vector-cli) 127.0.0.1:38000>  create table {"table_name":"test_table_dim10", "dim":10, "partition_num":8, "replica_num":1}
{
    "code": 0,
    "msg": "create table test_table_dim10 ok"
}
```

* 控制台命令演示

```
(vector-cli) 127.0.0.1:38000>  create table {"table_name":"test_table_dim10", "dim":10}
{
    "code": 0,
    "msg": "create table test_table_dim10 ok"
}
```