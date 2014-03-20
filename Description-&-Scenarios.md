## **JStorm is a distributed real-time calculation engine.**
JStorm is a system similar to Hadoop MapReduce. The developers just need to implement the specified interfaces and submit the task to JStorm system. The system will run this task by 7*24 hours, once a worker accident happens, the dispatcher will assign a new worker to replace the failing worker immediately.
Therefore, from the application point of view, JStorm is a distributed application framework which complies with a programming specification. From the system point of view, JStorm is a scheduling system similar to MapReduce. From the data point of view, JStorm is a mechanism based on message processing pipeline. 
Real-time computing is the hottest direction in the field of big data. With the growing demanding of the data, real-time requirements are getting higher and higher. The traditional Hadoop MapReduce gradually can not meet the demands. Thus, Real-time computing frameworks continue to grow in this area.

## **Advantages**
There are many real-time calculation engines before Storm and JStorm, but the Storm and JStorm have been occupied the entire market since they appeared. The advantages are listed below:
* Rapid development, simple interface, easy to use. To develop a good scalability application,  without thinking about the bottom rpc, redundancy between the worker, data distribution, developers just need to observe the programming specifications of Topology, Spout and Bolt.
* Excellent scalability, you can get a linear expansion performance by configure concurrent item directly.
* Robust, the scheduler is able to automatically assign a new worker to replace invalid worker when the worker fails or the machine breaks down.
* Accuracy of the data, user can use Acker mechanism to prevent data loss. If there are more steps on the accuracy requirements, using transaction mechanism to ensure data accuracy.

## **Scenarios**
The way JStorm processing data is based on the message processing pipeline , which is particularly suitable for stateless calculation. That is, the data on which the calculation unit depends, shall all be able to be found in the received messages, and preferably a data stream is not dependent on another data stream.
Therefore, it is often used like:
* Log analysis. JStorm can be used to analyze specific data from the log, and store the analysis results in an external storage system such as a database. Currently, JStorm and Storm is actually the mainstream log analysis technology.
* Pipeline system. JStorm can be used to transfer data from one system to another, such as synchronizing data to Hadoop.
* Message converter. According to a certain format, JStorm can convert the messages received, and then store them into another system, such as a messaging middleware.
* Statistical analyzer. JStrom can be used to extract a certain field from the logs or messages, then makes calculation to count or sum the number, and finally stores the statistics in the external storage. The intermediate processing may be more complex.
