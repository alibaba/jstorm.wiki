Architecture

![jiagou](http://42.121.19.155/jstorm/architecture.jpg)

From a design perspective, Jstorm is a typical scheduling system

In this system,

(1)Nimbus as a central scheduler is responsible for code distribution、task assignment
(2)Supervisor as a deamon on each machine is responsible for workers' start and stop
(3)Worker is the container of tasks
(4)Task is the real executor of business logic
(5)Zookeeper is the coordinator of the whole system


As follows，