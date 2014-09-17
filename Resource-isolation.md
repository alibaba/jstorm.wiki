cgroups (abbreviated from control groups) is a Linux kernel feature to limit, account, and isolate resource usage (CPU, memory, disk I/O, etc.) of process groups.
In Jstorm, we use cgroup to manage CPU resources. You need to check the following items and configuration before use.
*  检查/etc/passwd 文件中当前用户的uid和gid， 假设当前用户是admin， 则看/etc/passwd文件中admin的uid和gid是多少
*  cgroup功能在当前系统的内核版本是否支持