* proto 文件

```
message DistVecRequest {
  repeated float vec1 = 1;
  repeated float vec2 = 2;
  string distance_type = 3;
}

message DistVecReply {
  int32 code = 1;
  string msg = 2;
  float distance = 3;
}
```

* 控制台命令演示

```
(vector-cli) 127.0.0.1:38000>  distance vector {"vector1":[1.13, 2.25, 3.73, 4.99, 3.28, 4.22, 6.21, 9.44, 8.12, 5.23], "vector2":[28.63, 22.45, 3.93, 7.93, 4.21, 8.42, 7.29, 32.44, 44.12, 12.23]}
{
    "code": 0,
    "distance": 0.6971221566200256,
    "msg": "ok"
}
```

* 控制台命令演示

```
(vector-cli) 127.0.0.1:38000>  distance vector {"vector1":[1.13, 2.25, 3.73, 4.99, 3.28, 4.22, 6.21, 9.44, 8.12, 5.23], "vector2":[28.63, 22.45, 3.93, 7.93, 4.21, 8.42, 7.29, 32.44, 44.12, 12.23], "distance_type":"cosine"}
{
    "code": 0,
    "distance": 0.6971221566200256,
    "msg": "ok"
}
```

* 控制台命令演示

```
(vector-cli) 127.0.0.1:38000>  distance vector {"vector1":[1.13, 2.25, 3.73, 4.99, 3.28, 4.22, 6.21, 9.44, 8.12, 5.23], "vector2":[28.63, 22.45, 3.93, 7.93, 4.21, 8.42, 7.29, 32.44, 44.12, 12.23], "distance_type":"inner_product"}
{
    "code": 0,
    "distance": 960.156982421875,
    "msg": "ok"
}
```

* 控制台命令演示

```
(vector-cli) 127.0.0.1:38000>  distance vector {"vector1":[1.13, 2.25, 3.73, 4.99, 3.28, 4.22, 6.21, 9.44, 8.12, 5.23], "vector2":[28.63, 22.45, 3.93, 7.93, 4.21, 8.42, 7.29, 32.44, 44.12, 12.23], "distance_type":"euclidean"}
{
    "code": 0,
    "distance": 55.37729644775391,
    "msg": "ok"
}
```


