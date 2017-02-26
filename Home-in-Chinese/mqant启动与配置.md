mqant服务器的启动非常简单

	conf.LoadConfig(f.Name()) //加载配置文件
	app:=mqant.CreateApp()
	app.Configure(conf.Conf)  //配置信息
	//app.Route("Chat",ChatRoute)
	app.Run(gate.Module(),	//这是默认网关模块,是必须的支持 TCP,websocket,MQTT协议
			login.Module(), //这是用户登录验证模块
			chat.Module())  //这是聊天模块

app.Run(...)加入所有编写好的模块即可


#mqant服务器启动命令
mqant服务器被编译以后是一个可执行的二进制文件,这里假设名为server

linux运行命令为

server -group [groupName]

如果启动时不传group参数则默认为development
#mqant服务器启动流程
mqant服务器首先会从配置文件中导出配置的module列表的配置参数

然后根据module中Group参数来判断该进程是否初始化这个模块

因此配置文件中module的Group参数最终决定了这个模块会运行在哪一个进程中,这里为以后分布式部署做好铺垫

#mqant配置文件
配置文件模板

	{
		"Module":{
	        "Gate":[
	                {
	                    //Id在整个Module中必须唯一,不能重复
	                    "Id":"127.0.0.1:Gate",
	                    //这个模块所属分组,非常重要,进程会根据该参数来判断是否需要运行该模块 [development]为默认值代表开发环境
	                    "Group":"development",
	                    //127.0.0.1代表本机都启动
	                    "Host":"127.0.0.1",
	                    "Settings":{
	                        "WSAddr":      	 "0.0.0.0:3653",
	                        "TCPAddr":     	 "0.0.0.0:3563",
	                        "MaxMsgLen":     4096,
	                        "HTTPTimeout":   10,
	                        "MaxConnNum" :   20000,
	                        "Tls"        :   false,
	                        "Cert"       :   "",
	                        "Key"        :   "",
	                        //Session持久化心跳包 单位/秒
	                        "MinHBStorage"  :   60
	                    }
	                }
	            ],
	        "Login":[
	                {
	                    "Id":"127.0.0.1:Login",
	                    "Host":"127.0.0.1",
	                    "Group":"development"
	                }
	        ],
	        "Chat":[
	                        {
	                            "Id":"127.0.0.1:Chat",
	                            //127.0.0.1代表本机都启动
	                            "Host":"127.0.0.1",
	                            "Group":"development"
	                        }
	                ]
		},
		"Mqtt":{
		    // 最大写入包队列缓存
	        "WirteLoopChanNum": 10,
	        // 最大读取包队列缓存
	        "ReadPackLoop": 10,
	        // 读取超时
	        "ReadTimeout": 60,
	        // 写入超时
	        "WriteTimeout": 30
		}
	}

Module 字段是最重要的一个配置项,其中的子节点字段格式为

	{
    		"Id":"127.0.0.1:Login",
    		"Host":"127.0.0.1",
    		"Group":"development",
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
    		}
   	}
1. Id 必须全局唯一,不同类型的模块也不能重复
2. Group 决定模块运行在什么类型的进程
3. Rabbitmq rpc远程通信的配置,如果不需要远程通信则可以不填
4. Settings 模块的自定义参数,例如Gate网关模块就有TCP,websocket通信的相关配置等等



   	