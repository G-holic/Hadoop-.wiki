# Spool Source + kafka Sink

**1、vi conf/kafka_spool.conf ，添加以下内容：**

```
#example.conf: A single-node flume configuration
#test kafka sink with spooldir source
 
#Name the components on this agent
a1.sources = r1
a1.sinks = k1
a1.channels = c1
 
#Describe/configure the source
a1.sources.r1.type = spooldir
a1.sources.r1.channels = c1
a1.sources.r1.spoolDir = /export/servers/flume/logs
a1.sources.r1.fileHeader = true
 
#Describe the sink
a1.sinks.k1.type = org.apache.flume.sink.kafka.KafkaSink
#设置kafka的主题topic
a1.sinks.k1.topic = kafka_test
#设置消费者编码为UTF-8
a1.sinks.k1.custom.encoding=UTF-8
#绑定kafka主机以及端口号
a1.sinks.k1.kafka.bootstrap.servers = master:9092,slave1:9092,slave2:9092
#设置kafka序列化方式
a1.sinks.k1.serializer.class = kafka.serializer.StringEncoder
 

#use a channel which buffers events in memory
a1.channels.c1.type = memory
a1.channels.c1.capacity = 1000
a1.channels.c1.transactionCapacity = 100

#Bind the source and sink to the channel
a1.sources.r1.channels = c1
a1.sinks.k1.channel = c1
```

**2、在kafka创建kafka_spooldir_test 的topic**

```
[root@master bin]# ./kafka-topics.sh --create --zookeeper master:2181,slave1:2181,slave3:2181/kafka --replication-factor 1 --partitions 1 --topic kafka_test
```

**利用查询命令，查看kafka_netcat_test topic是否创建成功**

```
[root@master bin]# ./kafka-topics.sh -describe --zookeeper master:2181,slave1:2181,slave3:2181/kafka --topic kafka_test
```

**3、启动kafka consumer，指定topic是kafka__test ,并启动flume，。此外添加测试文件，在监控的目录下添加文件测试vi /export/servers/flume/logs/kafka_test.conf**

```
[root@master bin]# ./kafka-console-consumer.sh --bootstrap-server master:9092 --topic kafka_test
[root@master bin]# ./kafka-console-consumer.sh --bootstrap-server slave1:9092 --topic kafka_test
[root@master bin]# ./kafka-console-consumer.sh --bootstrap-server slave2:9092 --topic kafka_test
#启动flume
cd /export/servers/flume
bin/flume-ng agent -n a1 -c conf -f conf/kafka_spool.conf -Dflume.root.logger=INFO,console
```

```
vi /export/servers/flume/logs/kafka_test.conf
#添加任意内容
safsadfasfaf


shift+:wq保存退出
三台机器都可看到添加的数据
```

