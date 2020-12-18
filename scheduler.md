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








