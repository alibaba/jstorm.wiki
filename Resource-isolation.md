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
