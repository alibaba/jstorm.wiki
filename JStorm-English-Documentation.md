# **1、Description & Scenarios**
## **JStorm is a distributed real-time calculation engine.**
JStorm system is similar to Hadoop MapReduce，user just need to implement specified interface and submit the task to JStorm system. The system will run up this task by 7*24 hours, once a worker accident happened, the dispatcher will assign a new worker to replace the failed worker immediately.
Therefore, from the application point of view, JStorm is a distributed application which complies with a programming specification. From the system point of view, JStorm is a scheduling system similar to MapReduce. From the data point of view, JStorm is a mechanism based on message processing pipeline. 
Real-time computing is the hottest direction in the field of big data. On the one hand, people’s demanding for data is becoming higher and higher, on the other hand, real-time requirements are getting faster and faster, the traditional Hadoop MapReduce gradually can not meet the demand. Thus, demand of Real-time computing continues to grow in this area.

## **Advantages**
There are many real-time calculation engines before Storm and JStorm, but the Storm and JStorm occupied the entire market since they appeared. The advantages are below:
* Quick development, simple interface, easy to use. To develop a good scalability application,  without thinking about the bottom rpc, redundancy between the worker, data distribution, user just to observe the programming specifications of Topology, Spout and Bolt.
* Excellent scalability, you can get a linear expansion performance by configure concurrent item directly.
* Robust, the scheduler will automatically assign a new worker to replace invalid worker when the worker fails or machine break down.
* Accuracy of the data, user can use Acker mechanism to prevent data lossing. If there are more step on the accuracy requirements, using transaction mechanism to ensure data accuracy.

## **Scenarios**
The way JStorm processing data is based on the message processing pipeline , which is particularly suitable for non-state calculation. That is, the data which the calculation unit depend on, can be found in the message received, and preferably a data stream is not dependent on other data stream.
Therefore, it is often used like:
* Log analysis, which can analysis specific data from the log, and stored the analyze results in the external memory such as databases. Currently, the mainstream log analysis technology is based on JStorm or Storm.
* Pipeline system, which can transfer data from one system to another, such as synchronizes data to Hadoop.
* Message converter, according to a certain format , convert the messages received, then store into another system, such as messaging middleware.
* Statistical analyzer, extract a certain field from the log or message, then do count or sum calculate, finally store statistics in the external storage. The intermediate processing may be more complex.

# **2、How to Install**

## **Installation Steps**
* Download release package from Downloads
* Deploy Zookeeper cluster
* Install Python 2.6
* Install the Java
* Install zeromq
* Install Jzmq
* Configuration $ JSTORM_HOME / conf / storm.yaml
* Deploy web ui
* Start JStorm cluster

## **Deploy Zookeeper cluster**
Zookeeper installation procedure is not described here
* Please refer to the "zookeeper installation steps" instructions.
* Please refer to the "zookeeper Configuration Description" instructions.

## **Deploy JStorm cluster**

### **Install python 2.6**
If the current system python version is 2.6 or 2.7, you need not to install python.
Refer python

You can also use https://github.com/utahta/pythonbrew to install python> curl-kL http://xrl.us/pythonbrewinstall | bash -s $HOME/.pythonbrew/etc/bashrc && source $HOME/.pythonbrew/etc/bashrc
pythonbrew install 2.6.7
pythonbrew switch 2.6.7

### **Install java**
Note that,  if the current system is a 64-bit system, you need to download java for 64 bit, and if it is 32-bit system, then download java for 32 bit.
### **Install zeromq**

`wget http://download.zeromq.org/zeromq-2.1.7.tar.gz`

`tar zxf zeromq-2.1.7.tar.gz`

`cd zeromq-2.1.7`

`make`

`sudo make install`

`sudo ldconfig`

If you do not have root privileges, or the current user does not have sudo privileges, execute "/configure -- Prefix=/home/xxxxx" replace "/configure", /home/xxxx is the installation target directory.

### **Install Jzmq**

`git clone git://github.com/nathanmarz/jzmq.git`

`cd jzmq`

`./autogen.sh`

`./configure`

`make`

`make install`

If you do not have root privileges, or the current user does not have sudo privileges, execute "/configure -- Prefix=/home/xxxxx" replace "/configure", /home/xxxx is the installation target directory.

### **Install JStorm**
Take jstorm-0.9.1.zip as an example

`unzip jstorm-0.9.1.zip`

`vi ~/.bashrc`

`export JSTORM_HOME=/XXXXX/XXXX`

`export PATH=$PATH:$JSTORM_HOME/bin`

Configure $ JSTORM_HOME /conf/storm.yaml

Configuration items:

storm.zookeeper.servers: zookeeper address.

nimbus.host: nimbus address.

storm.zookeeper.root: represents JStorm in the root directory of zookeeper, when multiple JStorm share a ZOOKEEPER, you need to set this option, the default is "/jstorm".

storm.local.dir: JStorm temporary data storage directory, you need to ensure JStorm program has write authority.

java.library.path: zeromq and java zeromq library installation directory, the default "/usr/local/lib:/opt/local/lib:/usr/lib".

supervisor.slots.ports: supervisor provided a list of ports, be careful not to conflict with other ports, the default is 68xx, while storm is 67xx.

supervisor.disk.slot: providing data directory, when a machine has more than one disk, the disk can provide read and write slot, easy to heavy IO operation application.

topology.enable.classloader: false, classloader disabled by default, if the jar of application and JStorm depend on conflicts, for example, application use thrift9, but JStorm use thrift7, then you need to enable this configure item.

nimbus.groupfile.path: if you need to make resource isolation, for example when you need isolate resource between some departments, such as data warehouse department, technology department, and the wireless department, then you need to enable the grouping feature, set the absolute path to a configuration file, which refer to group_file.ini.

The operations where jar submitted node:

`#mkdir ~/.jstorm`

`#cp –f $JSTORM_HOME/conf/storm.yaml ~/.jstorm`

### **Install JStorm web ui**
Note: web ui and nimbus can not the same node.

`mkdir ~/.jstorm cp -f $JSTORM_HOME/conf/storm.yaml ~/.jstorm`

Download tomcat 7.x (take apache-tomcat-7.0.37 as an example)

`tar -xzf apache-tomcat-7.0.37.tar.gz`

`cd apache-tomcat-7.0.37`

`cd webapps`

`cp $JSTORM_HOME/jstorm-ui-0.9.0.war ./`

`mv ROOT ROOT.old`

`ln -s jstorm-ui-0.9.0 ROOT`

`cd ../bin`

`./startup.sh`

### **Start JStorm**
* Execute "nohup jstorm nimbus &" in the nimbus node, view $JSTORM_HOME/logs/nimbus.log to check if any errors.
* Execute "nohup jstorm supervisor &" in the supervisor node view $JSTORM_HOME/logs/supervisor.log to check if any errors.
