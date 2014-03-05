The tracking algorithm of acker is one of the major breakthroughs of Storm. JStorm extends it and makes some code optimization.

# Usage Scenarios
By the help of acker framework, the developer can well know the exact status of every single message that a spout has sent, either successful or failed. For instance, when integrated with the MetaQ or Kafka, if the message is successfully handled, the offset can be updated to the next, otherwise, resend this message.
Therefore, it’s very easy to guarantee all the data will be handled without a miss via acker framework.

***

_Note_:<br>
    A failed tuple will not be resent automatically. It only triggers the “fail” logic of the spout, which needs to be implemented by the developer. By default, it will do nothing. You may need to implement the reload and send operation.

***

In the acker framework, for each tuple a spout has sent:
* If the spout receives the ack response from the acker in the given time, we say this tuple is handled successfully
* If the spout hasn’t received the response till timeout, and the fail logic will be triggered, we say this tuple is failed.
* The fail response from the acker also means the fail of the tuple.

Additionally, ack framework can also be used to limit the stream velocity. Sometimes, the spout can send tuples really fast, but the handling speed of the bolt is slow. To slow down the spout, we could control the number of max pending(no ack or fail response in time) tuples to make the spout not to execute nextTuple, when the actual number exceeds this configuration.
Set the max pending tuples of spout: `conf.put(Config.TOPOLOGY_MAX_SPOUT_PENDING, pending)`;

# How to use the ack framework
* Append the msgId when emit the data in spout
* Set the number of acker over 0: `Config.setNumAckers(conf, ackerParal)`;
* Remember to ack the tuple in the bolt:
    * _Bolt_ implements _IRichBolt_ has to call the ack(`OutputCollector.ack(tuple)`) or fail(`OutputCollector.fail(tuple)`) method manually. 
    * _Bolt_ implements _IBasicBolt_ will ack automatically unless a _FailedException_ is throwed.

# How to close the ack function
Two way:
* No msgId when emitting data in the spout
* Set the number of acker as 0

# Implementation
TDO: