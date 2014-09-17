cgroups (abbreviated from control groups) is a Linux kernel feature to limit, account, and isolate resource usage (CPU, memory, disk I/O, etc.) of process groups.
In Jstorm, we use cgroup to manage CPU resources. You need to check the following items and configuration before use.
*  Check current user's uid and gid in /etc/passwd file. For example if user is admin, then check admin's uid and gid in /etc/passwd file
*  cgroups feature is supported or not by current system's kernel

   Check /etc/cgconfig.conf exist or not. If not exists, please "yum install  libcgroup". If exists, set cpu               sub system's mount directory location, and  change uid/gid to jstorm user's uid/gid in that config file, let's    take 500 for  example, pay attention that it is according the first step.
  
```
  mount {    
      cpu = /cgroup/cpu;
  }
  

  group jstorm {
       perm {
               task {
                      uid = 500;
                      gid = 500;
               }
               admin {
                      uid = 500;
                      gid = 500;
               }
       }
       cpu {
       }
  }
```
*  Then start cgroup service
```
service cgconfig restart
```
Note: cgconfig.conf can only be changed in root mode.

### Or execute command directly
这是一个cgconfig.conf配置文件例子。比如jstorm的启动用户为admin，admin在当前
  系统的uid/gid为500（查看/etc/passwd 可以查看到uid和gid），那么相对应cpu子系统的jstorm目录uid/gid也需要设置为相同的值。
  以便jstorm有相应权限可以在这个目录下为jstorm的每个需要进行资源隔离的进程创建对应
  的目录和进行相关设置。

```
mkdir /cgroup/cpu
mount  -t cgroup -o cpu none /cgroup/cpu
mkdir /cgroup/cpu/jstorm
chown admin:admin /cgroup/cpu/jstorm
```


##. open cgroup in jstorm config file, config storm.yaml
```
   supervisor.enable.cgroup: true
```