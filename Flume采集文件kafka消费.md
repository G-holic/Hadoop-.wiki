# Flume采集文件kafka消费

1. **vi avro.conf**

   ```
   a1.sources = r1
   a1.sinks = k1
   a1.channels = c1
   
   #sources
   a1.sources.r1.type = exec
   a1.sources.r1.command = tail -F /root/data/exec.log
   
   #sinks
   a1.sinks.k1.type = org.apache.flume.sink.kafka.KafkaSink
   a1.sinks.k1.kafka.topic = test
   a1.sinks.k1.kafka.bootstrap.servers = master:9092
   a1.sinks.k1.kafka.producer.acks = 1
   
   #channels
   a1.channels.c1.type = memory
   a1.channels.c1.capacity = 1000
   a1.channels.c1.transactionCapacity = 100
   
   #jiehe
   a1.sources.r1.channels = c1
   a1.sinks.k1.channel = c1
   ```

   ```
   #开启消费者
   cd /root/kafka/
   /root/kafka/bin/kafka-console-consumer --bootstrap-server master:9092 --topic test
   #启动flume
   cd /root/flume
   /root/flume/bin/flume-ng agent -n a1 -c /root/flume/conf -f /root/flume/conf/avro.conf -Dflume.root.logger=INFO,console
   #向文件添加信息，kafka将实时消费
   echo "hello world" >> /root/data/exec.log
   ```

   

2. **需要两个配置文件**

   ```
   #vi avro1.conf
   a1.sources = r1
   a1.sinks = k1
   a1.channels = c1
   
   #sources
   a1.sources.r1.type = exec
   a1.sources.r1.command = tail -F /root/flume/data/exec.log
   a1.sources.r1.fileHeader = true
   
   #sinks
   a1.sinks.k1.type = avro
   a1.sinks.k1.bind = master
   a1.sinks.k1.port = 26001
   
   #channels
   a1.channels.c1.type = memory
   a1.channels.c1.capacity = 1000
   a1.channels.c1.transactionCapacity = 100
   
   #jiehe
   a1.sources.r1.channels = c1
   a1.sinks.k1.channel = c1
   ```

   ```
   #vi avro2.conf
   a1.sources = r1
   a1.sinks = k1
   a1.channels = c1
   
   #sources
   a1.sources.r1.type = avro
   a1.sources.r1.bind = master
   a1.sources.port = 26001
   
   #sinks
   a1.sinks.k1.type = org.apache.flume.sink.kafka.KafkaSink
   a1.sinks.k1.kafka.topic = test
   a1.sinks.k1.kafka.bootstrap.servers = master:9092
   a1.sinks.k1.custom.encoding = UTF-8
   a1.sinks.k1.serializer.class = kafka.serializer.StringEncoder
   
   #channels
   a1.channels.c1.type = memory
   a1.channels.c1.capacity = 1000
   a1.cahnnels.c1.transactionCapacity = 100
   
   #jiehe
   a1.sources.r1.channels = c1
   a1.sinks.k1.channel = c1
   ```

   ```
   #启动kafka消费者
   cd /root/kafka
   /root/kafka/bin/kafka-console-consumer --bootstrap-server master:9092 --topic test
   #先启动flume，avro2.conf
   /root/flume/bin/flume-ng agent -n a1 -c /root/flume/conf -f /root/flume/conf/avro2.conf -Dflume.root.logger=INFO,console
   #再启动flume，avro1.conf
   /root/flume/bin/flume-ng agent -n a1 -c /root/flume/conf -f /root/flume/conf/avro1.conf -Dflume.root.logger=INFO,console
   
   #向文件添加信息，kafka将实时消费
   echo "hello world" >> /root/data/exec.log
   ```

   