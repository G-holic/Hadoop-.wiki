# kafka的搭建

1.**将kafka的安装包上传到虚拟机并解压**

```
	cd /export/servers/
	tar -zxvf kafka压缩包 /export/servers/
	mv kafka压缩包名 kafka(重命名)
	cd /export/servers/kafka
```

​	2.**修改server.properties**

```
cd /export/servers/kafka/config
vi server.properties
#指定broker的id
broker.id=0
#指定kafka数据的位置
log.dirs=/export/servers/kafka/data(需要在kafka目录下创建该文件夹)
```

​	3.**将安装好的kafka复制到另外两台服务器**

```
scp -r /export/servers/kafka root@slave1:/export/servers/
scp -r /export/servers/kafka root@slave2:/export/servers/
修改另外两个节点的broker.id分别为1和2
----------slave1------------
cd /export/servers/kafka/config
vi server.properties
broker.id=1
----------slave2------------
cd /export/servers/kafka/config
vi server.properties
broker.id=2
```

​	4.**配置KAFKA_HOME环境变量**

	vi /etc/profile
	export KAFKA_HOME=/export/servers/kafka
	export PATH=:$PATH{KAFKA_HOME}
	
	分发到各个机器
	scp /etc/profile root@slave1:/etc 
	scp /etc/profile root@slave2:/etc 
	
	每个机器加载环境变量
	source/etc/profile

​	5.**启动服务器**

```
#启动Zookeeper
cd /export/servers/zookeeper/bin
zkServer.sh start(三台机器都要启动)
zkServer.sh status(三台机器都要查看状态)
#启动Kafka
cd /export/servers/kafka
bin/kafka-server-start.sh config/server.properties 
#查看是否成功
jps
```

#### 测试

**创建主题并查看已经创建的主题**

```
cd /export/servers/kafka/bin
```

**创建：(flume2kafka是主题名字)**

```
kafka-topics.sh --create --zookeeper master:2181 -topic flume2kafka --partitions 1 --replication-factor 1
```

**查看：**

```
kafka-topics.sh --zookeeper master:2181 --list
```

**启动消费者**

**在slave1上启动**

```
cd /export/servers/kafka
./bin/kafka-console-consumer.sh --bootstrap-server master:9092   --topic flume2kafka
```

(flume2kafka是主题名字)

**在master启动模拟客户端发送消息**

```
cd /export/servers/kafka
./bin/kafka-console-producer.sh --broker-list slave1:9092 --topic flume2kafka
```

**查看是否消息同步**
