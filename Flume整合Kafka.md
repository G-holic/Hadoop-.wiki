# Flume整合Kafka(前提安装了jdk,flume,kafka)

1. **启动zookeeper**

   ```
   cd /export/servers/zookeeper/bin
   zkServer.sh start(三台都要开启)
   ```

   
   
   **查看其开启状态**

   ```
   zkServer.sh status(两台follower，一台leader)
   ```
   
2. **启动kafka**

   ```
   cd /export/servers/kafka
   bin/kafka-server-start.sh config/server.properties 
   jps（查看其状态是否开启）
   ```

3. **创建主题并查看已经创建的主题**

   ```
   cd /export/servers/kafka/bin
   ```

   **创建：(flume2kafka是主题名字)**

   ```
   kafka-topics.sh --cereate --zookeeper master:2181 -topic flume2kafka --partitions 1 --replication-factor 1
   ```

   **查看：**

   ```
   kafka-topics.sh --zookeeper master:2181 --list
   ```

4. **启动消费者(复制一个当前会话)**

   ```
   cd /export/servers/kafka/bin
   kafka-console-consumer.sh --bootstrap-server master:9092 --topic flume2kafka
   ```

5. **在kafka下的config下新建配置文件**

   ```
   cd /export/servers/kafka/config
   vi flume-kafka.properties(什么.properties)
   ```

   **将以下内容添加进去**

   ```
   #指定agent的source，channel，sinks
   a1.sources=s1
   a1.channels=c1
   a1.sinks=k1
   
   #配置source属性
   a1.sources.s1.type = exec
   a1.sources.s1.command = tail -F /export/servers/kafka/config/kafka.log<!--所创建日志文件的位置-->
   
   #配置channel类型
   a1.channels.c1.type = memory
   a1.channels.c1.capacity = 1000
   a1.channels.c1.transactionCapacity = 100
   
   #配置sinks
   #配置Kafka接收器
   a1.sinks.k1.type = org.apache.flume.sink.kafka.KafkaSink
   #配置Kafka地址
   a1.sinks.k1.kafka.bootstrap.servers = master:9092,slave1:9092,slave2:9092
   #配置发送到Kafka上的主题
   a1.sinks.k1.kafka.topic = flume2kafka(注意主题变则要变)
   #设置一批中消息的条数
   a1.sinks.k1.kafka.flumeBatchSize = 6
   
   a1.sinks.k1.kafka.producer.acks = 1
   a1.sinks.k1.kafka.producer.linger.ms = 1
   
   #将source和channel绑定
   a1.sources.s1.channels = c1
   
   #将sinks和channel绑定
   a1.sinks.k1.channel = c1
   ```

   

6. **启动flume**

   ```
   cd /export/servers/flume/bin
   nohup ./flume-ng agent -n a1 -c conf -f /export/servers/kafka/config/flume-kafka.properties -Dflume.root_INFO.console &>flume.out 2>&1 &
   ```
	
7. **测试是否成功**

   ```
   cd /export/servers/kafka/config
   echo "hello wrold" >> kafka.log
   ```

##### 	成功将会把插入的实时数据显示出来





