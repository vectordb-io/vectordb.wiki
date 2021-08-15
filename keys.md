
* proto 文件

```
message KeysRequest {
  string table_name = 1;
  int32 begin = 2;
  int32 limit = 3;
}

message KeysReply {
  int32 code = 1;
  string msg = 2;
  repeated string keys = 3;
}
```

* 控制台命令演示

```
(vector-cli) 127.0.0.1:38000> keys {"table_name":"test_table_dim10", "begin":0, "limit":20}
{
    "code": 0,
    "keys": [
        "key101_12870552",
        "key102_895466641",
        "key105_593962679",
        "key108_1372954804",
        "key111_1981321268",
        "key112_471348065",
        "key113_80379941",
        "key11_1026603970",
        "key11_973969139",
        "key122_2119914930",
        "key126_2048114928",
        "key133_294273699",
        "key135_2021952576",
        "key139_1856913385",
        "key139_829983930",
        "key145_555416305",
        "key147_1686320732",
        "key152_1724974422",
        "key154_1432723802",
        "key15_274719907"
    ],
    "msg": "ok"
}
```

* 控制台命令演示

```
(vector-cli) 127.0.0.1:38000> keys {"table_name":"test_table_dim10", "begin":10, "limit":5}
{
    "code": 0,
    "keys": [
        "key126_2048114928",
        "key133_294273699",
        "key135_2021952576",
        "key139_1856913385",
        "key139_829983930"
    ],
    "msg": "ok"
}
```

