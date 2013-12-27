* fieldsGrouping -- 类似SQL中的group by， 保证相同的Key的数据会发送到相同的task， 原理是 对某个或几个字段做hash，然后用hash结果求模得出目标taskId
* globalGrouping – target component第一个task
* shuffleGrouping – 轮询方式，平均分配tuple到下一级component上
* localOrShuffleGrouping --  本worker优先，如果本worker内有
* noneGrouping  -- 调用random
* allGrouping   --  发送给target component所有task
* directGrouping – 指定目标task
* customGrouping – 接口CustomStreamGrouping
