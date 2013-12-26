


Trident是Storm之上的高级抽象，提供了joins，grouping，aggregations，fuctions和filters等接口。如果你使用过Pig或Cascading，对这些接口就不会陌生。

Trident将stream中的tuples分成batches进行处理，API封装了对这些batches的处理过程，保证tuple只被处理一次。处理batches中间结果存储在TridentState对象中。

Trident事务性原理这里不详细介绍，有兴趣的读者请自行查阅资料。

参考：https://github.com/nathanmarz/storm/wiki/Trident-tutorial

中文翻译可以参考： http://blog.csdn.net/derekjiang/article/details/9126185

### 题外话
Storm Trident底层实现十分啰嗦，而且业界极少人使用trident，使用十分复杂，性能差是阻碍其发展的最大绊脚石。JStorm 目前支持所有Storm 的trident接口，但怎么优化Trident，还没有想清楚，如果哪位朋友有好的idea，可以联系我们hustjackie@gmail.com