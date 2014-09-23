## **JStorm is a distributed realtime computation engine.**

JStorm is a distributed realtime computation system. It is very similar to Storm, but provide a lot of advanced features, at the same time, it is more stable than Storm.

JStorm provides a distributed programming framework, similar to Hadoop MapReduce. The developers just need to implement the specified interfaces and submit the topology to JStorm. The topology will run by 7*24 hours, once a worker crash, the scheduler will assign a new worker to replace the failure worker immediately. On the contrary, Hadoop MapReduce is one time job, once finish computation, it is over.

At the same time, JStorm is a scheduler system from the system point of view. When submit one job, it will assign resource to meet the task, once one worker is down, assigning one new worker to replace it. From the data point of view, JStorm is a mechanism based on message processing pipeline, providing DAG(directed acyclic graph), one component receive data from previous component, handle it, then pass to the next component.
 
 Real-time computing is the hottest field of big data. With the growing demanding of the data, real-time requirements are getting higher and higher, faster and faster. The traditional Hadoop MapReduce is hard to meet the demands, due to the data handled by MR is huge(normally one block is 1GB), it take much time to handle so big data, at the same time, it is one time job, it can't computing one stream from time to time. But JStorm provide one realtime solution, handle the stream from time to time..

## **Advantages**
There are many real-time computation engines before Storm and JStorm, but the Storm and JStorm become more and more popular since they appeared. The advantages are listed below:
* Quick start, the programming interface is easy to learn. To develop a good scalability application,  without thinking about the bottom rpc, redundancy between the worker, data distribution, developers just need to observe the programming specifications of Topology, Spout and Bolt.
* Excellent scalability, you can get a linear expansion performance by double the parallelism of the component directly.
* Robust, the scheduler is able to automatically assign a new worker to replace invalid worker when the worker fails or the machine breaks down.
* Accuracy of the data, user can use Acker mechanism to prevent data loss. If there are more steps on the accuracy requirements, using transaction mechanism to ensure data accuracy.

## **Scenarios**
The way JStorm processing data is based on the message processing pipeline , which is particularly suitable for stateless calculation. That is, the data on which the calculation unit depends, shall all be able to be found in the received messages, and preferably a data stream is not dependent on another data stream.
Therefore, it is often used like:
* Log analysis. JStorm can be used to analyze specific data from the log, and store the analysis results in an external storage system such as a database. Currently, most of log analysis system is basing on JStorm or Storm.
* Pipeline system. JStorm can be used to transfer data from one system to another, such as synchronizing data to Hadoop.
* Message converter. According to a certain format, JStorm can convert the messages received, and then store them into another system, such as a messaging middleware.
* Statistical analyzer. JStrom can be used to extract a certain field from the logs or messages, then makes calculation to count or sum the number, and finally stores the statistics in the external storage. The intermediate processing may be more complex.
