事实上，很多使用JStorm/Storm的人无法分清BasicBolt和IRichBolt之间的区别。我们的建议是尽可能的使用IBasicBolt。

***
* 如果直接实现IRichBolt
  * emit(String streamId, Tuple anchor, List<Object> tuple) 后续component会向acker发送ack响应</br>
  * emit(String streamId, List<Object> tuple)后续component不会向acker发送ack响应</br>
</br>

IBasicBolt 都会自动使用第一个接口</br>

IRichBolt 都会自动使用第二个接口</br>
