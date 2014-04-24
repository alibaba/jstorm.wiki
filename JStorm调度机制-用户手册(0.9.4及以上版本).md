# JStorm调度机制-用户手册

------

JStorm新调度机制基于:
> * 默认基于原生storm的平均分配
> * 调度维度为worker
> * 集群内存,worker数量管理
> * 自定义资源最优分配
> * 支持用户自定义worker
> * 支持use old assignment
> * 支持cgroup进行cpu使用隔离

-----
## 调度步骤
1. 提交topology
2. 检查集群中可用worker数目是否足够,确定所需worker数目
3. 根据三个策略来建立task于worker之间的关系:
    * 用户自定义worker(如果用户有定义并且合法)
    * old assignment(如果用户有设置使用)
    * 尽量平均地将task分配到worker上(默认分配方式)
4. 检查集群内存是否充足
5. 按照资源的权重先后顺序筛选出每种资源利用率最低的supervisor直到符合条件的supervisor只剩一个或者每种资源都被筛选过
6. 若还有多个supervisor符合条件则根据资源权重先后顺序筛选出每种资源拥有权重最多的supervisor
7. 若还有多个supervisors符合条件则筛选出运行worker数最少的supervisor
8. 若还有多个supervisor符合条件则随机选择一个supervisor出来放置这个worker

-----
## 资源调度
下面对资源调度(调度步骤中的5)进行详细介绍：
JStorm的资源调度策略是按照资源的优先级顺序对每一种资源进行贪心调度(局部最优),提高资源利用率.
假设有三台supervisor，拥有资源情况为:  
supervisorA:  资源A:1  
supervisorB:  资源A:2  
supervisorC:  资源A:3  
则这三台supervisor上的worker消耗资源A的总数比将尽量接近1:2:3  

当  
supervisorA:  资源A:1  
supervisorB:  资源A:2  
supervisorC:  资源A:0  
则这三台supervisor上的worker消耗资源A的总数比将尽量接近1:2:0(消耗资源A的worker将不会被分配到supervisorC)  
  
当supervisor均不拥有资源A时,资源A将被跳过不予考虑。

当有多种资源需要被考虑时,将根据权重的大小来决定被考虑的顺序,优先满足权重大的资源利用率最大化,再考虑权重低的资源利用率.
假设某topology的资源权重为A:2,B:1,在调度时会先考虑A的资源利用率最大,若此时符合A的资源利用率最大的分配方式唯一,则完成调度,若此时还有多种分配方式,则继续考虑这几种分配方式中B利用率最大的分配方式.多资源时以此类推.

-----
## 接口 
所有的关于调度的用户接口包括在2个类中:  
com.alibaba.jstorm.resource.WorkerAssignment(自定义worker）  
com.alibaba.jstorm.resource.ResourceConfigExtension（一些关于调度的conf的封装）
### 内存接口:
```
ResourceConfigExtension.setMemSlotNumPerWorker(Map conf, int slotNum)
```
这个接口将设置每一个非用户自定义worker的内存slot数,若不设置默认为1
``` 
# One memory slot size, the unit size of memory, the default setting is 1G
# For example , if it is 1G, and one task set "memory.slots.per.task" as 2
# then the task will use 2G memory
memory.slot.per.size: 1073741824
```
mem slot与storm.yaml中的memory.slot.per.size决定了worker启动时的内存大小:
堆大小 = slot * memory.slot.per.size 
### CPU接口:
```
ResourceConfigExtension.setCpuSlotNumPerWorker(Map conf, int slotNum)
```
这个接口将设置每一个非用户自定义worker的cpu slot数,若不设置默认为1
```
# enable supervisor use cgroup to make resource isolation
# Before enable it, you should make sure:
# 	1. Linux version (>= 2.6.18)
# 	2. Have installed cgroup (check the file's existence:/proc/cgroups)
#	3. You should start your supervisor on root
# You can get more about cgroup:
#   http://t.cn/8s7nexU
supervisor.enable.cgroup: false
```
当以上选项被打开时,每个worker启动后将被加入到一个独立的cgroup中,并且这个cgroup的[cpu.shares](https://access.redhat.com/site/documentation/zh-CN/Red_Hat_Enterprise_Linux/6/html/Resource_Management_Guide/sec-cpu.html)将被设置为 slot * 1024,这个参数将决定一个进程在与别的进程竞争cpu时获得cpu资源的比重.
### 资源接口:
```
ResourceConfigExtension.setTopologyResrouceWeight(Map conf, Map<String, Integer> weights)
```
设置topology的资源权重,当weight越大,则调度时被越优先考虑,当weight被设置为null或者为负数时,该资源在调度中将不被考虑.请勿设置相同的大于零的weight.当资源名称为"mem"时,此权重为内存的权重.  
```
ResourceConfigExtension.setResourceNumPerWorker(Map conf, Map<String, Integer> resourceNum)
```
设置topology每一个非用户定义worker的使用资源情况,若资源名称为"mem",则此num与上面的内存接口效果相同,若资源名称为"cpu",则此Num与上面CPU接口的效果相同.
```
ResourceConfigExtension.setUseOldAssignment(Map conf, boolean useOld)
```
设置是否使用old assignment,若old assignment不符合当前情况则会依然使用正常调度
```
ResourceConfigExtension.setUserDefineAssignment(Map conf, List<WorkerAssignment> userDefines)
```
提交用户自定义的workers
### 自定义worker
```
WorkerAssignment worker = new WorkerAssignment();
worker.setCpu(slotNum); //set cpu slot
worker.setMem(slotNum); //set mem slot
worker.setJvm(jvm); //set jvm参数
worker.setHostName(hostName); //set hostName
worker.setPort(port); // set port
worker.addComponent(compenentName, num); //add tasks
worker.addResource(resourceName, num);// add resource
```
* 自定义worker时,一个worker至少需要有一个task.其他参数均为选填.  
* 其中当指定了port而未指定hostname时是没有用的.   
* 默认资源cpu,mem均为1.   
* 在分配过程中若指定的hostName:port不可用则此worker会被默认调度器调度   
* 若自定义的worker数大于可用worker数,则自定义的workers会全部失效.   
* 自定义worker后,剩下的没有被定义的tasks会依然按照默认的调度策略尽量平均地分配在其他worker上

## storm.yaml
```
#this will set all resource types and their default weight to be used
#by nimbus's schedule, you can define your own resource or system resource(cpu, mem) 
#in this format:
#resource.types.weight:
#    resource1name: weight
#    resource2name: weight
#for example:
#resource.types.weight:
#    resource1: 2
#    resource2: 3
#if the weight is 0, the resource will not be used in schedule
resource.types.weight:
    cpu: null
    mem: null
```
nimbus默认的资源调度权重,为null时则为不考虑.这里需要将所有可能考虑到的资源种类都设置上
```
#if cpu or mem is null, it will be detected by system,
#if the resource defined by user is null, it will
#be 0 
supervisor.resource.num:
    cpu: null
    mem: null
```
supervisor拥有的资源数,若"cpu""mem"为null时将会按照机器的内存和cpu核数来设定.若其他资源为"null"时则会被设置为0
```
# One memory slot size, the unit size of memory, the default setting is 1G
# For example , if it is 1G, and one task set "memory.slots.per.task" as 2
# then the task will use 2G memory
memory.slot.per.size: 1073741824
```
一个内存slot的实际物理内存大小
```
# enable supervisor use cgroup to make resource isolation
# Before enable it, you should make sure:
# 	1. Linux version (>= 2.6.18)
# 	2. Have installed cgroup (check the file's existence:/proc/cgroups)
#	3. You should start your supervisor on root
# You can get more about cgroup:
#   http://t.cn/8s7nexU
supervisor.enable.cgroup: false
```
是否启用cgroup进行cpu隔离,若开启你需要确定你安装了cgroup并且以root权限启动supervisor

### 升级注意事项
因为zk数据结构不兼容,升级时请将所有topology杀掉,重启.  
并且第一次启动这些启动过的topology时请勿使用old assignment, 否则会导致无法正确解析旧版本的old assignment