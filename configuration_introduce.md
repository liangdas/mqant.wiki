# 概述
配置文件可分为五大块

+ 应用级别配置
+ 模块(服务)配置
+ 日志配置

# 结构
配置文件是json格式

```javascript
{
    "Settings":{
    },
	"Module":{
	    "moduletype":[
            {
                "Id":"moduletype",
                "ProcessID":"development",
                "Settings":{
                }
            }
        ],
    },
    "Log": {
    }
}
```

