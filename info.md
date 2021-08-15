
* proto 文件

```
message InfoRequest {
}

message InfoReply {
  string msg = 1;
}
```

* 控制台命令演示

```
(vector-cli) 127.0.0.1:38000> info
{
    "Meta": {
        "test_table_dim10": {
            "Table": {
                "dim": 10,
                "indices": [
                    "test_table_dim10#annoy#1628985904",
                    "test_table_dim10#annoy#1628985933",
                    "test_table_dim10#annoy#1628985956",
                    "test_table_dim10#annoy#1628985976"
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
