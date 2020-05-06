# RPC数据类型
## RPC可传参数据类型
> 1-7为基础数据类型,可直接使用。8、9为自定义结构体,需要单独定义（章节后续会单独讲解）

1. bool
2. int32
3. int64
4. long64
5. float32
6. float64
7. []byte
8. string
9. map[string]interface{}
10. protocol buffer结构体
11. 自定义结构体
		

>注意调用参数不能为nil 如:
>result,err:=module.RpcInvoke(“user”,"login","mqant",nil) 会出现异常无法调用

## 返回值可使用的参数类型
> hander的返回值固定为两个，其中result表示正常业务返回值，err表示异常业务返回值

#### result:

1. bool
2. int32
3. int64
4. long64
5. float32
6. float64
7. []byte
8. string
9. map[string]interface{}
10. protocol buffer结构体
11. 自定义结构体

#### err:
1. string
2. error

## 示例
```go
func (self *HellWorld)say(name string) (result string,err error) {
	return fmt.Sprintf("hi %v",name), nil
}
```

```go
result,err:=mqrpc.String(
			self.RpcCall(
				ctx,
			"helloworld",	//要访问的moduleType
			"/say/hi",			//访问模块中handler路径
			mqrpc.Param(r.Form.Get("name")),
            ))
```




