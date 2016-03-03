## JStorm升级指南

JStorm目前版本分为两个系列：0.9.x和2.x。
其中0.9.x系列是基本兼容的，2.x系列也基本兼容。但是，**0.9.x和2.x之间不兼容**。

兼容版本之间的升级，主要步骤如下，以0.9.x为例：
1. 停掉整个集群的Nimbus和Supervisor
2. 下载新版本的release包，替换到原来的安装目录。注意这一步有可能需要将${JSTORM_HOME}中的jstorm-client, jstorm-server, lib/等先删掉（建议在删之前先备份），不然${JSTORM_HOME}下同时存在多个版本的jstorm-client/server是会有问题的
3. 重启整个集群的Nimbus和Supervisor，检查日志是否正常
4. 重启集群所有topology。注意这一步并非必须，但是建议重启。