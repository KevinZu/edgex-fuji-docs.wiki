## scheduler

`http://localhost:48085/api`

### GET ​/v1​/config
##### 获取配置
example:

`http://192.168.24.2:48085/api/v1/config`

response:
```json
{
    "Writable": {
        "ScheduleIntervalTime": 500,
        "LogLevel": "INFO"
    },
    "Clients": {
        "Logging": {
            "Host": "edgex-support-logging",
            "Port": 48061,
            "Protocol": "http"
        }
    },
    "Databases": {
        "Primary": {
            "Username": "",
            "Password": "",
            "Type": "mongodb",
            "Timeout": 5000,
            "Host": "edgex-mongo",
            "Port": 27017,
            "Name": "scheduler"
        }
    },
    "Logging": {
        "EnableRemote": true,
        "File": "/edgex/logs/edgex-support-scheduler.log"
    },
    "Registry": {
        "Host": "edgex-core-consul",
        "Port": 8500,
        "Type": "consul"
    },
    "Service": {
        "BootTimeout": 30000,
        "CheckInterval": "10s",
        "ClientMonitor": 15000,
        "Host": "edgex-support-scheduler",
        "Port": 48085,
        "Protocol": "http",
        "StartupMsg": "This is the Support Scheduler Microservice",
        "MaxResultCount": 50000,
        "Timeout": 5000
    },
    "Intervals": {
        "Midnight": {
            "Name": "midnight",
            "Start": "20180101T000000",
            "End": "",
            "Frequency": "24h",
            "Cron": "",
            "RunOnce": false
        }
    },
    "IntervalActions": {
        "ScrubAged": {
            "Host": "edgex-core-data",
            "Port": 48080,
            "Protocol": "http",
            "Name": "scrub-aged-events",
            "Method": "DELETE",
            "Target": "core-data",
            "Parameters": "",
            "Path": "/api/v1/event/removeold/age/604800000",
            "Interval": "midnight"
        },
        "ScrubPushed": {
            "Host": "edgex-core-data",
            "Port": 48080,
            "Protocol": "http",
            "Name": "scrub-pushed-events",
            "Method": "DELETE",
            "Target": "core-data",
            "Parameters": "",
            "Path": "/api/v1/event/scrub",
            "Interval": "midnight"
        }
    },
    "SecretStore": {
        "Host": "edgex-vault",
        "Port": 8200,
        "Path": "/v1/secret/edgex/scheduler/",
        "Protocol": "https",
        "Namespace": "",
        "RootCaCertPath": "/vault/config/pki/EdgeXFoundryCA/EdgeXFoundryCA.pem",
        "ServerName": "edgex-vault",
        "Authentication": {
            "AuthType": "X-Vault-Token",
            "AuthToken": ""
        },
        "AdditionalRetryAttempts": 10,
        "RetryWaitPeriod": "1s",
        "TokenFile": "/vault/config/assets/resp-init.json"
    },
    "Startup": {
        "Duration": 30,
        "Interval": 1
    }
}
```


### GET ​/v1​/interval
##### 返回所有按ID排序的时间间隔。这个时间间隔的信息包括创建和修改的时间戳，以及相关的ID、名称、开始时间、频率。如果没有找到ID的间隔，可能返回nil。

example:

`http://192.168.24.2:48085/api/v1/interval`

response:
```json
[
    {
        "Timestamps": {
            "created": 1607677084612,
            "modified": 1607677084612
        },
        "id": "416c3f1c-f715-4c8b-a9ec-a3b48c9690b6",
        "name": "midnight",
        "start": "20180101T000000",
        "frequency": "24h"
    }
]
```

### PUT ​/v1​/interval
##### 更新由提供的对象中的ID或名称标识的时间间隔。首先使用ID，其次使用name进行标识。

example:
req: `http://192.168.24.2:48085/api/v1/interval`

body:
```json
{
  "name": "for7s",
 "start": null,
  "end": null,
  "id":"c1e9ed27-1da3-4312-a408-e1e5b39eacc8",
  "frequency": "PT7S"
}
```

response: `true`

### POST ​/v1​/interval
##### 添加一个新的间隔-名称必须是唯一的。返回未知或未预料到的问题的内部服务错误(HTTP 500)。如果cron表达式字符串没有正确格式化，则抛出DataValidationException (HTTP 409)。

example:

`http://192.168.24.2:48085/api/v1/interval`

request body:
```json
{
  "name": "for5s",
 "start": null,
  "end": null,
  "frequency": "PT5S"
}
```

response:

`6e6e46e7-da93-428f-9924-02509ecc0841`

### GET ​/v1​/interval​/name​/{name}
##### 通过名字获取interval

example:
req: `http://192.168.24.2:48085/api/v1/interval/name/for7s`

respose:
```json
{
    "Timestamps": {
        "modified": 1608273978156
    },
    "id": "c1e9ed27-1da3-4312-a408-e1e5b39eacc8",
    "name": "for7s",
    "frequency": "PT7S"
}
```

### DELETE /v1​/interval​/name​/{name}
（略）

### GET /v1​/interval​/{id}
（略）

### DELETE /v1​/interval​/{id}
（略）

### GET /v1/intervalaction
##### 返回所有按ID排序的间隔事件。间隔事件信息包括ID，创建，修改，名称，间隔，目标，协议，httpMethod，地址，端口。

example:
req: `GET http://192.168.24.2:48085/api/v1/intervalaction`

response body:
```json
[
    {
        "id": "50e6b6a6-9a8c-4d2e-a0a7-a28fc74f2cf9",
        "created": 1607677084907,
        "modified": 1607677084907,
        "name": "scrub-pushed-events",
        "interval": "midnight",
        "target": "core-data",
        "protocol": "http",
        "httpMethod": "DELETE",
        "address": "edgex-core-data",
        "port": 48080,
        "path": "/api/v1/event/scrub"
    },
    {
        "id": "d93cb7fd-35b2-4362-90da-b9456b2134ca",
        "created": 1607677084909,
        "modified": 1607677084909,
        "name": "scrub-aged-events",
        "interval": "midnight",
        "target": "core-data",
        "protocol": "http",
        "httpMethod": "DELETE",
        "address": "edgex-core-data",
        "port": 48080,
        "path": "/api/v1/event/removeold/age/604800000"
    },
    {
        "id": "bfe36fbc-518c-4327-9678-3165c874731f",
        "created": 1608275006777,
        "modified": 1608275006777,
        "name": "scheduleevent-device-mqtt-01",
        "interval": "for5s",
        "target": "edgex-device-mqtt",
        "protocol": "http",
        "httpMethod": "GET",
        "address": "192.168.0.92",
        "port": 49982,
        "path": "/api/v1/device/7e583f73-4a06-44fd-b24d-0727e262b764/testping"
    }
]
```

### POST /v1/intervalaction
##### 为一个给定的、唯一的间隔动作添加一个新的间隔动作。

example:
req: `POST http://192.168.24.2:48085/api/v1/intervalaction`

body:
```json:
{
    "name":"scheduleevent-device-mqtt-01",
    "interval":"for5s",
    "target":"edgex-device-mqtt",
    "protocol":"http",
    "httpMethod":"GET",
    "address":"192.168.0.92",
    "port":49982,
    "path":"/api/v1/device/7e583f73-4a06-44fd-b24d-0727e262b764/testping",
    "parameters":null
}
```


response:

`bfe36fbc-518c-4327-9678-3165c874731f`


### PUT /v1/intervalaction
##### 更新

example:
req: `PUT http://192.168.24.2:48085/api/v1/intervalaction`

body:
```json
{
    "id":"78d2f88d-6dfd-4c0c-beb5-55841d85fac5",
    "name":"scheduleevent-device-mqtt-00002",
    "interval":"for5s",
    "target":"edgex-device-mqtt",
    "protocol":"http",
    "httpMethod":"GET",
    "address":"192.168.0.92",
    "port":49982,
    "path":"/api/v1/device/7e583f73-4a06-44fd-b24d-0727e262b764/testping",
    "parameters":null
}
```


response: `true`