# Summary:
Following the Jstorm development of increasingly large scale,we can see some more design of the storm , operate under the small clusters,as the scale of industrial cluster more than  one hundred table,there will be such problems.

***

The programming interface changes
1.	When the Topology/Max/Spout/Pending setup is not 1(Include the topology/max/spout/pending setup is null), spout will be an additional internal thread starts a separate executive ack or fail operation, and then the thus next tuple in a separate thread，so allow at next tuple execution block movement,thus the storm of native, nexttuple/ack/fail are carried out in a thread, when the data volume is not big,the next tuple returns immediately, and ack, fail is also no data, leading to a large number of idle CPU, a waste of the CPU,and in the JStorm, next tuple way to block access to data,such as  from disruptor or BlockingQueue to get the data. When there is no data, block live directly, save a lot of CPU.
But thus brings a problem, handle ack/fail next tuple, thread safety must be careful .
Affiliated: When the topology.max.spout.pending setup is 1, revert to spout a thread,that is, next the tuple/ack/fail to run in a thread.
