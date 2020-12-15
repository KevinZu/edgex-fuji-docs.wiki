## 获取服务指标（metrics）

`/v1/metrics/{services}`

请求示例：

`http://192.168.24.2:48090/api/v1/metrics/consul`

应答(body):

```json
[
    {
        "Success": false,
        "errorMessage": "exit status 1",
        "executor": "docker",
        "operation": "metrics",
        "service": "consul"
    }
]
```
