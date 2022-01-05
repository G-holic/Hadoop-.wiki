# Flume采集端口数据kafka消费

### 1.flume单独搭建

```
#cd /root/flume
#vi conf/necat.conf
a1.sources = r1
a1.sinks = k1
a1.channels = c1

#sources
a1.sources.r1.type = netcat
a1.sources.r1.bind = ip
a1.sources.r1.port = 44444

#sinks
a1.sinks.k1.type = logger

#channels
a1.channels.c1.type = memory
a1.channels.c1.capacity = 1000
a1.channels.c1.transactionCapacity = 100

#jiehe
a1.sources.r1.channels = c1
a1.sinks.k1.channels = c1
```

```
#启动
cd /root/flume
nc -lk ip 44444(开端口)
/root/flume/bin/flume-ng agent -n a1 -c /root/flume/conf -f /root/flume/conf/netcat.conf -Dflume.root.logger=INFO,console
```

### 2.Flume采集端口数据kafka消费

1. **vi  /root/flume/conf/nc.conf**

   ```
   a1.sources = r1
   a1.sinks = k1
   a1.channels  = c1
   
   #sources
   a1.sources.r1.type = exec
   a1.sources.r1.command = nc master(ip) 7777
   
   #sinks
   a1.sinks.k1.type = org.apache.flume.sink.kafka.KafkaSink
   a1.sinks.k1.kafka.topic = test(主题名字)
   a1.sinks.k1.kafka.bootstrap.servers = master:9092
   a1.sinks.k1.kafka.producer.acks = 1
   
   #channels
   a1.channels.c1.type = memory
   a1.channels.c1.capacity = 1000
   a1.channels.c1.transactionCapacity = 100
   
   #jiehe
   a1.sources.r1.channels = c1
   a1.sinks.k1.chanel = c1
   ```

   ```
   #先开kafka消费
   cd /root/kafka
   /root/kafka/bin/kafka-console-consumer --bootstrap-server master:9092 --topic test
   #再开nc连接端口
   nc -lk master 7777
   #再开flume
   cd /root/flume
   /root/flume/bin/flume-ng agent -n a1 -c /root/flume/conf -f /root/flume/conf/nc.conf -Dflume.root.logger=INFO,console
   #nc -lk master 7777
   输入数据，kafka消费可以看到
   ```

2. **vi  /root/flume/nc1.conf**

   ```
   a1.sources = r1
   a1.channels = c1
   
   #sources
   a1.sources.r1.type = exec
   a1.sources.r1.command = nc ip 26001
   
   #channel
   a1.channels.c1.type = org.apache.flume.channel.kafka.KafkaSink
   a1.channels.c1.brokerList = master:9092
   a1.channels.c1.topic = test
   a1.channels.c1.parseAsFlumeEvent = false
   
   #jiehe
   a1.sources.c1.channels = c1
   ```

   **启动如上面1一样**

   

