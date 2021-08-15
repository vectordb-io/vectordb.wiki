
* proto 文件

```
message KNNGraphParam {
  int32 k = 1;
}

message AnnoyParam {
  int32 tree_num = 1;
}

message BuildIndexRequest {
  string table_name = 1;
  string index_type = 2;
  string distance_type = 3;
  AnnoyParam annoy_param = 4;
  KNNGraphParam knn_graph_param = 5;
}

message BuildIndexReply {
  int32 code = 1;
  string msg = 2;
}
```

* 控制台命令演示

```
(vector-cli) 127.0.0.1:38000> build index test_table_dim10;
{
    "code": 0,
    "msg": "build index ok"
}
```

* 控制台命令演示

```
(vector-cli) 127.0.0.1:38000> build index {"table_name":"test_table_dim10", "index_type":"annoy", "distance_type":"cosine"}
{
    "code": 0,
    "msg": "build index ok"
}
```

* 控制台命令演示

```
(vector-cli) 127.0.0.1:38000> build index {"table_name":"test_table_dim10", "index_type":"annoy", "distance_type":"inner_product"}
{
    "code": 0,
    "msg": "build index ok"
}
```

* 控制台命令演示

```
(vector-cli) 127.0.0.1:38000> build index {"table_name":"test_table_dim10", "index_type":"annoy", "distance_type":"euclidean"}
{
    "code": 0,
    "msg": "build index ok"
}
```
