Before reading this page, please read [Operation Experience](https://github.com/alibaba/jstorm/wiki/Operation-Experience) and [Programming Experience](https://github.com/alibaba/jstorm/wiki/Programming-Experience)

***

# First decision
Before design the application, user must know the use scenario of ackerless/acker/trident frameworker. From performance side, the performance sequence is as following: ackerless > acker > trident.  Normally performance isn't the key point, developer must do tradeoff from performance/stability/scalability.

# Find out which component's throughput is least
All tuples of topology in JStorm is being past in one message pipeline, the whole topology's throughput will be decided by the lowest component's throughput, so find out the bottleneck of topology is a key point.
Here list one example to find out which component's throughput is least in JStorm 0.9.6.1.
SpoutA -> BoltA -> BoltB -> BoltC 




# Hotpoint task
When using fieldGrouping, please take care of hotpoint task which receive more data than other tasks belonging to the same component, this will lower down the whole topology's throughput greatly. Please make task load as equal as possible.


# Calculate the task's parallelism
When the throughput is lower than that of expected. please enlarge all component's parallelism.  When Web UI report most of one component's queues are full, please enlarge this component's task parallelism. </br>



