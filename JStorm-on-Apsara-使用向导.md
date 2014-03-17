# 流程设计
1. 使用rpc ap 命令将整个JStorm-on-Apsara的包（包括JStorm的包）一起上传上去
1. 执行launch 命令， 启动nimbus 和 supervisor
1. 执行download-conf 命令， 下载storm.yaml文件
1. 执行jstorm命令, 提交topology/杀死topology/rebalance topology等
1. 动态调整supervisor 数量
1. 下载JStorm 压缩包
1. 执行shutdown 命令， shutdown 整个app

# 客户端提供命令：
提供命令控制台，该控制台类似Zookeeper的zkCli.sh， 该控制台提供所有的子命令

1.	launch             启动 nimbus 和supervisor
2.	connect            连接nimbus所在的控制服务器
3.	download-conf      下载 storm.yaml文件
4.	download-zip        下载 jstorm 的压缩包
5.	set-supervisor-num   设置supervisor的数量， 并启动所有的supervisor       
6.	shutdown           shutdown jstorm cluster
7.	state               显示所有nimbus、supervisor运行状态
8.	hello               对每个nimbus和supervisor 发送hello命令，检查是否ready
9.      start-nimbus        启动nimbus
10.     restart-nimbus      重启nimbus

## launch
### 参数
```
-c --conf storm.yaml       jstorm的配置文件
-a --appname appname     该cluster的名字
-s –-snum  number        初始化supervisor的启动数量
-o --output  output_file   返回结果, 提交任务所有的返回详细情况写入output_file
```
### 返回值
```
成功 0
失败 1， 并打印失败信息
```
### 备注
一旦成功， 将连接对应的nimbus 控制worker

## connect
### 参数
```
-a –-appname      cluster 名字
```

### 返回值
```
0 返回成功
1 返回失败，并打印失败信息
```

### 备注
如果既没有执行launch， 又没有执行connect， 后面所有子命令均无法执行

## download-conf
### 参数
```
[-o –output]     获得的config 文件， 当没有设置output时，路径为~/.jstorm
```

### 返回
```
成功 0
失败 1， 并打印失败信息
```

## download-zip
### 参数
```
[-o --output]   获得jstorm zip文件， 当没有设置output时，默认为本地路径
```

### 返回
```
0 成功
1 失败
```

## set-supervisor-num
### 参数
```
数字          supervisor的数量
```

### 返回
```
0，	表示已经成功运行了n个supervisor
1，	表示失败
```

## shutdown
###参数
无
###返回
```
0 杀死所有topology， 并shutdown jstorm cluster
1 失败
```

## stat
### 参数
无

###返回
```
0, 打印每个supervisor和nimbus运行所在的节点
2，	返回失败
```

## hello
###参数
```
[service-worker]  如果指定了service-worker, 则指对该worker发送hello 命令

如果没有指定service-worker, 则对所有的service-worker 发送hello命令
```
### 返回
```
0，	成功， 打印对应service-worker success
1，	失败
```

## start-nimbus 
### 参数
无
### 返回
```
0，  成功
1，  失败
```

## restart-nimbus
### 参数
无
### 返回
```
0， 成功
1， 失败
```