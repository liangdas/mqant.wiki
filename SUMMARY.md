# Summary

* [前言](Introduction.md)
* [社区](Community.md)
* 概述
    * [介绍](tool.md)
    * [架构](framework.md)
* 第一章 起步
    * [docker](docker.md)
    * [搭建](install_mqant.md)
    * [应用](app_introduce.md)
    * [模块](module_introduce.md)
    * [编写第一个模块](first_module.md)
    * [编写第一个handler](first_handler.md)
* 第二章 模块间通信
    * [RPC介绍](rpc_introduce.md)
    * [RPC调用方式](rpc_method.md)
    * [RPC传参数据结构](rpc_data_structure.md)
    * [protocolbuffer](protocolbuffer.md)
    * [自定义数据结构](marshaler.md)
    * [RPC返回结果断言](data_structure_assertion.md)
* 第三章 服务发现
    * [服务续约](server_introduce.md)
    * [服务元数据](server_metadata.md)
    * [服务选择](selector.md)
* 第四章 配置
    * [配置文件结构](configuration_introduce.md)
    * [应用级别配置](configuration_app.md)
    * [模块级别配置](configuration_module.md)
    * [日志配置](configuration_log.md)
* 第五章 部署
    * [部署概述](deployment_introduce.md)
    * [启动参数](startup_parameter.md)
    * [服务发现设置](service_discovery_parameter.md)
    
* 第六章 RPC高级用法
    * [动态监听handler](dynamic_handler.md)
    * [全局监听handler](global_monitoring_handler.md)

* 第七章 长连接网关
    * [网关介绍](gate_introduce.md)
    * [mqtt协议](mqtt.md)
    * [编写第一个网关](first_gate.md)
    * [网络路由协议](gateway_routing.md)
    * [session](gateway_session.md)
    * [Response数据结构](data_structure_response.md)
    * [自定义网关路由](custom_gateway_routing.md)
    * [IM通信协议示例](im_gateway_routing.md)
    * [网关可选设置](gateway_optional_settings.md)
    * [连接建立与断连](gateway_connect_monitor.md)
    * [消息拦截](gateway_message_interception.md)
    * [网关本地操作](gateway_local_operation.md)
    * [自定义通信协议](custom_agent.md)
* 第八章 HTTP网关
    * [网关介绍](httpgate_introduce.md)
    * [网关自定义路由](custom_httpgate_routing.md)
* 第九章 游戏房间模块
    * [模块介绍](room_module_introduce.md)
    * [模块组成](room_module_composition.md)
    * [房间管理](room_management.md)
    * [桌子开发](table_function_development.md)
    * [BasePlayer](room_BasePlayer.md)
    * [初始化设置说明](room_module_initialize_settings.md)
    * [用户管理](room_send_message.md)
* 第10章 工具的使用
    * [protoc-gen-mqnat](protoc-gen-mqant.md)
* 后续
    * [后续计划](plan.md)
    