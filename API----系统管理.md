
[获取系统版本号](https://github.com/KevinZu/edgex-fuji-docs/wiki/%E8%8E%B7%E5%8F%96%E7%B3%BB%E7%BB%9F%E7%89%88%E6%9C%AC%E5%8F%B7)

[获取指定服务配置](https://github.com/KevinZu/edgex-fuji-docs/wiki/%E8%8E%B7%E5%8F%96%E6%8C%87%E5%AE%9A%E6%9C%8D%E5%8A%A1%E9%85%8D%E7%BD%AE)


## 获取指定服务运行状态

`/v1/health/{services}`

请求示例：
`http://192.168.24.2:48090/api/v1/health/device-virtual`

应答：

```json
{
    "device-virtual": true
}
```