# 架构

![jstorm-on-apsara-arch](http://42.121.19.155/jstorm/jstorm-on-apsara-arch.jpg)

# 概要设计

## 客户端控制台 jac （jstorm-apsara-client）

1. 初始化Apsara 
2. 读取jac 配置文件
```
配置文件中含有， package 路径， User， Priority， PackageCapability， NuwaCapability， DefaultPanguCapability， DefaultNuwaCapability
```
3. 循环等待用户输入命令， 执行用户命令

### launch
1. 检查用户输入是否正确
2. 生成fuxi service文件
3. 启动fuxi service， 保存jam(JStorm-Apsara-Master) EndPoint
4. 上传JStorm 配置文件
5. 向jam(JStorm-Apsara-Master)发送 启动nimbus 请求
6. 向jam(JStorm-Apsara-Master)发送 设置supervisor 请求
7. 将所有的结果写入output文件

### connect
1. 检查用户输入是否正确
2. 根据appname, 查找jam(JStorm-Apsara-Master)
3. 向jam(JStorm-Apsara-Master) 发送hello请求
4. 保存appname 和jam(JStorm-Apsara-Master)EndPoint

### download-conf
1. 检查用户输入是否正确
2. 向jam(JStorm-Apsara-Master) 发送download-conf请求

### download-zip
1. 检查用户输入是否正确
2. 向jam(JStorm-Apsara-Master) 发送download-zip请求

### set-supervisor-num
1. 检查用户输入是否正确
2. 向jam(JStorm-Apsara-Master) 发送set-supervisor-num请求

### shutdown
1. 检查用户输入是否正确
2. 向向jam(JStorm-Apsara-Master) 发送shutdown请求

### stat
1. 直接调用rpc call 获取每个worker的状态

### hello
1. 检查用户是否输入
2. 如果用户没有输入， 调用rpc call获取所有fuxi worker的EndPoint
3. 如果用户输入， 生成fuxi worker对应的EndPoint
4. 依次对EndPoint，发送 hello请求

### start-nimbus
1. 向jam(JStorm-Apsara-Master) 发送start-nimbus请求

### restart-nimbus
1. 向jam(JStorm-Apsara-Master) 发送restart-nimbus请求
