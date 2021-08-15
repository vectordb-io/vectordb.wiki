
* proto 文件

```
message PingRequest {
  string msg = 1;
}

message PingReply {
  string msg = 1;
}
```

* 控制台命令演示

```
(vector-cli) 127.0.0.1:38000> ping
pang
```
