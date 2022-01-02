# Flume案例

## 案例一：Avro  可以发送一个给定的文件给Flume，Avro源使用AVRO RPC机制

1. **创建agent配置文件**

   ```
   vi /export/servers/flume/conf/avro.conf
   ```

   ```
   #添加以下内容
   
   a1.sources = r1
   a1.sinks = k1
   a1.channels = c1
   
   #Describe/congfigure the source
   a1.sources.r1.type = avro
   a1.sources.r1.channel = c1
   a1.sources.r1.bind = 0.0.0.0
   a1.sources.r1.port = 4141
   
   #Describe the sink
   a1.sinks.k1.type = logger
   
   #Use a channel which buffers events in meomery
   a1.channels.c1.type = memory
   a1.channels.c1.capacity = 1000
   a1.channels.c1.transactionCapacity = 100
   
   #Bind the source and sink to channel
   a1.sources.r1.channels = c1
   a1.sinks.k1.channel = c1
   ```

2. **启动服务 flume agent a1**

   ```
   cd /export/servers/flume
   ```

   ```
   bin/flume-ng agent -c .-f /export/servers/flume/conf/avro.conf -n a1 -Dflume.root.logger=INFO,console
   ```

3. **创建指定文件**

   ```
   echo "hello world" > /export/servers/flume/log.00
   ```

4. 使用avro-client发送文件

   ```
   bin/flume-ng avro-client -c . -H 0.0.0.0 -p 4141 -F /export/servers/flume/log.00
   ```

5. 在master的控制台，可以看到以下信息，注意最后一行： hello world

------

## 案例2：Spool监测配置的目录下新增的文件，并将文件中的数据读取出来

1. **需要注意两点：**

   -  拷贝到spool目录下的文件不可以再打开编辑。
   - spool目录下不可包含相应的子目录

2. 创建agent配置文件

   ```
   vi /export/servers/flume/conf/spool.conf
   ```

   ```
   a1.sources = r1
   a1.sinkas = k1
   a1.channels = c1
   
   #Describe/configure the source
   a1.sources.r1.type = spooldir
   a1.sources.r1.channels = c1
   a1.sources.r1.spoolDir = /export/servers/flume/logs
   a1.sources.r1.fileHeader = true
   
   #Describe the sink
   a1.sinks.k1.type = logger
   
   #Use a channel which buffers events in memory 
   a1.channels.c1.type = memory
   a1.channels.c1.capacity = 1000
   a1.channels.c1.transactionCapacity = 100
   
   #Bind the source and sink to the channel
   a1.sources.r1.channels = c1
   a1.sinks.channel = c1
   ```

3. **启动服务flume agent a1**

   ```
   cd /export/servers/flume
   ```

   ```
   bin/flume-ng agent -c . -f /export/servers/flume/conf/spool.conf -n a1 -Dflume.root.logger=INFO,console
   ```

4. **追加文件到/export/servers/flume/logs目录**

   ```
   echo "spool test1" > /export/servers/flume/logs/spool_text.log
   ```

5. 在master的控制台，可以看到以下相关信息：

   ```
    Event: { headers:{file=/export/servers/flume/logs/spool_text.log} body: 73 70 6F 6F 6C 20 74 65 73 74 31        spool test1 }
   ```





------

## 案例3：Exec 执行一个给定的命令获得输出的源,如果要使用tail命令，必选使得file足够大才能看到输出内容

1. **创建agent配置文件**

   ```
   vi /export/servers/flume/conf/exec_tail.cong
   ```

   ```
   a1.sources = r1
   a1.sinks = k1
   a1.channels = c1
   
   #Describe/configure the source
   a1.sources.r1.type = exec
   a1.sources.r1.channels = c1
   a1.sources.r1.command = tail -F /export/servers/flume/log_exec_tail
   
   #Describe the sink
   a1.sinks.k1.type = logger
   
   #Use a channel which buffers evebts in memory
   a1.channels.c1.type = memory
   a1.channels.c1.capacity = 1000
   a1.channels.c1.transactionCapacity = 100
   
   #Bind the source and sink to the channel
   a1.sources.k1.channels = c1
   a1.sinks.k1.channel = c1
   ```

2. **启动服务flume agent a1**

   ```
   flume-ng agent -c . -f /export/servers/flume/conf/exec_tail.conf -n a1 -Dflume.root.logger=INFO,console
   
   ```

3. 生成足够多的内容在文件里

   ```
   for i in {1..100};do echo "exec tail$i" >> /export/servers/flume/log_exec_tail;echo $i;sleep 0.1;done
   ```

4. 在master的控制台，可以看到以下信息：

   ```
   Event: { headers:{} body: 65 78 65 63 20 74 61 69 6C 31                   exec tail1 }
   .................................................
   Event: { headers:{} body: 65 78 65 63 20 74 61 69 6C 31 30 30             exec tail100 }
   ```

------

### 案例4：Syslogtcp 监听TCP的端口做为数据源

1. **创建agent配置文件**

   ```
   vi /export/servers/flume/conf/syslog_tcp.conf
   ```

   ```
   a1.sources = r1
   a1.sinks = k1
   a1.channels = c1
   
   #Describe/configure the source
   a1.sources.r1.type = syslogtcp
   a1.sources.r1.port = 5140
   a1.sources.r1.host = master
   a1.sources.r1.channels = c1
   
   #Describe the sink
   a1.sinks,k1,type = logger
   
   #Use a channel which buffers events in memory
   a1.channels.c1.type = memory
   a1.cahnnels.c1.capacity = 1000
   a1.channels.c1.transactionCapacity = 100
   
   #Bind the source and sink to the channel
   a1.sources.r1.channels = c1
   a1.sinks.k1.channel = c1
   ```

2. **启动flume agent a1**

   ```
   flume-ng agent -c . -f /export/servers/flume/conf/syslog_tcp.conf -n a1 -Dflume.root.logger=INFO,console
   
   ```

   

3. **测试产生syslog**（需要 执行：yum install -y nc 命令）

   ```
   echo "hello idoall.org syslog" | nc master 5140
   ```

   

4. **在master的控制台，可以看到以下信息：**

   ```
    Event: { headers:{Severity=0, Facility=0, flume.syslog.status=Invalid} body: 68 65 6C 6C 6F 20 69 64 6F 61 6C 6C 2E 6F 72 67 hello idoall.org }
   ```

------

### 案例5：JSONHandler

1. 创建agent配置文件

   ```
   vi /export/servers/flume/conf/post_json.conf
   ```

   ```
   a1.sources = r1
   a1.sinks = k1
   a1.channels = c1
   
   #Describe/configure the source
   a1.sources.r1.type = org.apache.flume.source.http.HTTPSource
   a1.sources.r1.port = 8888
   a1.sources.r1.channels = c1
   
   #Describe the sink 
   a1.sink.k1.type = logger
   
   #Use a channel which buffers events in memory
   a1.channels.c1.type = memory
   a1.channels.c1.capacity = 1000
   a1.channels.c1.transactionCapacity = 100
   
   #Bind the source and sink to the channel
   a1.sources.r1.channels = c1
   a1.sinks.k1.channel = c1
   ```

   

2. 启动flume agent a1

   ```
   cd /export/servers/flume
   bin/flume-ng agent -c . -f /export/servers/flume/conf/post_json.conf -n a1 -Dflume.root.logger=INFO,console
   ```

   

3. 生成JSON 格式的POST request

   ```
   curl -X POST -d '[{ "headers" :{"a" : "a1","b" : "b1"},"body" : "idoall.org_body"}]' http://master:8888
   
   ```

   

4. 在master的控制台，可以看到以下信息：

   ```
   Event: { headers:{a=a1, b=b1} body: 69 64 6F 61 6C 6C 2E 6F 72 67 5F 62 6F 64 79    idoall.org_body }
   ```

------

### 案例6：Hadoop sink

1. **创建agent配置文件**

   ```
   vi /export/servers/flume/conf/hdfs_sink.conf
   ```

   ```
   a1.sources = r1
   a1.sinks = k1
   a1.channels = c1
   
   #Describe/spnfigure the source
   a1.sources.r1.type = syslogtcp
   a1.sources.r1.port = 5140
   a1.sources.r1.host = master
   a1.sources.r1.channels = c1
   
   #Describe the sink
   a1.sinks.k1.type = hdfs
   a1.sinks.k1.hdfs.path = hdfs://master:9000/export/servers/flume/syslogtcp
   a1.sinks.k1.hdfs.filePrefix = Syslog
   a1.sinks.k1.hdfs.round = true
   a1.sinks.k1.hdfs.roundValue = 10
   a1.sinks.k1.hdfs.roundUnit = minute
   
   #Use a channel which buffers events in memory
   a1.channels.c1.type = memory
   a1.channels.c1.capacity = 1000
   a1.channels.c1.transactionCapacity = 100
   
   #Bind the scoure and sink to the channel
   a1.sources.r1.channles = c1
   a1.sources.k1.channel = c1
   ```

   

2. **启动flume agent a1**

   ```
   bin/flume-ng agent -c . -f /export/servers/flume-/conf/hdfs_sink.conf -n a1 -Dflume.root.logger=INFO,console
   ```

   

3. **测试产生syslog**

   ```
   echo "hello idoall flume -> hadoop testing one" | nc master 5140
   ```

   

4. **在master上再打开一个窗口，去hadoop上检查文件是否生成**

   ```
   hadoop fs -ls /export/servers/flume/syslogtcp
   
   hadoop fs -cat /export/servers/flume/syslogtcp/Syslog.1407644509504
   
   ```

------

### 案例7：Multiplexing Channel Selector

1. **在master创建Multiplexing_Channel_Selector配置文件**

   ```
   vi /export/servers/flume/conf/Multiplexing_Channel_Selector.conf
   ```

   ```
   a1.sources = r1
   a1.sinks = k1 k2
   a1.channels = c1 c2
   
   #Describe/configure the source
   a1.source.r1.type = org.apache.flume.source.http.HTTPSource
   a1.sources.r1.port = 5140
   a1.sources.r1.channels = c1 c2
   a1.sources.r1.selector.type = multiplexing
   a1.sources.r1.selector.header = type
   
   #映射允许每个值通道可以重叠。默认值可以包含任意数量的通道
   a1.sources.r1.selector.mapping.baidu = c1
   a1.sources.r1.selector.mapping.ali = c2
   a1.sources.r1.selector.default = c1
   
   #Describe the sinks
   a1.sinks.k1.type = avro
   a1.sinks.k1.channel = c1
   a1.sinks.k1.hostname = master
   a1.sinks.k1.port = 5555
   a1.sinks.k2.type = avro
   a1.sinks.k2.channel = c2
   a1.sinks.k2.hostname = slave1
   a1.sinks.k2.port = 5555
   
   #Use a channel which buffers events in memory
   a1.channels.c1.type = memory
   a1.channels.c1.capacity = 1000
   a1.channels.c1.transactionCapacity = 100
   a1.channels.c2.type = memory
   a1.channels.c2.capacity = 1000
   a1.channels.c2.transactionCapacity = 100
   ```

   

2. **在master创建Multiplexing_Channel_Selector_avro配置文件**

   ```
   vi /export/servers/flume/conf/Multiplexing_Channel_Selector_avro.conf
   ```

   ```
   a1.sources = r1
   a1.sinks = k1
   a1.channels = c1
   
   #Describe/configure the source
   a1.sources.r1.type = avro
   a1.sources.r1.channels = c1
   a1.sources.r1.bind = 192.168.95.130
   a1.sources.r1.port = 5555
   
   #Describe the sink
   a1.sinks.k1.type = logger
   
   #Use a channel which buffers events in memory
   a1.channels.c1.type = memory
   a1.channels.c1.capacity = 1000
   a1.channels.c1.transactionCapacity = 100
   
   #Bind the source and sink to the channel
   a1.sources.r1.cahnnels = c1
   a1.sinks.k1.cahnnel = c1
   ```

   

3. **将2个配置文件复制到slave1上一份**

   ```
   scp -r /export/servers/flume/conf/Multiplexing_Channel_Selector.conf root@salve1:/export/servers/flume/conf/Multiplexing_Channel_Selector.conf
   
   scp -r /export/serevers/flume/conf/Multiplexing_Channel_Selector_avro.conf root@salave1:/export/servers/flume/conf/Multiplexing_Channel_Selector_avro.conf
   
   ```

   

4. **打开4个窗口，在master和slave1上同时启动两个flume agent**

   ```
   bin/flume-ng agent -c . -f /export/servers/flume/conf/Multiplexing_Channel_Selector_avro.conf -n a1 -Dflume.root.logger=INFO,console
   
   bin/flume-ng agent -c . -f /export/servers/flume/conf/Multiplexing_Channel_Selector.conf -n a1 -Dflume.root.logger=INFO,console
   
   ```

   

5. **然后在master或slave1的任意一台机器上，测试产生syslog**

   ```
   curl -X POST -d '[{ "headers" :{"type" : "baidu"},"body" : "idoall_TEST1"}]' http://master:5140 &&
   
   curl -X POST -d '[{ "headers" :{"type" : "ali"},"body" : "idoall_TEST2"}]' http://master:5140 &&
   
   curl -X POST -d '[{ "headers" :{"type" : "qq"},"body" : "idoall_TEST3"}]' http://master:5140
   
   ```

   

6. **在master的sink窗口，可以看到以下信息：**

   ```
   
   ```

   

7. **在slave1的sink窗口，可以看到以下信息：**

   ```
   
   ```
# Flume简单案例

1. **采集目录到HDFS**

   采集需求：**服务器的某特定目录下，会不断产生新的文件，每当有新文件出现，就需要把文件采集到HDFS中去**

   根据需求，首先定义以下3大要素

   - 采集源，即source——监控文件目录 : **spooldir**

   - 下沉目标，即sink——HDFS文件系统 : **hdfs sink**

   - source和sink之间的传递通道——channel，可用file channel 也可以用内存channel

     ```
     #编写配置文件
     # Name the components on this agent
     a1.sources = r1
     a1.sinks = k1
     a1.channels = c1
     
     # Describe/configure the source
     ##注意：不能往监控目中重复丢同名文件
     a1.sources.r1.type = spooldir
     a1.sources.r1.spoolDir = /export/servers/flume/logs
     a1.sources.r1.fileHeader = true
     
     # Describe the sink
     a1.sinks.k1.type = hdfs
     a1.sinks.k1.hdfs.path = /flume/events/%y-%m-%d/%H%M/
     a1.sinks.k1.hdfs.filePrefix = events-
     a1.sinks.k1.hdfs.round = true
     a1.sinks.k1.hdfs.roundValue = 10
     a1.sinks.k1.hdfs.roundUnit = minute
     a1.sinks.k1.hdfs.rollInterval = 3
     a1.sinks.k1.hdfs.rollSize = 20
     a1.sinks.k1.hdfs.rollCount = 5
     a1.sinks.k1.hdfs.batchSize = 1
     a1.sinks.k1.hdfs.useLocalTimeStamp = true
     
     #生成的文件类型，默认是Sequencefile，可用DataStream，则为普通文本
     a1.sinks.k1.hdfs.fileType = DataStream
     
     # Use a channel which buffers events in memory
     a1.channels.c1.type = memory
     a1.channels.c1.capacity = 1000
     a1.channels.c1.transactionCapacity = 100
     
     # Bind the source and sink to the channel
     a1.sources.r1.channels = c1
     a1.sinks.k1.channel = c1
     
     ```

     Channel参数解释：

     capacity：默认该通道中最大的可以存储的event数量

     trasactionCapacity：每次最大可以从source中拿到或者送到sink中的event数量

2. **采集文件到HDFS**

   采集需求：**比如业务系统使用log4j生成的日志，日志内容不断增加，需要把追加到日志文件中的数据实时采集到hdfs**

   根据需求，首先定义以下3大要素

   - 采集源，即source——监控文件内容更新 : exec ‘tail -F file’

   - 下沉目标，即sink——HDFS文件系统 : hdfs sink

   - Source和sink之间的传递通道——channel，可用file channel 也可以用 内存channel

     ```
     #编写配置文件
     # Name the components on this agent
     a1.sources = r1
     a1.sinks = k1
     a1.channels = c1
     
     # Describe/configure the source
     a1.sources.r1.type = exec
     a1.sources.r1.command = tail -F /export/servers/flume/logs/test.log
     a1.sources.r1.channels = c1
     
     # Describe the sink
     a1.sinks.k1.type = hdfs
     a1.sinks.k1.hdfs.path = /flume/tailout/%y-%m-%d/%H%M/
     a1.sinks.k1.hdfs.filePrefix = events-
     a1.sinks.k1.hdfs.round = true
     a1.sinks.k1.hdfs.roundValue = 10
     a1.sinks.k1.hdfs.roundUnit = minute
     a1.sinks.k1.hdfs.rollInterval = 3
     a1.sinks.k1.hdfs.rollSize = 20
     a1.sinks.k1.hdfs.rollCount = 5
     a1.sinks.k1.hdfs.batchSize = 1
     a1.sinks.k1.hdfs.useLocalTimeStamp = true
     #生成的文件类型，默认是Sequencefile，可用DataStream，则为普通文本
     a1.sinks.k1.hdfs.fileType = DataStream
     
     # Use a channel which buffers events in memory
     a1.channels.c1.type = memory
     a1.channels.c1.capacity = 1000
     a1.channels.c1.transactionCapacity = 100
     
     # Bind the source and sink to the channel
     a1.sources.r1.channels = c1
     a1.sinks.k1.channel = c1
     
     ```

3. **参数解析**

   -  **rollInterval**

     默认值：30

     hdfs sink间隔多长将临时文件滚动成最终目标文件，单位：秒；

     如果设置成0，则表示不根据时间来滚动文件；

     注：滚动（roll）指的是，hdfs sink将临时文件重命名成最终目标文件，并新打开一个临时文件来写入数据；

   - **rollSize**

     默认值：1024

     当临时文件达到该大小（单位：bytes）时，滚动成目标文件；

     如果设置成0，则表示不根据临时文件大小来滚动文件；

   - **rollCount**

     默认值：10   

     当events数据达到该数量时候，将临时文件滚动成目标文件；

     如果设置成0，则表示不根据events数据来滚动文件；

   - **round**

     默认值：false

     是否启用时间上的“舍弃”，这里的“舍弃”，类似于“四舍五入”。

   - **roundValue**

     默认值：1

     时间上进行“舍弃”的值；

   - **roundUnit**

     默认值：seconds

     时间上进行“舍弃”的单位，包含：second,minute,hour

     示例：

     a1.sinks.k1.hdfs.path = /flume/events/%y-%m-%d/%H%M/%S

     a1.sinks.k1.hdfs.round = true

     a1.sinks.k1.hdfs.roundValue = 10

     a1.sinks.k1.hdfs.roundUnit = minute

     当时间为2015-10-16 17:38:59时候，hdfs.path依然会被解析为：

     /flume/events/20151016/17:30/00

     因为设置的是舍弃10分钟内的时间，因此，该目录每10分钟新生成一个。

     
   