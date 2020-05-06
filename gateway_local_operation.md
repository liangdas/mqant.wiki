# 概述
如果业务需要在网关模块操作本网关的功能，可以使用GateHandler，这样可以避免RPC操作

# 获取GateHandler
```go
this.Gate.GetGateHandler()
```

# 获取网关当前连接数

```go
this.Gate.GetGateHandler().GetAgentNum()
```
# 获取连接agent

```go
this.Gate.GetGateHandler().GetAgent(Sessionid string) (Agent, error)
```

# 给指定连接发送消息

```go
this.Gate.GetGateHandler().Send(span log.TraceSpan, Sessionid string, topic string, body []byte) (result interface{}, err string
```

# 群发消息
```go
this.Gate.GetGateHandler().BroadCast(span log.TraceSpan, topic string, body []byte) (int64, string) 
```