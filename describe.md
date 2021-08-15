
* proto 文件

```
message DescribeRequest {
  string name = 1;
}

message DescribeReply {
  int32 code = 1;
  string msg = 2;

  bool describe_table = 3;
  Table table_name = 4;

  bool describe_partition = 5;
  Partition partition = 6;

  bool describe_replica = 7;
  Replica replica = 8;
}

message Replica {
  int32 id = 1;
  string name = 2;
  string table_name = 3;
  string partition_name = 4;
  string address = 5;
  string path = 6;
}

message Partition {
  int32 id = 1;
  string name = 2;
  string table_name = 3;
  int32 replica_num = 4;
  string path = 5;
  repeated Replica replicas = 6;
}

message Table {
  string name = 1;
  int32 partition_num = 2;
  int32 replica_num = 3;
  string engine_type = 4;
  string path = 5;
  repeated Partition partitions = 6;
  repeated string indices = 7;
  int32 dim = 8;
}
```

* 控制台命令演示 discribe table

```
(vector-cli) 127.0.0.1:38000> desc test_table_dim10
{
    "code": 0,
    "msg": "desc test_table_dim10 ok",
    "table": {
        "dim": 10,
        "engine_type": "",
        "indices": [
            {
                "create_time": "2021-08-15 08:05:04",
                "name": "test_table_dim10#annoy#1628985904",
                "type": "annoy"
            },
            {
                "create_time": "2021-08-15 08:05:33",
                "name": "test_table_dim10#annoy#1628985933",
                "type": "annoy"
            },
            {
                "create_time": "2021-08-15 08:05:56",
                "name": "test_table_dim10#annoy#1628985956",
                "type": "annoy"
            },
            {
                "create_time": "2021-08-15 08:06:16",
                "name": "test_table_dim10#annoy#1628985976",
                "type": "annoy"
            }
        ],
        "name": "test_table_dim10",
        "partition_num": 8,
        "partitions": [
            "test_table_dim10#partition_0",
            "test_table_dim10#partition_1",
            "test_table_dim10#partition_2",
            "test_table_dim10#partition_3",
            "test_table_dim10#partition_4",
            "test_table_dim10#partition_5",
            "test_table_dim10#partition_6",
            "test_table_dim10#partition_7"
        ],
        "path": "/tmp/vectordb/data/test_table_dim10",
        "replica_num": 1
    }
}
```

* 控制台命令演示 discribe partition

```
(vector-cli) 127.0.0.1:38000> desc test_table_dim10#partition_3
{
    "code": 0,
    "msg": "desc test_table_dim10#partition_3 ok",
    "partition": {
        "id": 3,
        "name": "test_table_dim10#partition_3",
        "path": "/tmp/vectordb/data/test_table_dim10/3",
        "replica_num": 1,
        "replicas": [
            "test_table_dim10#partition_3#replica_0"
        ],
        "table_name": "test_table_dim10"
    }
}
```

* 控制台命令演示 discribe replica

```
(vector-cli) 127.0.0.1:38000> desc test_table_dim10#partition_3#replica_0
{
    "code": 0,
    "msg": "desc test_table_dim10#partition_3#replica_0 ok",
    "replica": {
        "address": "127.0.0.1:38000",
        "id": 0,
        "name": "test_table_dim10#partition_3#replica_0",
        "partition_name": "test_table_dim10#partition_3",
        "path": "/tmp/vectordb/data/test_table_dim10/3/0",
        "table_name": "test_table_dim10"
    }
}
```