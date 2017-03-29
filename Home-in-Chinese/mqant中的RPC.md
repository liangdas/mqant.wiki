## 说明

mqant RPC本身是一个相对独立的功能,RPC有以下的几个特点:

1. 支持golan chan和rabbitmq两种通信方式,未来还会扩展其他的通信方式
2. 自动选择通信方式,对开发者完全透明,当被调用模块在同一个进程中时使用golan chan

## 在模块中使用RPC

module.BaseModule中已经集成了RPC,使用方式如下

### 服务提供者

	//注册服务函数
	module.GetServer().RegisterGO(_func string, fn interface{})
	//注册服务函数
	module.GetServer().Register(_func string, fn interface{})

> RegisterGO与Register的区别是前者为每一条消息创建一个单独的协程来处理,后者注册的函数共用一个协程来处理所有消息,具体使用哪一种方式可以根据实际情况来定,但Register方式的函数请一定注意不要执行耗时功能,以免引起消息阻塞

### 服务调用者

在模块中调用其他模块

result,err:=module.RpcInvoke(moduleType,handler,参数列表...)

result 是调用成功的返回值  
err		是调用失败的失败原因

//不需要回复的调用

err:=module.RpcInvokeNR(moduleType,handler,参数列表...)

>golang支持协程,因此RPC调用摆脱了callback的束缚,虽然RPC是异步调用,但是我们可以按同步调用来编写代码。

## PRC可传数据类型

1. 调用可以使用的参数数据类型

		bool
		int
		long64
		float32
		float64
		[]byte
		string
		map[string]interface{}
	
>注意调用参数不能为nil 如:
>result,err:=module.RpcInvoke(“user”,"login","mqant",nil) 会出现异常无法调用

2. 返回值可使用的参数类型

		result:
		
			bool
			int64
			long64
			float64
			string
			map[string]interface{}
			
		err:
			string
		
		需要注意的是如果正常 err不能为nil要用“”  
		pymqant也是不能用None要用""


## RPC路由规则
mqant 每一类模块可以部署到多台服务器中,因此需要一个moduleId对同一类模块进行区分,moduleID在配置文件中指定

module.RpcInvoke(moduleType string, _func string, params ...interface{})

### 模块RPC调用规则：
1. 指定唯一的moduleId,可以找到唯一的模块服务

	app.GetServersById(moduleId string)

2. 指定模块类型，可以找到模块服务的列表

	app.GetServersByType(Type string) []*module.ServerSession

3. 指定模块类型,可以找到唯一的模块服务

	app.GetRouteServers(filter string, hash string) (s *module.ServerSession, err error)
	1. 只指定模块类型
		
		app.GetRouteServers(“Chat”, hash string)
		
		hash 为去模参数
		也可以通过app.Route("Chat",ChatRoute)指定取模规则来筛选
		1. gate模块的取模字段会根据情况来定
			1. 如果userID已bind 那么会使用userID来取模
			2. 如果userID未bind 会使用gate的moduleID来取模
		2. 普通后端的模块默认使用moduleID来取模
	2. 模块类型和模块id，可以找到唯一的模块服务
		
		app.GetRouteServers(“Chat@Chat001”, hash string)
	
4. BaseModule封装了RPC调用

	module.RpcInvoke(moduleType string, _func string, params ...interface{})
	
	moduleType   [moduleType@moduleID]

	会使用moduleID来作为 hash值


4. GateModuleRPC调用

	gate模块中客户端消息路由时的取模字段会根据情况来定

	1. 如果userID已bind 那么会使用userID来取模
	2. 如果userID未bind 会使用gate的moduleID来取模

	
	
## RPC的分类

在mqant中rpc调用可分为两类：

### 前端服务(frontend) :

由客户端发起请求,Gate网关模块负责路由和中转,这类请求参数类型相对固定

	func handler(session map[string]interface{},msg map[string]interface{})(result interface{},err string)
	
	result 调用成功的返回值(可选数值类型见上文)
	err		调用失败时的异常说明
1. session :

	Gate网关服务器中维护的用户信息[详情见Gate网关模块](https://github.com/liangdas/mqant/wiki/Gate%E7%BD%91%E5%85%B3%E6%A8%A1%E5%9D%97)

2. msg		:

	客户端发送的请求参数,一般是一个json数据



### 后端服务(backend) :
	
	后端业务模块间RPC调用,无规范,开发者可以自己定义参数类型
	
	
## RPC性能监控

mqant封装了RPC接口,同时也为开发者预留出来一些监控接口,通过这些接口可以用来监控,统计RPC的一下几类信息

> 目前Master模块已经可以采集Module中的信息了,只要开启Master功能模块就会每个3秒自动上传一次实时信息

	1. 超时的请求信息
	2. 出现异常的请求 (主要是服务端出现未捕获的异常)
	3. 执行成功的请求信息,包括该请求执行了多长时间

## 如何监听

	1. 实现以下接口
	type mqrpc.RPCListener interface {
		OnTimeOut(fn string ,Expired int64)
		OnError(fn string,params []interface{},err error)
		/**
		fn 		方法名
		params		参数
		result		执行结果
		exec_time 	方法执行时间 单位为 Nano 纳秒  1000000纳秒等于1毫秒
		 */
		OnComplete(fn string,params []interface{},result *ResultInfo,exec_time int64)
	}
	
	2. 在module中注册该接口
	
	module.SetListener(m.listener)
	

	
	