## Setup Kafka and Zookeeper cluster environment
### Environment
Ubuntu 14.04 3 Servers on IBM xcloud on openstack  
9.111.221.101  (10.0.16.88)  
9.111.221.106  (10.0.16.89)  
9.111.215.104  (10.0.16.92)  

### Steps  
1. Install java 7 on ubuntu  
sudo apt-get install default-jre
2. Install zookeeper  
* define folder structure  
mkdir /opt/zookeeper    
mkdir /opt/zookeeper/zkdata  
mkdir /opt/zookeeper/zkdatalog  
* download zookeeper  
cd /opt/zookeeper
wget http://mirrors.shuosc.org/apache/zookeeper/zookeeper-3.4.11/zookeeper-3.4.11.tar.gz  
tar -xvzf zookeeper-3.4.11.tar.gz  
* modify zookeeper configuration file - zoo.cfg
cd /opt/zookeeper/zookeeper-3.4.11/conf    
cp zoo_sample.cfg zoo.cfg   
vim zoo.cfg  
`dataDir=/opt/zookeeper/zkdata`  
`dataLogDir=/opt/zookeeper/zkdatalog`  
`server.1=ip1:2888:3888`  
`server.2=ip2:2888:3888`  
`server.3=ip3:2888:3888`  
* create myid file  
`#server1`  
`echo "1" > /opt/zookeeper/zkdata/myid`  
`#server2`  
`echo "2" > /opt/zookeeper/zkdata/myid`  
`#server3`  
`echo "3" > /opt/zookeeper/zkdata/myid`  

Note: zookeeper official website https://zookeeper.apache.org/doc/current/zookeeperAdmin.html
* start zookeeper  
cd /opt/zookeeper/zookeeper-3.4.11/bin  
./zkServer.sh start  
* check status  
./zkServer.sh status  
JMX enabled by default  
Using config: /opt/zookeeper/zookeeper-3.4.11/bin/../conf/zoo.cfg  
Mode: follower  

> **Met Issue**: when starting zookeeper, exception:
> ./zkServer.sh status Error contacting service. It is probably not running. Exceptions in zookeeper.out log:  
> _2018-01-05 15:06:36,471 [myid:1] - ERROR [/9.111.221.101:3888:QuorumCnxManager$Listener@760] - Exception while listening_
> _java.net.BindException: Cannot assign requested address (Bind failed)_
> 	_at java.net.PlainSocketImpl.socketBind(Native Method)_
> 	_at java.net.AbstractPlainSocketImpl.bind(AbstractPlainSocketImpl.java:376)_
> 	_at java.net.ServerSocket.bind(ServerSocket.java:376)_
> 	_at java.net.ServerSocket.bind(ServerSocket.java:330)_
> 	_at org.apache.zookeeper.server.quorum.QuorumCnxManager$Listener.run(QuorumCnxManager.java:739)_
> _2018-01-05 15:06:37,472 [myid:1] - INFO  [/9.111.221.101:3888:QuorumCnxManager$Listener@773] - Leaving listener_
> _2018-01-05 15:06:37,473 [myid:1] - ERROR [/9.111.221.101:3888:QuorumCnxManager$Listener@775] - As I'm leaving the listener thread, I won't be able to participate in leader election any longer: /9.111.221.101:3888_

> **Resolution**:  [Zookeeper error: Cannot open channel to X at election address](https://stackoverflow.com/questions/30940981/zookeeper-error-cannot-open-channel-to-x-at-election-address)  
> How have defined the ip of the local server in each node? If you have given the public ip, then the listener would have failed to connect to the port. You must specify 0.0.0.0 for the current node  
> _server.1=0.0.0.0:2888:3888_  
> _server.2=192.168.10.10:2888:3888_  
> _server.3=192.168.2.1:2888:3888_  
> This change must be performed at the other nodes too.  

￼
3. Install Kafka  
* define folder structure  
mkdir /opt/kafka  
mkdir /opt/kafka/kafkalogs  
* download kafka
cd /opt/kafka  
wget http://mirror.bit.edu.cn/apache/kafka/1.0.0/kafka_2.11-1.0.0.tgz
tar -xvzf kafka_2.11-1.0.0.tgz  
* modify kafka configuration file  
cd /opt/kafka/kafka_2.11-1.0.0/config  
vim server.properties   
`broker.id=0  `  
`zookeeper.connect=9.111.221.101:2181,9.111.221.106:2181,9.111.215.104:2181`  
* start kafka server  
cd /opt/kafka/kafka_2.11-1.0.0/bin  
./kafka-server-start.sh -daemon ../config/server.properties

> **Met Issue**: when starting kafka, exception:
> _[2018-01-08 11:52:17,662] FATAL [KafkaServer id=0] Fatal error during KafkaServer startup. Prepare to shutdown (kafka.server.KafkaServer)_
> _kafka.common.KafkaException: Socket server failed to bind to 9.111.221.101:9092: Cannot assign requested address._
>         _at kafka.network.Acceptor.openServerSocket(SocketServer.scala:331)_
>         _at kafka.network.Acceptor.<init>(SocketServer.scala:256)_
>         _at kafka.network.SocketServer$$anonfun$startup.apply(SocketServer.scala:97)_
>         _at kafka.network.SocketServer$$anonfun$startup.apply(SocketServer.scala:89)_
>         _at scala.collection.mutable.ResizableArray$class.foreach(ResizableArray.scala:59)_
>         _at scala.collection.mutable.ArrayBuffer.foreach(ArrayBuffer.scala:48)_
>         _at kafka.network.SocketServer.startup(SocketServer.scala:89)_
>         _at kafka.server.KafkaServer.startup(KafkaServer.scala:229)_
>         _at kafka.server.KafkaServerStartable.startup(KafkaServerStartable.scala:38)_
>         _at kafka.Kafka$.main(Kafka.scala:92)_
>         _at kafka.Kafka.main(Kafka.scala)_
> _Caused by: java.net.BindException: Cannot assign requested address_
>         _at sun.nio.ch.Net.bind0(Native Method)_
>         _at sun.nio.ch.Net.bind(Net.java:463)_
>         _at sun.nio.ch.Net.bind(Net.java:455)_
>         _at sun.nio.ch.ServerSocketChannelImpl.bind(ServerSocketChannelImpl.java:223)_
>         _at sun.nio.ch.ServerSocketAdaptor.bind(ServerSocketAdaptor.java:74)_
>         _at sun.nio.ch.ServerSocketAdaptor.bind(ServerSocketAdaptor.java:67)_
>         _at kafka.network.Acceptor.openServerSocket(SocketServer.scala:327)_

> **Resolution**:  Leave following parameter uncomment in server.properties file, it will automatically get value from java class.  
> `# The address the socket server listens on. It will get the value returned from`  
> `# java.net.InetAddress.getCanonicalHostName() if not configured.`  
> `...`  
> `#listeners=PLAINTEXT://9.111.221.106:9092`  


4. Check Kafka from zookeeper  
root@kvm-014293:/opt/zookeeper/zookeeper-3.4.11/bin# ./zkCli.sh  
[zk: localhost:2181(CONNECTED) 0] ls /  
[log_dir_event_notification, isr_change_notification, zookeeper, admin, consumers, cluster, config, latest_producer_id_block, controller, brokers, controller_epoch]  
[zk: localhost:2181(CONNECTED) 1]  
[zk: localhost:2181(CONNECTED) 1]  
[zk: localhost:2181(CONNECTED) 1] get /brokers/ids/0  
{"listener_security_protocol_map":{"PLAINTEXT":"PLAINTEXT"},"endpoints":["PLAINTEXT://kvm-014289:9092"],"jmx_port":-1,"host":"kvm-014289","timestamp":"1515383726634","port":9092,"version":4}  
cZxid = 0x100000020  
ctime = Mon Jan 08 11:55:26 CST 2018  
mZxid = 0x100000020  
mtime = Mon Jan 08 11:55:26 CST 2018  
pZxid = 0x100000020  
cversion = 0  
dataVersion = 0  
aclVersion = 0  
ephemeralOwner = 0x100007dac7d0002  
dataLength = 190  
numChildren = 0  
[zk: localhost:2181(CONNECTED) 2]  
[zk: localhost:2181(CONNECTED) 2] get /brokers/topics/aep/partitions/0  
null  
cZxid = 0x100000038  
ctime = Mon Jan 08 15:28:37 CST 2018  
mZxid = 0x100000038  
mtime = Mon Jan 08 15:28:37 CST 2018  
pZxid = 0x100000039  
cversion = 1  
dataVersion = 0  
aclVersion = 0  
ephemeralOwner = 0x0  
dataLength = 0  
numChildren = 1  
[zk: localhost:2181(CONNECTED) 3]  
[zk: localhost:2181(CONNECTED) 3] quit  
Quitting...
2018-01-08 15:41:43,123 [myid:] - INFO  [main:ZooKeeper@687] - Session: 0x100007dac7d000a closed  
2018-01-08 15:41:43,126 [myid:] - INFO  [main-EventThread:ClientCnxn$EventThread@520] - EventThread shut down for session: 0x100007dac7d000a  


5. Create topics in kafka  
* create  
root@kvm-014289:/opt/kafka/kafka_2.11-1.0.0/bin# ./kafka-topics.sh --create --zookeeper 9.111.221.101:2181 --replication-factor 2 --partitions 1 --topic aep  
Created topic "aep".  
root@kvm-014289:/opt/kafka/kafka_2.11-1.0.0/bin# ./kafka-topics.sh --create --zookeeper 9.111.221.101:2181 --replication-factor 2 --partitions 1 --topic idm  
Created topic "idm".  
* list and describe  
root@kvm-014289:/opt/kafka/kafka_2.11-1.0.0/bin# ./kafka-topics.sh --list --zookeeper localhost:2181  
aep  
idm  
root@kvm-014289:/opt/kafka/kafka_2.11-1.0.0/bin# ./kafka-topics.sh --describe --zookeeper localhost:2181 --topic aep  
Topic:aep	PartitionCount:1	ReplicationFactor:2	Configs:
	Topic: aep	Partition: 0	Leader: 2	Replicas: 2,0	Isr: 2,0  
root@kvm-014289:/opt/kafka/kafka_2.11-1.0.0/bin# ./kafka-topics.sh --describe --zookeeper localhost:2181 --topic idm  
Topic:idm	PartitionCount:1	ReplicationFactor:2	Configs:
	Topic: idm	Partition: 0	Leader: 0	Replicas: 0,1	Isr: 0,1  
6. Test 
* create topic - "forTest"  
root@kvm-014289:/opt/zookeeper/zookeeper-3.4.11/bin# ./kafka-topics.sh --create --zookeeper 9.111.221.101:2181 --replication-factor 2 --partitions 1 --topic forTest  
* produce  
./kafka-console-producer.sh --broker-list localhost:9092 --topic forTest  
* consume  
./kafka-console-consumer.sh --bootstrap-server localhost:9092 --from-beginning --topic forTest  

`root@kvm-014289:/opt/kafka/kafka_2.11-1.0.0/bin# ./kafka-console-producer.sh --broker-list localhost:9092 --topic forTest  `
`>data into topic forTest`  
`>transfer data to kafka test topic`  
`>successfully done.`  
`>quit`  
`>^Croot@kvm-014289:/opt/kafka/kafka_2.11-1.0.0/bin#`  

`root@kvm-014290:/opt/kafka/kafka_2.11-1.0.0/bin# ./kafka-console-consumer.sh --bootstrap-server localhost:9092 --from-beginning --topic forTest`  
`data into topic forTest`  
`transfer data to kafka test topic`  
`successfully done.`  
`quit`  
`^CProcessed a total of 4 messages`  

