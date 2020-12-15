
[获取系统版本号](https://github.com/KevinZu/edgex-fuji-docs/wiki/%E8%8E%B7%E5%8F%96%E7%B3%BB%E7%BB%9F%E7%89%88%E6%9C%AC%E5%8F%B7)


## 获取指定服务配置

请求：

`
GET /v1/config/{services}
`

例如，请求URL：

`
http://192.168.24.2:48090/api/v1/config/edgex-device-modbus
`


应答body:

```json
{
    "configuration": {
        "edgex-device-modbus": {
            "Clients": {
                "Data": {
                    "Host": "edgex-core-data",
                    "Name": "edgex-core-data",
                    "Port": 48080,
                    "Protocol": "http",
                    "Timeout": 50000
                },
                "Logging": {
                    "Host": "edgex-support-logging",
                    "Name": "edgex-support-logging",
                    "Port": 48061,
                    "Protocol": "http",
                    "Timeout": 0
                },
                "Metadata": {
                    "Host": "edgex-core-metadata",
                    "Name": "edgex-core-metadata",
                    "Port": 48081,
                    "Protocol": "http",
                    "Timeout": 50000
                }
            },
            "Device": {
                "DataTransform": true,
                "InitCmd": "",
                "InitCmdArgs": "",
                "MaxCmdOps": 128,
                "MaxCmdValueLen": 256,
                "ProfilesDir": "./res/example",
                "RemoveCmd": "",
                "RemoveCmdArgs": ""
            },
            "DeviceList": [
                {
                    "AutoEvents": null,
                    "Description": "This device is a product for monitoring and controlling digital inputs and outputs over a LAN.",
                    "Labels": [
                        "Air conditioner",
                        "modbus TCP"
                    ],
                    "Name": "Modbus-TCP-test-device",
                    "Profile": "Test.Device.Modbus.Profile",
                    "Protocols": {
                        "modbus-tcp": {
                            "Address": "192.168.28.76",
                            "Port": "1502",
                            "UnitID": "1"
                        }
                    }
                },
                {
                    "AutoEvents": null,
                    "Description": "This device is a product for monitoring and controlling digital inputs and outputs over a LAN.",
                    "Labels": [
                        "Air conditioner",
                        "modbus RTU"
                    ],
                    "Name": "Modbus-RTU-test-device",
                    "Profile": "Test.Device.Modbus.Profile",
                    "Protocols": {
                        "modbus-rtu": {
                            "Address": "/dev/ttyS1",
                            "BaudRate": "19200",
                            "DataBits": "8",
                            "Parity": "N",
                            "StopBits": "1",
                            "UnitID": "1"
                        }
                    }
                }
            ],
            "Driver": null,
            "Logging": {
                "EnableRemote": false,
                "File": "./device-Modbus.log"
            },
            "Registry": {
                "CheckInterval": "10s",
                "FailLimit": 3,
                "FailWaitTime": 10,
                "Host": "edgex-core-consul",
                "Port": 8500,
                "Timeout": 0,
                "Type": "consul"
            },
            "Service": {
                "AsyncBufferSize": 16,
                "ConnectRetries": 3,
                "EnableAsyncReadings": true,
                "Host": "edgex-device-modbus",
                "Labels": [],
                "OpenMsg": "device modbus started",
                "Port": 49991,
                "Timeout": 5000
            },
            "Watchers": null,
            "Writable": {
                "LogLevel": "DEBUG"
            }
        }
    }
}
```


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