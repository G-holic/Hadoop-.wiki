# flume采集文件夹到kafka监控

```
# Name the components on this agent
a1.sources = r1
a1.sinks = k1
a1.channels = c1

# Describe/configure the source
##注意：不能往监控目中重复丢同名文件
a1.sources.r1.type = spooldir
a1.sources.r1.spoolDir = /root/logs
a1.sources.r1.fileHeader = true

# Describe the sink
a1.sinks.k1.channel  =  c1 
a1.sinks.k1.type  =  org.apache.flume.sink.kafka.KafkaSink 
a1.sinks.k1.kafka.topic  =  mytopic 
a1.sinks.k1.kafka.bootstrap.servers  =  master:9092,slave1:9092,slave2:9092 
a1.sinks.k1.kafka.flumeBatchSize  =  20 
a1.sinks.k1.kafka.producer.acks  =  1 
a1.sinks.k1.kafka.producer.linger.ms  =  1 
a1.sinks.k1.kafka .producer.compression.type  = snappy

# Use a channel which buffers events in memory
a1.channels.c1.type = memory
a1.channels.c1.capacity = 1000
a1.channels.c1.transactionCapacity = 100


# Bind the source and sink to the channel
a1.sources.r1.channels = c1
a1.sinks.k1.channel = c1

```

```
#为我们的source channel  sink起名
a1.sources = r1
a1.channels = c1
a1.sinks = k1
#指定我们的source收集到的数据发送到哪个管道
a1.sources.r1.channels = c1
#指定我们的source数据收集策略
a1.sources.r1.type = spooldir
a1.sources.r1.spoolDir = /export/servers/flume/data
a1.sources.r1.deletePolicy = never
a1.sources.r1.fileSuffix = .COMPLETED
a1.sources.r1.ignorePattern = ^(.)*\\.tmp$
a1.sources.r1.inputCharset = UTF-8
#指定我们的channel为memory,即表示所有的数据都装进memory当中
a1.channels.c1.type = memory
#指定我们的sink为kafka  sink，并指定我们的sink从哪个channel当中读取数据
a1.sinks.k1.channel = c1
a1.sinks.k1.type = org.apache.flume.sink.kafka.KafkaSink
a1.sinks.k1.kafka.topic = test
a1.sinks.k1.kafka.bootstrap.servers = master:9092,slave1:9092,slave2:9092
a1.sinks.k1.kafka.flumeBatchSize = 20
a1.sinks.k1.kafka.producer.acks = 1


```

```
启动flume

bin/flume-ng agent --conf conf --conf-file conf/spooldir_source_kafka_sink.conf --name a1 -Dflume.root.logger=INFO,console 

启动kafka

./kafka-server-start.sh /export/servers/kafka/config/server.properties

cp 。。。。。。。。

将文件移动到flumedata中,查看消费者

```

```

启动Flume
cd /export/servers/flume/bin
nohup ./flume-ng agent -n a1 -c conf -f /export/servers/kafka/config/flume-kafka.properties -Dflume.root_INFO.console &>flume.out 2>&1 &
消费者
kafka-console-consumer.sh --bootstrap-server master:9092 --topic test2

```

```
a1.sources = r1
a1.channels = c1

#sources
a1.sources.r1.type = spooldir
a1.sources.r1.spoolDir = /root/data
#sinks
a1.channels.c1.type = org.apache.flume.channel.kafka.KafkaChannel
a1.channels.c1.kafka.topic = test6
a1.channels.c1.kafka.bootstrap.servers = master:9092
a1.channels.c1.kafka.parseAsFlumeEvent = false

a1.sources.r1.channels = c1

```


