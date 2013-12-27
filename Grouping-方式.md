* fieldsGrouping 
  * 类似SQL中的group by， 保证相同的Key的数据会发送到相同的task， 原理是 对某个或几个字段做hash，然后用hash结果求模得出目标taskId
* globalGrouping 
  * target component第一个task
* shuffleGrouping 
  * 轮询方式，平均分配tuple到下一级component上
* localOrShuffleGrouping 
  * 本worker优先，如果本worker内有目标component的task，则随机从本worker内部的目标component的task中进行选择，否则就和普通的shuffleGrouping一样
* noneGrouping  
  * 随机发送tuple到目标component上，但无法保证平均
* allGrouping   
  * 发送给target component所有task
* directGrouping 
  * 发送指定目标task
* customGrouping 
  * 使用用户接口CustomStreamGrouping选择出目标task
