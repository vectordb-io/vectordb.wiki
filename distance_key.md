
* proto 文件

```
message DistKeyRequest {
  string table_name = 1;
  string key1 = 2;
  string key2 = 3;
  string distance_type = 4;
}

message DistKeyReply {
  int32 code = 1;
  string msg = 2;
  float distance = 3;
}
```

* 控制台命令演示

```
(vector-cli) 127.0.0.1:38000> distance key test_table_dim10 key0_test key1_test
{
    "code": 0,
    "distance": 0.7120450735092163,
    "msg": "ok"
}
```

* 控制台命令演示

```
(vector-cli) 127.0.0.1:38000> distance key test_table_dim10 key0_test key1_test cosine
{
    "code": 0,
    "distance": 0.7120450735092163,
    "msg": "ok"
}
```

* 控制台命令演示

```
(vector-cli) 127.0.0.1:38000> distance key test_table_dim10 key0_test key1_test inner_product
{
    "code": 0,
    "distance": 2.891114473342896,
    "msg": "ok"
}
```

* 控制台命令演示

```
(vector-cli) 127.0.0.1:38000> distance key test_table_dim10 key0_test key1_test euclidean
{
    "code": 0,
    "distance": 1.301988363265991,
    "msg": "ok"
}
```

* 控制台命令演示

```
(vector-cli) 127.0.0.1:38000> distance key {"table_name":"test_table_dim10", "key1":"key0_test", "key2":"key1_test", "distance_type":"cosine"}
{
    "code": 0,
    "distance": 0.7120450735092163,
    "msg": "ok"
}
```

* 控制台命令演示

```
(vector-cli) 127.0.0.1:38000> distance key {"table_name":"test_table_dim10", "key1":"key0_test", "key2":"key1_test", "distance_type":"inner_product"}
{
    "code": 0,
    "distance": 2.891114473342896,
    "msg": "ok"
}
```

* 控制台命令演示

```
(vector-cli) 127.0.0.1:38000> distance key {"table_name":"test_table_dim10", "key1":"key0_test", "key2":"key1_test", "distance_type":"euclidean"}
{
    "code": 0,
    "distance": 1.301988363265991,
    "msg": "ok"
}
```


