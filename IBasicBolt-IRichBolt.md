In fact, a lot of people using JStorm/Storm don't know the difference between IBasicBolt and IRichBolt. We suggest using IBasicBolt as much as possible.

***

There are two interfaces in IRichBolt:
* emit(String streamId, Tuple anchor, List tuple), -- the next component's tasks will send Ack response to Acker.</br>
* emit(String streamId, List tuple), -- the next component's tasks won't send Ack response to Acker</br>

</br>
IBasicBolt will wrapper the first interface.</br>

IBatchBolt will wrapper the second interface.</br>