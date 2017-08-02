# mqant的RPC注意事项
mqant的rpc目前已至此三种通道

1. local进程内通信队列(基于chan)
2. rabbitmq
3. redis pub/sub

## 配置文件

local方式是默认添加的，无需配置

rabbitmq和redis都需要在server.conf的每一个模块中单独配置

### Module 配置字段示例


	{
    		"Id":"127.0.0.1:Login",
    		"Host":"127.0.0.1",
    		"ProcessID":"development",
    		"Settings":{
    			//模块自定义配置项
    		},
    		"Rabbitmq":{
    		"Uri"           :"amqp://user:pw@host:port/",
    		"Exchange"      :"xxx",
    		"ExchangeType"  :"direct",
    		"Queue"        	:"xxx",
    		"BindingKey"    :"xxx",
    		"ConsumerTag"   :"xxx"
    		},
    		"Redis":{
         		"Uri"          :"redis://:[password]@[ip]:[port]/[db]",
         		"Queue"        :"Tank001"
    		}
   	}


## Rabbitmq配置说明

Rabbitmq 可以按最简单的方式来配置,如

	"Rabbitmq":{
    		"Uri"           :"amqp://user:pw@host:port/",
    		"Exchange"      :"所有模块可以共用一个Exchange",
    		"ExchangeType"  :"direct",
    		"Queue"        	:"每一个模块,在每一个进程中queue分开",
    		"BindingKey"    :"与queue相同,rpcclient连接服务时使用",
    		"ConsumerTag"   :"随便"
    }

	详细可见上文配置文件模板


Rabbitmq 可以按最简单的方式来配置,如

	"Rabbitmq":{
    		"Uri"           :"amqp://user:pw@host:port/",
    		"Exchange"      :"所有模块可以共用一个Exchange",
    		"ExchangeType"  :"direct",
    		"Queue"        	:"每一个模块,在每一个进程中queue分开",
    		"BindingKey"    :"与queue相同,rpcclient连接服务时使用",
    		"ConsumerTag"   :"随便"
    }

	详细可见上文配置文件模板
	
## Redis配置说明
	"Redis":{
         "Uri"          :"redis://:[password]@[ip]:[port]/[db]",
         "Queue"        :"Tank001"
    }
	
	Queue需要保证全局唯一
	
> 注意事项：
> mqant对每一个Uri创建了一个连接池，每一个进程中多个模块如果共用一个uri的话就会共用这些连接池，默认情况下连接池大小为30，
> 
> 1. mqant每一个模块(Server)会占用一个连接池，因为它需要持续监控redis队列中的信息
> 2. mqant进程初始化时对每一个模块(Server)会创建一个RedisClient，它也会独占一个连接。
> 
> 因此随着模块数量的增加你需要注意连接池的占用情况（必要时需要提升连接池数量），防止导致连接不够用的情况

## RPC通信是选用原则

 按优先级选择可用的通信通道
 
 1. local
 2. rabbitmq
 3. redis

 >**注意：** 如果选择的通道通信不成功,并不会选用下一个通道，而是直接返回错误



   	