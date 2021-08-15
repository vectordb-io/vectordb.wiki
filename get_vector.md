
* proto 文件

```
message GetVecRequest {
  string table_name = 1;
  string key = 2;
}

message GetVecReply {
  int32 code = 1;
  string msg = 2;
  VecObj vec_obj = 3;
}

message VecObj {
  string key = 1;
  Vec vec = 2;
  string attach_value1 = 3;
  string attach_value2 = 4;
  string attach_value3 = 5;
}

message Vec {
  repeated float data = 1;
}
```

* 控制台命令演示

```
(vector-cli) 127.0.0.1:38000>  get {"table_name":"test_table_dim10", "key":"key0_test"}
{
    "code": 0,
    "msg": "get vector ok",
    "vec_obj": {
        "attach_value1": "inserter_test_attach_value1",
        "attach_value2": "inserter_test_attach_value2",
        "attach_value3": "inserter_test_attach_value3",
        "key": "key0_test",
        "vec": [
            0.350799947977066,
            0.383540153503418,
            0.09649268537759781,
            0.9368243813514709,
            0.4860029518604279,
            0.2966049611568451,
            0.2317648231983185,
            0.4419063627719879,
            0.7600482106208801,
            0.1696054637432098
        ]
    }
}
```
