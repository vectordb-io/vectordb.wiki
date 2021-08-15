
* proto 文件

```
message LeaveIndexRequest {
  string table_name = 1;
  uint32 left = 2;
}

message LeaveIndexReply {
  int32 code = 1;
  string msg = 2;
}
```

* 控制台命令演示 保留最新的 N 个索引，其余的全删掉。下面命令中 N = 3

```
(vector-cli) 127.0.0.1:38000> info
{
    "Meta": {
        "test_table_dim10": {
            "Table": {
                "dim": 10,
                "indices": [
                    "test_table_dim10#annoy#1628985976",
                    "test_table_dim10#annoy#1628987836",
                    "test_table_dim10#annoy#1628987839",
                    "test_table_dim10#annoy#1628987841",
                    "test_table_dim10#annoy#1628987842"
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
    }
}
(vector-cli) 127.0.0.1:38000>
(vector-cli) 127.0.0.1:38000>
(vector-cli) 127.0.0.1:38000>
(vector-cli) 127.0.0.1:38000> leave index test_table_dim10 3
{
    "code": 0,
    "msg": "2 index dropped, 3 index left"
}
(vector-cli) 127.0.0.1:38000>
(vector-cli) 127.0.0.1:38000>
(vector-cli) 127.0.0.1:38000> info
{
    "Meta": {
        "test_table_dim10": {
            "Table": {
                "dim": 10,
                "indices": [
                    "test_table_dim10#annoy#1628987839",
                    "test_table_dim10#annoy#1628987841",
                    "test_table_dim10#annoy#1628987842"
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
    }
}
```


